# CRAB: 48-Relation Open-Relation Bidirectional Factual Benchmark

# 课程感知关系对齐的大语言模型双向事实知识建模基准（CRAB Benchmark）

> **Curriculum-Aware Relation Alignment for Bidirectional Factual Knowledge Modeling in Large Language Models**

---

## 1. 概述 / Overview

大语言模型在通过有监督微调注入新增事实知识时普遍存在“逆转诅咒”（Reversal Curse）现象：模型在“$A$ 的关系 $r$ 是 $B$”形式的正向事实上完成微调后，往往难以在逆向查询中由客体 $B$ 与互逆关系 $\bar{r}$ 稳定恢复主体 $A$。既有评测基准多局限于少量人工固定模板的封闭关系，难以刻画真实开放知识场景下普遍存在的关系表达多样性以及**一对多逆向映射异质性**。

**CRAB Benchmark** 是基于公开实体对齐知识库 **T-REx** 与 **zsRE** 构建的 **48 类开放关系双向事实基准**。该基准通过“**阶段一可逆关系筛选 $\rightarrow$ 阶段二模式约束多视图生成 $\rightarrow$ 五项确定性质量校验与语法模板规范化**”的离线构造流程，将原始知识三元组 $(s, r, o)$ 统一扩展为语义对齐的正逆向事实陈述、多视角训练问答字段及四类严格隔离的双向评测查询（`F1`、`F2`、`R1`、`R2`），完整发布 **`70,491` 条查询完备的双向事实记录**（共 **`281,964` 条四向评测查询**、**`38,807` 个唯一逆向查询键**），支持单参考子串匹配评测、基于有效答案集合（`S_recip`）的一对多精确匹配评测，以及单值双向一致性评测。

*The **CRAB Benchmark** is a large-scale **48-relation open-relation bidirectional factual benchmark** constructed from public entity-aligned knowledge bases (**T-REx** and **zsRE**). Through an offline pipeline combining Stage 1 reversible relation screening, Stage 2 schema-constrained multi-view verbalization, and five deterministic quality validation rules with grammar-template normalization, each factual triple $(s, r, o)$ is expanded into aligned forward/reverse declarative statements, multi-view QA supervision fields, and four isolated evaluation queries (`F1`, `F2`, `R1`, `R2`). This repository publicly releases the complete **`70,491`-fact query-complete benchmark** (`281,964` evaluation queries across `48` reversible relations and `38,807` unique reverse keys), together with a stratified quick-preview sample, the 48-relation schema table, construction prompt templates, and deterministic quality validation specifications.*

---

## 2. 仓库目录结构 / Repository Structure

| 路径 / Path | 规模 / Scale | 内容说明 / Description |
| :--- | :--- | :--- |
| [`data/crab_bidirectional_benchmark_full.jsonl.gz`](./data/crab_bidirectional_benchmark_full.jsonl.gz) | `70,491` 条事实 / `281,964` 条查询<br>`5.43 MiB`（解压后 `51.10 MiB`） | **完整全量基准数据集**：覆盖全部 `48` 类可逆关系、`38,807` 个唯一逆向查询键，每条记录均含全部 14 个非空规范字段（零缺失查询、零重复记录） / Complete full-scale 48-relation bidirectional factual benchmark |
| [`data/crab_bidirectional_facts_sample_2400.jsonl`](./data/crab_bidirectional_facts_sample_2400.jsonl) | `2,400` 条事实 / `9,600` 条查询<br>`1.74 MiB` | **分层快速预览样本**：按 48 类关系分层抽取（每类 `50` 条），可直接在线浏览、无需解压，与全量基准字段模式完全一致 / Stratified browser-preview sample (`50` per relation, verbatim subset of full benchmark) |
| [`data/relations_48_schema.json`](./data/relations_48_schema.json) | `48` 类关系模式元数据<br>`43.4 KiB` | **48 类可逆关系模式映射表**：含全局统计、正向/逆向关系定义、参考问句模板、确定性短语回退模板及单/多值逆向基数分布 / Full schema metadata, templates, and inverse cardinality breakdown |
| [`data/SHA256SUMS.txt`](./data/SHA256SUMS.txt) | `3` 项 SHA-256 校验值 | **数据完整性校验文件**：用于核验 `data/` 下全部基准文件的 SHA-256 哈希值 / Cryptographic checksums for all released data files |
| [`docs/stage1_reversible_relation_screening.md`](./docs/stage1_reversible_relation_screening.md) | 文档规范 | 阶段一：可逆关系准入/排除准则、结构化提示模板与 API 调用规范 / Stage 1 reversible relation screening prompt & protocol |
| [`docs/stage2_multiview_fact_generation.md`](./docs/stage2_multiview_fact_generation.md) | 文档规范 | 阶段二：多视图事实生成提示、`RRE` 定向重构提示、开源模型（`Qwen2.5-7B-Instruct`）构造提示与五视图（`CFE`/`IER`/`RRE`/`RVFR`/`FCIR`）确定性组装规范 / Stage 2 multi-view generation prompts & 5-view assembly |
| [`docs/quality_validation_rules.md`](./docs/quality_validation_rules.md) | 文档规范 | 5 项确定性质量校验规则、48 类关系确定性语法模板表及有效答案集合（`S_recip`）三层核验规范 / Five deterministic quality validation rules & valid-answer-set specification |
| [`docs/data_dictionary.md`](./docs/data_dictionary.md) | 文档规范 | 全量基准与模式表字段字典、实体归一化与单/多值逆向基数计算说明 / Complete data dictionary & cardinality normalization reference |

