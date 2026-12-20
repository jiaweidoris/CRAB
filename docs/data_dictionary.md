# Data Dictionary & Schema Reference

# CRAB 基准数据字典与字段规范

## 1. Released Data Files / 数据文件清单

All benchmark data artifacts live under `data/` and share cryptographic integrity checksums in `data/SHA256SUMS.txt`.

所有基准数据文件均位于 `data/` 目录下，并在 `data/SHA256SUMS.txt` 中提供标准 SHA-256 完整性校验值：

| File Path | Format | Records | Size | Description / 说明 |
| :--- | :--- | ---: | ---: | :--- |
| `data/crab_bidirectional_benchmark_full.jsonl.gz` | Gzipped JSON Lines (UTF-8) | `70,491` | `5.43 MiB` (`51.10 MiB` uncompressed) | Complete 48-relation query-complete bidirectional factual benchmark (`281,964` test queries, `38,807` unique reverse keys) / 完整全量 48 类开放关系双向事实基准 |
| `data/crab_bidirectional_facts_sample_2400.jsonl` | Plain JSON Lines (UTF-8) | `2,400` | `1.74 MiB` | Stratified browser-preview sample (`48` relations $\times$ `50` records, `9,600` test queries; verbatim subset of the full benchmark) / 按关系分层抽样的快速预览子集 |
| `data/relations_48_schema.json` | JSON (UTF-8) | `48` relations | `43.4 KiB` | Global benchmark statistics, 48 reversible relation definitions, question templates, deterministic phrases, and inverse cardinality metadata / 全局统计与 48 类可逆关系模式元数据表 |
| `data/SHA256SUMS.txt` | Plain Text | `3` hashes | `0.3 KiB` | SHA-256 checksums for verifying all data files / 全部数据文件的 SHA-256 校验清单 |

### Integrity Verification / 完整性校验

```bash
cd data && shasum -a 256 -c SHA256SUMS.txt
# On Linux:
cd data && sha256sum -c SHA256SUMS.txt
```

---

## 2. Benchmark Record Schema / 双向事实记录字段规范

Both `data/crab_bidirectional_benchmark_full.jsonl.gz` (`70,491` records) and `data/crab_bidirectional_facts_sample_2400.jsonl` (`2,400` records) follow the exact same **14-field JSONL schema**. Every line is a self-contained UTF-8 JSON object with all 14 fields non-empty.

| Field Name | Type | Role / 角色 | Detailed Specification / 语义说明 |
| :--- | :--- | :--- | :--- |
| `source` | `string` | KB Provenance | Public source knowledge base of the original triple: `"T-REx"` (`63,035` full benchmark facts) or `"zsRE"` (`7,456` full benchmark facts). |
| `subject` | `string` | Subject Entity $s$ | Original subject entity surface form (forward query anchor; reverse query gold target). |
| `relation` | `string` | Forward Relation $r$ | Normalized open-relation label belonging to the 48 verified reversible relation classes. |
| `object` | `string` | Object Entity $o$ | Original object entity surface form (forward query gold target; reverse query anchor). |
| `reverse_relation` | `string` | Inverse Relation $\bar{r}$ | Standardized natural inverse relation expression produced in Stage 1 and 100% manually verified. |
| `origin_positive` | `string` | View **CFE** | Canonical forward declarative statement (`subject` before `object`, preserving both entity surface strings). |
| `origin_negative` | `string` | View **RRE** | Reverse relation declarative statement (`object` placed as grammatical subject before `subject`, using singular roles or active verbs). |
| `qa_positive_negative` | `string` | View **RVFR** | Relation-variant forward QA pair (`"<question>? <object>."`, anchored on `subject`). |
| `qa_negative_positive` | `string` | View **IER** | Inverse entity retrieval QA pair (`"<question>? <subject>."`, anchored on `object`). |
| `qa_negative_negative` | `string` | View **FCIR** Source | Inverse-phrased reverse QA pair (`"<question>? <subject>."`); its question prefix is combined deterministically with `origin_positive` and `subject` to construct the **FCIR** view. |
| `test_F1` | `string` | Forward Query `F1` | Direct forward evaluation query anchored on `subject`, asking for `object`. |
| `test_F2` | `string` | Forward Query `F2` | Relation-rephrased forward evaluation query anchored on `subject`, asking for `object`. |
| `test_R1` | `string` | Reverse Query `R1` | Original-relation reverse evaluation query anchored on `object`, asking for `subject`. |
| `test_R2` | `string` | Reverse Query `R2` | Inverse-relation reverse evaluation query anchored on `object`, asking for `subject`. |

---

## 3. Relation Schema Metadata (`data/relations_48_schema.json`) / 48 类关系模式表字段说明

`data/relations_48_schema.json` contains two top-level objects:

### 3.1 `benchmark_summary`

