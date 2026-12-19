# CRAB: Open-Relation Bidirectional Factual Benchmark

# 课程感知关系对齐的大语言模型双向事实知识建模方法（CRAB）

> **Curriculum-Aware Relation Alignment for Bidirectional Factual Knowledge Modeling in Large Language Models**

---

## 开源说明 / Release Notice

> **本仓库目前已整理并公开两阶段数据构造提示模板、确定性质量校验规范、48 类可逆关系模式映射表及开放关系双向事实语料样本，供审稿专家及研究社区查阅与验证数据质量；完整全量基准数据集及全部训练与评测代码将在论文正式录用后全面开源发布。**
>
> *This repository currently releases the two-stage schema-constrained data construction prompt templates, deterministic quality validation rules, the 48-relation reversible schema table, and a stratified multi-view bidirectional factual corpus sample for peer review and data quality verification. The complete full-scale benchmark dataset together with all training and evaluation code will be publicly released upon formal acceptance of the paper.*

---

## 1. 简介 / Overview

大语言模型在有监督微调注入新增事实时普遍面临“逆转诅咒”（Reversal Curse）问题，即模型在“$A$ 的关系 $r$ 是 $B$”形式的正向事实上微调后，难以在逆向查询中由客体 $B$ 与互逆关系 $\bar{r}$ 稳定恢复主体 $A$。既有评测多局限于少量人工编写模板的封闭关系，难以反映真实开放知识场景中普遍存在的关系表达多样性与**一对多逆向映射异质性**。

为此，**CRAB** 基于公开实体对齐知识库 **T-REx** 与 **zsRE** 构建了覆盖 **48 类开放关系**的多视图双向事实基准（Open-Relation Bidirectional Factual Benchmark）。该基准通过“**阶段一可逆关系筛选 $\rightarrow$ 阶段二模式约束多视图生成 $\rightarrow$ 五项确定性质量校验与语法模板回退**”的离线数据构造流程，将原始知识三元组 $(s, r, o)$ 扩展为语义对齐的正逆向事实陈述、多形式问答监督与严格字段隔离的四类双向测试查询（`F1`、`F2`、`R1`、`R2`），支持单参考子串匹配主评测、有效答案集合精确匹配评测以及单值双向同对率评测。

---

## 2. 仓库目录结构 / Repository Structure

```text
CRAB/
├── README.md                                        # 基准概述、统计指标、字段定义与查阅说明
├── prompts/
│   ├── stage1_reversible_relation_screening.md      # 阶段一：可逆关系筛选提示模板与 API 调用规范
│   ├── stage2_multiview_fact_generation.md          # 阶段二：多视图事实生成提示模板、API 格式与五视图组装规范
│   └── quality_validation_rules.md                  # 5 项确定性质量校验规则、48 类关系语法模板与有效答案集核验规范
└── data/
    ├── relations_48_schema.json                     # 48 类可逆关系模式映射表（含逆关系、模板与单/多值统计分布）
    └── crab_bidirectional_facts_sample_2400.jsonl   # 分层代表性双向事实语料样本（48 类关系 × 50 条 = 2,400 条完备记录）
```

---

## 3. 基准统计信息 / Benchmark Statistics

| 统计维度 / Statistic | 数值 / Value | 说明 / Description |
| :--- | :--- | :--- |
| 数据来源 / Source KBs | `T-REx` + `zsRE` | 公开实体对齐知识库三元组（`T-REx` 63,222 条，`zsRE` 7,501 条） |
| 可逆关系类别数 / Relation Types | `48` | 100% 完成关系级逆关系描述人工复核 |
| 构造事实总数 / Constructed Facts | `70,723` | 单类关系规模 `1,018`–`1,500` 条，精确三元组零重复 |
| 构造双向查询总数 / Constructed Queries | `282,892` | 每条事实含 2 条正向查询（`F1`、`F2`）与 2 条逆向查询（`R1`、`R2`） |
| 多值逆向事实占比 / Multi-Valued Ratio | `55.3%` | 真实开放关系场景下显著的一对多逆向映射特征 |
| `RRE` 自动质量审计 / RRE Quality Audit | `70,103 good` / `615 paraphrase` / `5 fail` | 结合 6 轮 $\times$ 500 条按关系分层人工抽检迭代收紧过滤规则 |
| 完备有效评测事实数 / Valid Eval Facts | `70,491` | 测试查询完备样本（共 `281,964` 条测试查询，`38,807` 个唯一逆向查询键） |
| 单值 / 多值有效评测分布 | `31,563` / `38,928` | 逆向单值事实占 `44.78%`，逆向多值事实占 `55.22%` |
| 当前公开分层语料样本 / Released Sample | `2,400` | 完整覆盖全部 `48` 类关系（每类关系分层抽样 `50` 条完备记录，共 `9,600` 条测试查询） |

---

## 4. 数据字段模式说明 / Data Schema Specification

### 4.1 语料样本字段（`data/crab_bidirectional_facts_sample_2400.jsonl`）

每行对应一条独立、完整的 JSON 事实对象，包含以下 **14 个规范化字段**：