---

## 3. 快速加载 / Quick Start

使用 Python 标准库 `gzip` 与 `json` 即可直接流式读取全量基准数据集（`70,491` 条记录），无需额外第三方依赖：

```python
import gzip, json

with gzip.open("data/crab_bidirectional_benchmark_full.jsonl.gz", "rt", encoding="utf-8") as f:
    records = [json.loads(line) for line in f]
```

校验全部数据文件完整性：

```bash
cd data && shasum -a 256 -c SHA256SUMS.txt   # Linux: sha256sum -c SHA256SUMS.txt
```

---

## 4. 基准统计信息 / Benchmark Statistics

| 统计维度 / Statistic | 数值 / Value | 说明 / Description |
| :--- | :--- | :--- |
| 数据来源 / Source KBs | `T-REx` + `zsRE` | 公开实体对齐知识库三元组（原始构造 `70,723` 条：`T-REx` `63,222` + `zsRE` `7,501`） |
| 可逆关系类别数 / Reversible Relations | `48` | 100% 完成关系级逆关系描述人工复核，单类关系规模 `1,018`–`1,500` 条 |
| 全量基准事实数 / Full Benchmark Facts | `70,491` | 查询完备有效评测事实（`T-REx` `63,035` 条 + `zsRE` `7,456` 条，精确记录零重复） |
| 四向测试查询总数 / Evaluation Queries | `281,964` | 每条事实严格包含 2 条正向查询（`F1`、`F2`）与 2 条逆向查询（`R1`、`R2`），零缺失 |
| 唯一逆向查询键数 / Unique Reverse Keys | `38,807` | 按归一化 `(norm(object), relation)` 统计的唯一逆向查询键总数 |
| 单值 / 多值逆向事实分布 / Inverse Cardinality | `31,563` (`44.78%`) / `38,928` (`55.22%`) | 刻画真实开放关系场景下显著的一对多逆向映射异质性（双向均单值事实 `31,311` 条） |
| `RRE` 自动质量审计 / RRE Quality Audit | `70,103 good` / `615 paraphrase` / `5 fail` | 原始构造全集审计结果（经 6 轮 $\times$ 500 条分层人工抽检迭代收紧；最终全量有效集 `0 fail`） |
| 分层快速预览子集 / Quick-Preview Sample | `2,400` | 完整覆盖全部 `48` 类关系（每类 `50` 条，共 `9,600` 条测试查询），为全量基准的精确子集 |

---

## 5. 数据字段模式说明 / Data Schema Specification

### 5.1 基准记录字段（`crab_bidirectional_benchmark_full.jsonl.gz` 与 `crab_bidirectional_facts_sample_2400.jsonl`）

全量压缩文件与快速预览样本采用完全一致的 **14 字段 JSONL 模式**，每行对应一条独立、完整的 JSON 事实对象（详见 [`docs/data_dictionary.md`](./docs/data_dictionary.md)）：