- `benchmark_name`, `source_knowledge_bases`, `num_relations`: benchmark identifier, public KB sources (`["T-REx", "zsRE"]`), and relation count (`48`).
- `constructed_facts_total` (`70,723`), `constructed_source_breakdown` (`T-REx: 63,222`, `zsRE: 7,501`), `constructed_queries_total` (`282,892`), `multi_valued_inverse_ratio_constructed` (`0.5529`), `rre_quality_audit` (`good: 70,103`, `paraphrase: 615`, `fail: 5`): upstream Stage 2 construction statistics.
- `valid_evaluation_facts_total` (`70,491`), `valid_evaluation_source_breakdown` (`T-REx: 63,035`, `zsRE: 7,456`), `valid_evaluation_queries_total` (`281,964`): query-complete benchmark totals matching `data/crab_bidirectional_benchmark_full.jsonl.gz`.
- `unique_reverse_keys_valid` (`38,807`), `single_valued_inverse_facts_valid` (`31,563`), `multi_valued_inverse_facts_valid` (`38,928`), `two_way_single_valued_facts_valid` (`31,311`), `multi_valued_inverse_ratio_valid` (`0.5522`): exact inverse-key cardinality and two-way single-valued partition statistics.
- `full_benchmark_file`, `full_benchmark_facts_total`, `full_benchmark_queries_total`, `sample_preview_file`, `sample_preview_facts_total`, `sample_preview_facts_per_relation`: file pointers and record counts for the released full and preview files.

### 3.2 `relations[]` (48 entries)

Each entry describes one reversible relation class:

| Field | Type | Description / 说明 |
| :--- | :--- | :--- |
| `relation_id` | `int` | 1-indexed identifier (`1`–`48`), sorted by constructed fact count descending then alphabetically. |
| `relation` | `string` | Forward relation name $r$. |
| `reverse_relation` | `string` | Verified inverse relation expression $\bar{r}$. |
| `forward_question_template` | `string` | Stage 1 forward reference question template with `[A]` placeholder. |
| `reverse_question_template` | `string` | Stage 1 reverse reference question template with `[B]` placeholder. |
| `deterministic_forward_phrase` | `string` | Singular noun-phrase forward fallback template (`{a}` = subject). |
| `deterministic_inverse_phrase` | `string` | Singular noun-phrase inverse fallback template (`{b}` = object). |
| `screening_rationale` | `string` | Stage 1 semantic invertibility justification. |
| `constructed_fact_count` | `int` | Total triples constructed for this relation (`1,018`–`1,500`). |
| `valid_evaluation_fact_count` | `int` | Query-complete facts in `crab_bidirectional_benchmark_full.jsonl.gz` (`1,018`–`1,500`). |
| `source_breakdown` | `object` | Constructed triple counts from `T-REx` and `zsRE`. |
| `unique_reverse_keys` | `int` | Number of unique normalized reverse keys `(norm(object), relation)` in the full benchmark. |
| `single_valued_inverse_count` | `int` | Valid facts whose reverse key maps to exactly 1 normalized subject. |
| `multi_valued_inverse_count` | `int` | Valid facts whose reverse key maps to $\ge 2$ distinct normalized subjects. |
| `multi_valued_inverse_ratio` | `float` | `multi_valued_inverse_count / valid_evaluation_fact_count`. |
| `max_inverse_fanout` | `int` | Maximum number of distinct valid subjects sharing a single reverse key in this relation. |
| `mapping_structure` | `string` | Structural category (`predominantly_single_valued`, `symmetric_predominantly_single_valued`, `mixed_one_to_many`, `predominantly_multi_valued`). |
| `sample_count_in_release` | `int` | Number of stratified preview records in `crab_bidirectional_facts_sample_2400.jsonl` (`50` per relation). |

---

## 4. Deterministic Entity Normalization & Reverse Cardinality / 实体归一化与逆向基数定义

To reproduce the exact `38,807` unique reverse keys, `31,563` single-valued inverse facts, `38,928` multi-valued inverse facts, and `31,311` two-way single-valued facts directly from `data/crab_bidirectional_benchmark_full.jsonl.gz`:

1. **Normalization function `norm(x)`**: collapse consecutive whitespace to a single space, strip leading/trailing whitespace, lowercase, and strip trailing periods (`.`) while preserving internal punctuation such as commas inside entity names.
2. **Reverse key**: `(norm(record["object"]), record["relation"])`. A fact is **single-valued inverse** iff its reverse key maps to exactly 1 distinct `norm(subject)` across the `70,491` records; otherwise it is **multi-valued inverse**.
3. **Two-way single-valued subset**: facts that are simultaneously single-valued under both reverse key `(norm(object), relation)` and forward key `(norm(subject), relation)` (`31,311` facts).
4. **Symmetric & reciprocal completion (`S_recip`)**: see [`quality_validation_rules.md`](./quality_validation_rules.md) Section 3 for the exact corpus-only valid-answer-set rules (`mother`/`father` $\leftrightarrow$ `child`, `spouse` $\leftrightarrow$ `spouse`, and `series` $\leftrightarrow$ `part of the series`).
