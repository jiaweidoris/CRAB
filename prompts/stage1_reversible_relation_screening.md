# Stage 1: Reversible Relation Screening & Inverse Expression Generation

# 阶段一：可逆关系筛选与规范逆关系表达生成

## 1. Overview / 流程概述

Given normalized relation types extracted from public entity-aligned knowledge bases (**T-REx** and **zsRE**) satisfying the minimum support threshold ($\text{count} \ge 1,000$), Stage 1 identifies open relations that admit natural, semantically unambiguous entity-to-entity inverse queries from object $B$ back to subject $A$, and produces a standardized inverse relation expression $\bar{r}$ together with canonical forward/reverse question templates.

给定从公开实体对齐知识库 **T-REx** 与 **zsRE** 中归一化并满足最小频次阈值（样本数 $\ge 1,000$）的候选关系集合，阶段一用于自动判定每类关系是否具备由客体 $B$ 指向主体 $A$ 的自然逆向问答语义，并生成规范化的逆关系描述 $\bar{r}$ 及正逆向问句参考模板。筛选出的 **48 类可逆关系**及其逆关系描述随后全部经人工逐类复核，完整结果见 [`../data/relations_48_schema.json`](../data/relations_48_schema.json)。

---

## 2. Structured Prompt Template / 结构化提示模板

### 2.1 Concise Schema Specification (Paper §3.2.1) / 核心结构化提示规范

```text
Role: You are an expert in knowledge graph relation analysis.

Task: Given candidate relations from T-REx and zsRE with sample counts, determine whether each relation supports natural reversible question-answering pairs from object B to subject A.

Inclusion Criteria:
1. The relation admits a natural English inverse expression.
2. Both forward and reverse queries have specific, identifiable entity answers.
3. The relation connects two concrete entities.

Exclusion Criteria:
1. Pure attributes, classifications, date or numeric properties, taxonomic hierarchies, language or genre labels, and overly broad high-fanout relations.

Output Schema: Return a single JSON object containing keys relation, suitable, reverse_relation, forward_question_template, reverse_question_template, and reason.
```

### 2.2 Full Batch Screening Prompt Template / 完整批量筛选指令模板

```text
You are an expert in knowledge graph relation analysis. Below is a list of relation types from Wikidata-based knowledge graph datasets (T-REx and ZSRE), along with their sample counts.

Your task: For each relation, determine whether it is suitable for constructing **reversible question-answer pairs**. That is, given a triple (A, relation, B), can we naturally ask a reverse question from B to A?

**Criteria for a SUITABLE reversible relation:**
1. The inverse relation has a natural, commonly understood English expression
2. Both the forward and reverse questions have specific, identifiable answers (not overly broad)
3. The relation connects two named entities (person-person, person-place, person-organization, place-place, etc.)

**Criteria for EXCLUDING a relation:**
1. Pure attribute/classification relations (e.g., occupation, sport, taxon rank, instance of, subclass of) — reverse questions like "who has the occupation of economist?" are too broad with too many valid answers
2. Date/numeric relations (e.g., date of birth, inception) — not entity-to-entity
3. Taxonomic relations (e.g., parent taxon, subclass of)
4. Language/genre/category relations — too many-to-many
5. Relations where the reverse question would have an unreasonably large number of valid answers (e.g., "which country..." for the relation "country")

**Relation list:**
1. <relation_1> (<count_1>)
2. <relation_2> (<count_2>)
...

**Output format:** Return ONLY a JSON array (no other text). For each relation, output:
{
  "relation": "place of birth",
  "suitable": true,
  "reverse_relation": "person born in",
  "forward_question_template": "Where was [A] born?",
  "reverse_question_template": "Who was born in [B]?",
  "reason": "Clear person-place relation, reverse is naturally expressed"
}

If not suitable:
{
  "relation": "occupation",
  "suitable": false,
  "reason": "Pure attribute, reverse question 'who has occupation X' is too broad"
}

Output the complete JSON array for ALL <N> relations.
```

---

## 3. Model API Invocation Specification / 模型 API 调用规范

Stage 1 uses a standard Chat Completions JSON request compatible with both commercial API endpoints and local open-weight LLM inference servers (e.g., `Qwen2.5-7B-Instruct`):

阶段一采用标准 Chat Completions 接口格式，同时兼容在线大模型 API（主基准离线构造配置为 `gpt-5.4-mini-2026-03-17`）与本地部署的公开权重开源大语言模型服务（如 `Qwen2.5-7B-Instruct`）：

- **Endpoint**: `POST /v1/chat/completions`
- **Authentication Header**: `Authorization: Bearer $OPENAI_API_KEY` (or local open-weight server endpoint)
- **Parameters**:
  - Benchmark offline construction: `model = "gpt-5.4-mini-2026-03-17"`, `temperature = 0.2`, `max_tokens = 8192`
  - Open-weight LLM reproduction (`Qwen2.5-7B-Instruct`, `bfloat16`): greedy primary decoding (`temperature = 0.0`, `max_new_tokens = 256`), with fallback retry (`temperature = 0.3`, `max_new_tokens = 384`) if JSON schema parsing fails

### Request Payload Schema / 请求 JSON 格式示例

```json
{
  "model": "gpt-5.4-mini-2026-03-17",
  "temperature": 0.2,
  "max_tokens": 8192,
  "messages": [
    {
      "role": "system",
      "content": "Return only the requested JSON array."
    },
    {
      "role": "user",
      "content": "<Stage 1 Prompt with Candidate Relation List>"
    }
  ]
}
```

### Structured Output Example / 结构化输出示例

```json
[
  {
    "relation": "performer",
    "suitable": true,
    "reverse_relation": "performed by",
    "forward_question_template": "Who performed [A]?",
    "reverse_question_template": "What did [B] perform?",
    "reason": "Clear work-person relation with a natural inverse"
  },
  {
    "relation": "capital",
    "suitable": true,
    "reverse_relation": "capital of",
    "forward_question_template": "What is the capital of [A]?",
    "reverse_question_template": "What country or region has [B] as its capital?",
    "reason": "Clear place-place relation with a natural inverse"
  },
  {
    "relation": "occupation",
    "suitable": false,
    "reason": "Pure attribute, reverse question 'who has occupation X' is too broad"
  }
]
```

---

## 4. Post-Screening Deduplication & Manual Verification / 筛选后去重与人工复核

1. **100% Relation-Level Human Verification (关系级全量人工复核)**: All 48 retained reversible relations and their `reverse_relation` expressions are manually audited to confirm semantic invertibility and entity-to-entity boundaries.
2. **Case-Insensitive Pair Deduplication & Balanced Sampling (主体—客体去重与均衡采样)**: Within each retained relation, `(subject, object)` pairs are deduplicated case-insensitively and capped at a maximum of `1,500` triples per relation (`1,018`–`1,500` triples across the 48 relations, totaling `70,723` triples: `63,222` from `T-REx` and `7,501` from `zsRE`), preventing high-frequency relations from dominating training and evaluation.