| 字段名 / Field | 类型 | 角色 / Role | 语义说明 / Description |
| :--- | :--- | :--- | :--- |
| `source` | `string` | 元数据 | 原始三元组来源公开知识库（`"T-REx"` 或 `"zsRE"`） |
| `subject` | `string` | 核心实体 $s$ | 原始事实三元组的主体实体（逆向查询目标答案） |
| `relation` | `string` | 原关系 $r$ | 归一化后的正向开放关系名称（共 48 类） |
| `object` | `string` | 核心实体 $o$ | 原始事实三元组的客体实体（正向查询目标答案、逆向查询锚点实体） |
| `reverse_relation` | `string` | 逆关系 $\bar{r}$ | 经阶段一生成并人工复核的规范互逆关系描述 |
| `origin_positive` | `string` | 训练视图 **CFE** | 规范正向事实陈述（主体在前、客体在后，原样保留双实体名称） |
| `origin_negative` | `string` | 训练视图 **RRE** | 互逆关系陈述（客体作语法主语置于句首、主体在后，采用自然动词或单数角色） |
| `qa_positive_negative` | `string` | 训练视图 **RVFR** | 关系变体正向问答（问句锚定 `subject`，`"? "` 后接目标答案 `object`） |
| `qa_negative_positive` | `string` | 训练视图 **IER** | 逆向实体检索问答（问句锚定 `object`，`"? "` 后接目标答案 `subject`） |
| `qa_negative_negative` | `string` | 训练视图 **FCIR** 问句源 | 逆关系表述的逆向问答（与 `origin_positive` 及 `subject` 离线确定性组合为 `FCIR` 视图） |
| `test_F1` | `string` | 正向测试查询 `F1` | 直接正向评估问句（给定 `subject` 与原关系 $r$，预测 `object`） |
| `test_F2` | `string` | 正向测试查询 `F2` | 关系重述正向评估问句（给定 `subject` 与互逆语义重述，预测 `object`） |
| `test_R1` | `string` | 逆向测试查询 `R1` | 原关系归属式逆向评估问句（给定 `object` 与原关系归属表达，恢复 `subject`） |
| `test_R2` | `string` | 逆向测试查询 `R2` | 互逆关系直接逆向评估问句（给定 `object` 与逆关系 $\bar{r}$，恢复 `subject`） |

### 5.2 单条记录示例 / Example Record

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

### 5.3 48 类关系模式元数据（`data/relations_48_schema.json`）

`data/relations_48_schema.json` 包含全量统计摘要（`benchmark_summary`）以及 48 类可逆关系（`relations`）的结构化元数据，涵盖 `relation_id`、`relation`、`reverse_relation`、正逆向参考问句模板、确定性单数短语回退模板、全量与有效样本计数、`T-REx`/`zsRE` 来源拆分，以及唯一逆向查询键数、单值/多值比例、最大逆向扇出和映射结构类别。

---

## 6. 构造流程与质量校验文档 / Construction & Validation Documentation

1. **阶段一：可逆关系筛选与逆关系生成** — [`docs/stage1_reversible_relation_screening.md`](./docs/stage1_reversible_relation_screening.md)
2. **阶段二：模式约束多视图生成与五视图确定性组装** — [`docs/stage2_multiview_fact_generation.md`](./docs/stage2_multiview_fact_generation.md)
3. **五项确定性质量校验、48 类语法模板与有效答案集合核验** — [`docs/quality_validation_rules.md`](./docs/quality_validation_rules.md)
4. **数据字典与逆向基数计算规范** — [`docs/data_dictionary.md`](./docs/data_dictionary.md)

---

## 7. 代码发布说明 / Code Availability

训练与评测代码正在整理中，后续将补充发布。

*Training and evaluation code is currently being organized and will be released in a future update.*

---

## 8. 致谢 / Acknowledgements

本基准底层原始知识三元组源自公开实体对齐知识库 [T-REx](https://hadyelsahar.github.io/t-rex/) 与 [zsRE](http://nlp.cs.washington.edu/zeroshot/)（基于 Wikidata 知识图谱），谨向相关开源数据社区致谢。
