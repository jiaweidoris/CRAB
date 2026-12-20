# Stage 2: Schema-Constrained Multi-View Fact Verbalization

# 阶段二：模式约束下的多视图事实陈述与双向问答生成

## 1. Overview / 流程概述

Given each screened 4-tuple $(s, r, o, \bar{r})$ (`subject`, `relation`, `object`, `reverse_relation`), Stage 2 verbalizes the factual tuple under a unified JSON output schema—without writing relation-specific manual templates for training generation—into standardized forward/reverse declarative statements, forward/reverse question-answer supervision fields, and four isolated evaluation queries (`test_F1`, `test_F2`, `test_R1`, `test_R2`).

给定阶段一确认的四元组 $(s, r, o, \bar{r})$（`subject`、`relation`、`object`、`reverse_relation`），阶段二在统一 JSON 输出模式约束下将其转化为规范化的正逆向事实陈述、多视角训练问答字段以及相互隔离的四类测试查询（`test_F1`、`test_F2`、`test_R1`、`test_R2`）。大语言模型调用严格限定于微调前的一次性离线数据构造阶段；模型训练阶段的五类互补关系视图（`CFE`、`IER`、`RRE`、`RVFR`、`FCIR`）均由已校验字段离线确定性组装，训练与推理全流程不再调用任何生成式模型。

---

## 2. Structured Prompt Templates / 结构化提示模板

### 2.1 Core Unified Schema Prompt (Paper §3.2.1) / 核心统一模式提示模板

```text
Role: You are a structured factual knowledge verbalization assistant.

Task: Given a tuple (subject, relation, object, reverse_relation), generate ONE valid JSON object containing standardized natural-language views: origin_positive (forward declarative statement), origin_negative (reverse declarative statement starting verbatim with the object and placing the subject later), qa_positive_negative (subject-anchored forward QA), qa_negative_positive and qa_negative_negative (two distinct object-anchored reverse QAs), together with four isolated evaluation queries (test_F1, test_F2, test_R1, test_R2) during benchmark construction.

Constraints:
1. Preserve both entity surface forms verbatim without paraphrasing or abbreviation.
2. Use exact interrogatives (who, what, where) and avoid placeholder strings such as whom/what.
3. Avoid doubled prepositions (e.g., of of) and plural-as-singular phrasing (e.g., people born in, people who work at).
4. Keep every question strictly free of the target answer entity.
```

### 2.2 Batch Multi-View & Evaluation Query Prompt / 批量多视图与测试查询生成提示模板

- **Model**: `gpt-5.4-mini-2026-03-17`
- **Decoding**: `temperature = 0.2`, `batch_size = 30`, `max_tokens = 8192`

```text
You are an expert in knowledge representation. Given a list of (subject, relation, object, reverse_relation) tuples, generate the following fields for EACH tuple.

IMPORTANT: Do NOT use placeholders like "whom/what" or "what/whom". Choose the exact interrogative (who, what, where) based on the target entity type.

For each tuple, generate:
1. origin_positive: Forward declarative sentence preserving both subject and object verbatim.
   Example for (The Wellstone, author, Wil McCarthy, written by):
   "The Wellstone's author is Wil McCarthy."
2. origin_negative: Reverse declarative sentence starting verbatim with the object and placing the subject later.
   Example: "Wil McCarthy wrote The Wellstone."
3. qa_positive_negative: Forward QA with subject in the question and object verbatim as the answer after "? ".
   Example: "The Wellstone is whose work? Wil McCarthy."
4. qa_negative_positive: Reverse QA with object in the question and subject verbatim as the answer after "? ".
   Example: "Wil McCarthy is author of what? The Wellstone."
5. qa_negative_negative: A second distinct reverse QA using the inverse expression naturally, followed by "? " and the subject verbatim.
   Example: "Wil McCarthy's work is what? The Wellstone."
6. test_F1: Forward evaluation query (anchored on subject, asking for object).
   Example: "Who is The Wellstone's author?"
7. test_F2: Forward evaluation query (relation-variant phrasing, anchored on subject, asking for object).
   Example: "Whose work is The Wellstone?"
8. test_R1: Reverse evaluation query (anchored on object, asking for subject).
   Example: "What is Wil McCarthy author of?"
9. test_R2: Reverse evaluation query (inverse-relation phrasing, anchored on object, asking for subject).
   Example: "What is Wil McCarthy's work?"

CRITICAL RULES:
- All sentences must be grammatically natural English and preserve entity strings verbatim.
- Never include "whom/what" or "what/whom".
- Never produce "of of" or other doubled prepositions.
- Keep every question strictly free of the target answer entity.

Output ONLY a JSON array with one object per input tuple.
```

### 2.3 Targeted Reverse Relation Expression (`RRE` / `origin_negative`) Refinement Prompt / 互逆关系陈述定向重构提示模板

To eliminate unnatural surface word order caused by naive entity swapping, the `origin_negative` (`RRE`) field across all 48 relations undergoes targeted refinement enforcing object-first grammatical order and singular roles or natural active verbs:

为消除简单实体交换导致的非自然语序与复数谓词病句，互逆关系陈述字段 `origin_negative`（对应论文中的 `RRE` 视图）进一步采用 `gpt-5`（`temperature = 0.2`，`batch_size = 20`，`max_tokens = 4096`）执行全量定向重构：

