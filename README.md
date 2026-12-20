# CRAB

此仓库为 **课程感知关系对齐的大语言模型双向事实知识建模方法（CRAB）** 的官方仓库。

> **Curriculum-Aware Relation Alignment for Bidirectional Factual Knowledge Modeling in Large Language Models**

## 简介

大语言模型在通过有监督微调注入新增事实知识时普遍存在“逆转诅咒”（Reversal Curse）现象：模型在“A 的关系 r 是 B”形式的正向事实上微调后，往往难以在逆向查询中由客体 B 与互逆关系恢复主体 A。**CRAB** 面向开放关系知识场景，在不改动因果语言模型架构与自回归推理范式的前提下，协同集成**模式约束的离线多视角构造流程**、**五类互补关系对齐视图**与**事实状态感知课程调度**，在保持正向事实知识的同时显著提升双向一致访问能力。

## 方法概述

- **模式约束的离线多视角构造**：采用“阶段一可逆关系筛选 → 阶段二统一模式约束多视图生成 → 五项确定性质量校验与语法模板规范化”的离线构造流程，无需针对单类关系手工编写训练模板；离线校验完成后，模型训练与推理阶段均不再调用任何生成式模型。
- **五类互补关系对齐视图**：由已校验的事实字段离线确定性组装 `CFE`、`IER`、`RRE`、`RVFR`、`FCIR` 五类互补监督视图，从声明式表征、实体检索、互逆关系编码与条件检索多个语义接口协同约束同一事实。
- **事实状态感知课程对齐（FPS + IMC）**：微调前离线估计冻结基座模型的**事实先验强度（Factual Prior Strength, FPS）**与开放关系中的**逆向映射复杂度（Inverse Mapping Complexity, IMC）**，联合刻画单值/多值逆向异质性与先验掌握程度，并在标准自回归目标与 LoRA 微调下通过渐进式视图调度协调正向知识保持与逆向关系对齐。

| 视图 | 名称 | 来源字段与构造方式 | 损失监督范围 |
| :--- | :--- | :--- | :--- |
| **CFE** | 规范事实陈述（Canonical Fact Expression） | `origin_positive` | 完整序列 |
| **IER** | 逆向实体检索（Inverse Entity Retrieval） | `qa_negative_positive` | 目标答案区间 |
| **RRE** | 互逆关系陈述（Reverse Relation Expression） | `origin_negative` | 完整序列 |
| **RVFR** | 关系变体正向检索（Relation-Variant Forward Retrieval） | `qa_positive_negative` | 目标答案区间 |
| **FCIR** | 事实条件逆向检索（Fact-Conditioned Inverse Retrieval） | `origin_positive` + `qa_negative_negative` 问句前缀 → `subject` | 目标答案区间 |

## 数据集

本仓库完整公开基于公开实体对齐知识库 **T-REx** 与 **zsRE** 构建的 **48 类开放关系双向事实基准**，共包含 **`70,491`** 条查询完备的双向事实记录（`T-REx` `63,035` 条 + `zsRE` `7,456` 条）、**`281,964`** 条严格隔离的四向评测查询（正向 `F1`/`F2` 与逆向 `R1`/`R2`，零缺失、零重复）及 **`38,807`** 个唯一逆向查询键（单值逆向事实 `31,563` 条、占 `44.78%`；多值逆向事实 `38,928` 条、占 `55.22%`；双向均单值事实 `31,311` 条），用于评测开放知识场景下的双向事实建模与一对多逆向泛化能力。

### 仓库文件

| 路径 | 规模 | 说明 |
| :--- | :--- | :--- |
| [`data/crab_bidirectional_benchmark_full.jsonl.gz`](data/crab_bidirectional_benchmark_full.jsonl.gz) | `70,491` 条事实 / `281,964` 条查询（`5.43 MiB`） | 全量 48 类开放关系双向事实基准，每条记录含完整 14 个非空规范字段（解压后 `51.10 MiB`） |
| [`data/crab_bidirectional_facts_sample_2400.jsonl`](data/crab_bidirectional_facts_sample_2400.jsonl) | `2,400` 条事实 / `9,600` 条查询（`1.74 MiB`） | 按 48 类关系分层抽样的快速预览子集（每类 `50` 条），无需解压即可直接浏览 |
| [`data/relations_48_schema.json`](data/relations_48_schema.json) | `48` 类关系模式（`43.4 KiB`） | 全局统计摘要、正逆向关系定义、参考问句模板、确定性回退短语及单/多值逆向基数分布 |
| [`data/SHA256SUMS.txt`](data/SHA256SUMS.txt) | `3` 项校验值 | `data/` 下全部数据文件的 SHA-256 完整性校验清单 |
| [`docs/stage1_reversible_relation_screening.md`](docs/stage1_reversible_relation_screening.md) | 构造文档 | 阶段一可逆关系准入/排除准则、结构化提示模板与 API 调用规范 |
| [`docs/stage2_multiview_fact_generation.md`](docs/stage2_multiview_fact_generation.md) | 构造文档 | 阶段二多视图生成提示、`RRE` 定向重构提示、开源模型构造提示与五视图组装规范 |
| [`docs/quality_validation_rules.md`](docs/quality_validation_rules.md) | 校验文档 | 五项确定性质量校验规则、48 类关系语法回退模板表与有效答案集合（`S_recip`）核验规则 |
| [`docs/data_dictionary.md`](docs/data_dictionary.md) | 数据字典 | 14 字段 JSONL 结构、关系模式元数据字段以及实体归一化与逆向基数计算说明 |

## 快速使用

使用 Python 标准库 `gzip` 与 `json` 即可直接读取全量基准数据，无需额外依赖：

```python
import gzip, json

with gzip.open("data/crab_bidirectional_benchmark_full.jsonl.gz", "rt", encoding="utf-8") as f:
    records = [json.loads(line) for line in f]
```

校验全部数据文件完整性：

```bash
cd data && shasum -a 256 -c SHA256SUMS.txt   # Linux 可使用 sha256sum -c SHA256SUMS.txt
```

### 数据样例

全量基准与分层预览子集均采用统一的 14 字段 JSONL 格式（完整字段说明见 [`docs/data_dictionary.md`](docs/data_dictionary.md)）：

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

## 代码说明

**Code: Coming soon.** 训练与评测脚本正在整理与清理中，将在后续版本中开源发布（Training and evaluation scripts are being cleaned up and will be released in a future update）。

## 致谢

本基准原始知识三元组基于公开实体对齐知识库 [T-REx](https://hadyelsahar.io/t-rex/) 与 [zsRE](https://nlp.cs.washington.edu/zeroshot/) 构建，感谢相关开源社区的贡献。