| 字段名 / Field | 类型 | 角色 / Role | 语义说明 / Description |
| :--- | :--- | :--- | :--- |
| `source` | `string` | 元数据 | 原始三元组来源公开知识库（`"T-REx"` 或 `"zsRE"`） |
| `subject` | `string` | 核心实体 $s$ | 原始事实三元组的主体实体（逆向查询的目标答案） |
| `relation` | `string` | 原关系 $r$ | 归一化后的正向开放关系名称（共 48 类） |
| `object` | `string` | 核心实体 $o$ | 原始事实三元组的客体实体（正向查询的目标答案、逆向查询的锚点实体） |
| `reverse_relation` | `string` | 逆关系 $\bar{r}$ | 经阶段一生成并人工复核的语义互逆关系描述 |
| `origin_positive` | `string` | 训练视图 **CFE** | 规范正向事实陈述（主体在前、客体在后，原样保留双实体名称） |
| `origin_negative` | `string` | 训练视图 **RRE** | 互逆关系陈述（客体作语法主语置于句首、主体在后，采用自然动词或单数角色） |
| `qa_positive_negative` | `string` | 训练视图 **RVFR** | 关系变体正向问答（问句锚定 `subject`，`"? "` 后接目标答案 `object`） |
| `qa_negative_positive` | `string` | 训练视图 **IER** | 逆向实体检索问答（问句锚定 `object`，`"? "` 后接目标答案 `subject`） |
| `qa_negative_negative` | `string` | 训练视图 **FCIR** 问句源 | 逆关系表述的逆向问答（与 `origin_positive` 及 `subject` 离线确定性组合为 `FCIR` 视图） |
| `test_F1` | `string` | 正向测试查询 1 | 直接正向评估问句（给定 `subject` 与原关系 $r$，预测 `object`） |
| `test_F2` | `string` | 正向测试查询 2 | 关系重述正向评估问句（给定 `subject` 与互逆语义重述，预测 `object`） |
| `test_R1` | `string` | 逆向测试查询 1 | 原关系归属式逆向评估问句（给定 `object` 与原关系归属表达，恢复 `subject`） |
| `test_R2` | `string` | 逆向测试查询 2 | 互逆关系直接逆向评估问句（给定 `object` 与逆关系 $\bar{r}$，恢复 `subject`） |

### 4.2 单条语料样本示例 / Sample Record

```json
{
  "source": "T-REx",
  "subject": "The Wellstone",
  "relation": "author",
  "object": "Wil McCarthy",
  "reverse_relation": "written by",
  "origin_positive": "The Wellstone's author is Wil McCarthy.",
  "origin_negative": "Wil McCarthy wrote The Wellstone.",
  "qa_positive_negative": "The Wellstone is whose work? Wil McCarthy.",
  "qa_negative_positive": "Wil McCarthy is author of what? The Wellstone.",
  "qa_negative_negative": "Wil McCarthy's work is what? The Wellstone.",
  "test_F1": "Who is The Wellstone's author?",
  "test_F2": "Whose work is The Wellstone?",
  "test_R1": "What is Wil McCarthy author of?",
  "test_R2": "What is Wil McCarthy's work?"
}
```

### 4.3 48 类关系模式表字段（`data/relations_48_schema.json`）

`data/relations_48_schema.json` 汇总了全量基准统计（`benchmark_summary`）以及全部 48 类可逆关系（`relations`）的详细元数据：
- `relation_id`、`relation`、`reverse_relation`：关系编号、正向关系名与经人工复核的逆关系表达；
- `forward_question_template`、`reverse_question_template`：阶段一生成的正逆向参考问句模板；
- `deterministic_forward_phrase`、`deterministic_inverse_phrase`：用于开源模型确定性回退规范化的单数名词短语模板；
- `constructed_fact_count`、`valid_evaluation_fact_count`、`source_breakdown`：全量构造事实数、完备评测事实数及 `T-REx` / `zsRE` 来源分布；
- `unique_reverse_keys`、`single_valued_inverse_count`、`multi_valued_inverse_count`、`multi_valued_inverse_ratio`、`max_inverse_fanout`、`mapping_structure`：该关系在逆向条件 $(o, \bar{r})$ 下的唯一查询键数、单值/多值样本分布、最大扇出基数及映射结构类型。

---

## 5. 两阶段构造流程与确定性质量校验查阅指南 / Construction & Validation Docs

1. **阶段一（可逆关系筛选与逆关系生成）**：详见 [`prompts/stage1_reversible_relation_screening.md`](./prompts/stage1_reversible_relation_screening.md)，包含候选关系准入/排除准则、结构化提示模板与标准 Chat Completions JSON 调用参数。
2. **阶段二（多视图事实生成与五视图离线组装）**：详见 [`prompts/stage2_multiview_fact_generation.md`](./prompts/stage2_multiview_fact_generation.md)，包含主基准多视图提示模板、`RRE` 互逆关系陈述定向重构提示模板、基于公开权重开源大语言模型 `Qwen2.5-7B-Instruct` 的离线构造提示模板，以及五类互补监督视图（`CFE`、`IER`、`RRE`、`RVFR`、`FCIR`）的确定性组合规则。
3. **五项确定性质量校验与有效答案集合核验**：详见 [`prompts/quality_validation_rules.md`](./prompts/quality_validation_rules.md)，完整列出结构完整性、占位符与异常短语过滤、双实体原名覆盖、逆向词序与语义方向、问答切分去重与 **48 类关系确定性语法模板回退表**，以及一对多评测中有效答案集合的三层确定性核验规则。

---

## 6. 致谢 / Acknowledgements

本基准底层原始知识三元组源自公开数据集 [T-REx](https://hadyelsahar.github.io/t-rex/) 与 [zsRE](http://nlp.cs.washington.edu/zeroshot/)（基于 Wikidata 知识图谱），谨向相关开源数据社区致谢。