```text
You are an expert in knowledge representation. For EACH numbered tuple (subject, relation, object, reverse_relation), generate ONE high-quality REVERSED declarative sentence (origin_negative) where the entity order is GENUINELY REVERSED compared to the forward statement.

HARD REQUIREMENTS (any violation -> invalid):
1. OBJECT must be the grammatical subject (appear FIRST in the sentence, before the main verb).
2. Both subject string and object string must appear VERBATIM (case-sensitive substring match).
3. Natural, grammatical English. No questions. No placeholders (whom/what, ___, etc.).
4. Do NOT use plural noun phrases as singular predicates (e.g., never produce "people born in", "people educated in", "people who study at", "people who work at", "people who live in", "people died in", "people who died in", "people who died of", or "students/alumni"). Use SINGULAR roles or natural verbs instead.
5. The sentence must convey THE SAME FACT with accurate relational direction (e.g., an employer employs the subject; never invert employer/employee roles).

PREFERRED CONSTRUCTIONS:
- Pattern A (OBJECT is the SINGULAR_ROLE of SUBJECT):
  "Honolulu is the birthplace of Barack Obama."
  "Texas A&M University is the employer of Leonard M. Pike."
- Pattern B (OBJECT VERBs SUBJECT):
  "Wil McCarthy wrote The Wellstone."
  "Texas A&M University employs Leonard M. Pike."
- Pattern C (OBJECT has SUBJECT as a SINGULAR_ROLE):
  "Brera Academy has Giovanni Spertini as one of its alumni."

Output ONLY a JSON array, one object per input tuple in order:
[{"id": 1, "origin_negative": "..."}, ...]
```

### 2.4 Open-Weight LLM (`Qwen2.5-7B-Instruct`) Multi-View Prompt / 开源大语言模型多视图构造提示模板

For fully open-weight offline data construction (verified in Paper §4.3 on the stratified 48-relation benchmark subset using `Qwen2.5-7B-Instruct` in `bfloat16`), the model receives only raw `(subject, relation, object, r_inv_open)` JSON inputs with the following system prompt (`temperature = 0.0` primary pass; `temperature = 0.3` retry on rule-rejected outputs; `max_new_tokens = 312`):

```text
Write five English training views for the given fact. Return ONE JSON object only, with these string keys.
origin_positive: natural declarative sentence about the subject, using both names verbatim.
origin_negative: reverse declarative sentence. Begin with the object verbatim, then use a natural verb or a singular role, with the exact subject later. Keep the same meaning. An employer employs the subject.
qa_positive_negative: differently worded question containing the subject, followed by "? " and the object verbatim.
qa_negative_positive: reverse question containing the object, followed by "? " and the subject verbatim.
qa_negative_negative: a different reverse question using the inverse expression naturally, followed by "? " and the subject verbatim.
Use the appropriate who, what or where. Do not use placeholders, doubled prepositions or plural roles as singular nouns. Never use the following phrases in origin_negative: people born in, people educated in, people who study at, people who work at, people who live in, people died in, people who died in, people who died of
```

**User Message Format (Single-Tuple JSON Input)**:

```json
{"subject": "The Wellstone", "relation": "author", "object": "Wil McCarthy", "r_inv_open": "written by"}
```

---

## 3. API Invocation Schema / 模型 API 调用格式

```json
{
  "model": "Qwen/Qwen2.5-7B-Instruct",
  "temperature": 0.0,
  "max_tokens": 312,
  "messages": [
    {
      "role": "system",
      "content": "<Stage 2 System Prompt>"
    },
    {
      "role": "user",
      "content": "{\"subject\": \"The Wellstone\", \"relation\": \"author\", \"object\": \"Wil McCarthy\", \"r_inv_open\": \"written by\"}"
    }
  ]
}
```

**Expected Validated JSON Response**:

```json
{
  "origin_positive": "The Wellstone's author is Wil McCarthy.",
  "origin_negative": "Wil McCarthy wrote The Wellstone.",
  "qa_positive_negative": "The Wellstone is whose work? Wil McCarthy.",
  "qa_negative_positive": "Wil McCarthy is author of what? The Wellstone.",
  "qa_negative_negative": "Wil McCarthy's work is what? The Wellstone."
}
```

---

## 4. Deterministic Assembly of the 5 Complementary Training Views / 五类互补关系监督视图的确定性组装规范

Once offline quality validation completes (see [`quality_validation_rules.md`](./quality_validation_rules.md)), the five complementary relation alignment views defined in **Paper Table 1** are assembled deterministically from the validated record fields without any further LLM calls:

| View Acronym | View Name (CN / EN) | Source Field(s) & Deterministic Assembly Rule | Loss Supervision Span |
| :--- | :--- | :--- | :--- |
| **CFE** | 规范事实陈述<br>Canonical Fact Expression | `origin_positive`<br>e.g., `"The Wellstone's author is Wil McCarthy."` | Full sequence |
| **IER** | 逆向实体检索<br>Inverse Entity Retrieval | `qa_negative_positive` (split at `?` into prompt & target `subject`)<br>e.g., `"Wil McCarthy is author of what?"` $\rightarrow$ `" The Wellstone"` | Target answer span |
| **RRE** | 互逆关系陈述<br>Reverse Relation Expression | `origin_negative`<br>e.g., `"Wil McCarthy wrote The Wellstone."` | Full sequence |
| **RVFR** | 关系变体正向检索<br>Relation-Variant Forward Retrieval | `qa_positive_negative` (split at `?` into prompt & target `object`)<br>e.g., `"The Wellstone is whose work?"` $\rightarrow$ `" Wil McCarthy"` | Target answer span |
| **FCIR** | 事实条件逆向检索<br>Fact-Conditioned Inverse Retrieval | `"{origin_positive} Question: {reverse_question} Answer:"` $\rightarrow$ `" {subject}"`<br>(where `{reverse_question}` is the question prefix of `qa_negative_negative`, falling back to `qa_negative_positive`) | Target answer span only (prevents shallow prefix copying) |
