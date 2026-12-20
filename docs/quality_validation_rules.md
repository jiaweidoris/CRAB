# Deterministic Quality Validation & Template Normalization Rules

# 确定性质量校验规范与 48 类关系语法模板映射表

## 1. Five Deterministic Quality Validation Rules / 五项确定性质量校验与模板规范化规则

To guarantee structural validity, entity fidelity, and accurate relational direction across both commercial APIs and open-weight LLMs of varying scales, every Stage 1 and Stage 2 output record must pass the following **5 deterministic quality validation rules** before entering the training or evaluation corpus:

为保障不同规模生成模型在离线构造阶段的结构规范性、实体保真度与关系方向准确性，两阶段生成结果统一执行以下 **5 项确定性质量校验与模板规范化规则**：

---

### Rule 1: Schema & Structural Completeness Check / 规则 1：结构完整性校验

- **JSON Parseability**: Strip optional Markdown code fences (`` ```json ... ``` ``) and verify that the model output parses cleanly into a valid JSON object (or JSON array of objects matching batch order).
- **Exact Key Matching & Non-Empty Length**: Verify that every required key (`origin_positive`, `origin_negative`, `qa_positive_negative`, `qa_negative_positive`, `qa_negative_negative`, and `test_F1`, `test_F2`, `test_R1`, `test_R2` for benchmark construction) is a non-empty string with stripped character length $\ge 5$ (and $\ge 8$ for `origin_negative`).

---

### Rule 2: Placeholder & Anomaly Phrase Filtering / 规则 2：占位符与异常短语过滤

- **Unresolved Interrogative Placeholders**: Reject any field containing unresolved slash-separated placeholders:
  - `"whom/what"`
  - `"what/whom"`
- **Doubled Prepositions**: Reject any field containing duplicated prepositions such as `"of of"`.
- **Ungrammatical Plural-as-Singular Predicates**: Reject any reverse statement or question containing banned plural-role phrases used as singular predicates:
  - `"people born in"`
  - `"people educated in"`
  - `"people who study at"`
  - `"people who work at"`
  - `"people who live in"`
  - `"people died in"`
  - `"people who died in"`
  - `"people who died of"`

---

### Rule 3: Verbatim Dual-Entity Coverage Check / 规则 3：双实体原名覆盖校验

- **Exact Surface Preservation**: Verify that `origin_positive` contains **both** the original `subject` surface string $s$ and `object` surface string $o$ verbatim without paraphrasing, transliteration drift, or abbreviation.
- Both `subject` and `object` must also appear in `origin_negative` (checked case-insensitively for full benchmark RRE audit and verbatim for strict generation gating).

---

### Rule 4: Reverse Entity Order & Semantic Direction Audit / 规则 4：逆向词序与关系方向校验

- **Object-First Grammatical Reversal**:
  - Under strict open-weight generation gating, `origin_negative` must start verbatim with `object` ($o$) and contain `subject` ($s$) strictly in the trailing substring after $o$.
  - Under full-corpus RRE quality auditing (`70,723` constructed facts in Paper Table 3), each `origin_negative` is deterministically scored into three categories:
    - `good` (`70,103` facts, `99.12%`): passes all entity coverage, banned-phrase, and semantic-direction checks, with `pos(object) < pos(subject)` confirming genuine object-first entity reversal;
    - `paraphrase` (`615` facts, `0.87%`): grammatically valid and entity-complete without banned phrases, but expresses the relation without placing `object` before `subject`;
    - `fail` (`5` facts, `0.01%`): violates length, entity coverage, banned-phrase, or directional constraints.
- **Semantic Direction Guardrails**: For direction-sensitive asymmetric relations such as `employer`, explicitly reject role-inverted strings (e.g., `"<subject>'s employee"` or `"<object> is ...'s employee"` when `<object>` is the employer).

---

### Rule 5: QA Boundary Splitting, Zero Answer Leakage, Deduplication & Deterministic Template Normalization / 规则 5：问答切分、去重与确定性语法模板回退

- **Unique QA Boundary Splitting**: Each QA field (`qa_positive_negative`, `qa_negative_positive`, `qa_negative_negative`) must split cleanly into a question prefix ending with `"?"` and a trailing target answer (`object` for forward QA; `subject` for reverse QAs), even when entity titles themselves contain internal punctuation.
- **Anchor Presence & Zero Answer Leakage**:
  - Every question prefix must contain the queried anchor entity (`subject` for forward queries; `object` for reverse queries).
  - Whenever the target answer string is not a substring of the anchor entity itself, the question prefix must be **strictly free of the target answer entity** (checked via case-insensitive whole-word boundary matching `(?<!\w)<answer>(?!\w)`).
- **Reverse QA Diversity**: The two reverse training QA fields `qa_negative_positive` and `qa_negative_negative` must not be identical strings.
- **Retry & 48-Relation Deterministic Grammar Template Normalization**:
  - Any item failing Rules 1–5 on the primary pass (`temperature = 0.0`) is retried once (`temperature = 0.3`).
  - Any item still failing after retry is normalized deterministically using the **48-relation singular-role / noun-phrase grammar table** below (without claiming false inverse uniqueness on one-to-many relations):
    - `origin_positive`: `"{ForwardPhrase(A)} is {B}."` (capitalized initial letter)
    - `origin_negative`: `"{B} is {ForwardPhrase(A)}."`
    - `qa_positive_negative`: `"What is {ForwardPhrase(A)}? {B}."`
    - `qa_negative_positive`: `"What is {InversePhrase(B)}? {A}."`
    - `qa_negative_negative`: `"Which entity is {InversePhrase(B)}? {A}."`

---

## 2. Deterministic Forward & Inverse Noun-Phrase Templates for All 48 Relations / 48 类可逆关系确定性语法模板表

In the table below, `{a}` denotes the `subject` entity and `{b}` denotes the `object` entity:

| # | Relation (`r`) | Inverse Relation (`reverse_relation`) | Deterministic Forward Phrase `ForwardPhrase(a)` | Deterministic Inverse Phrase `InversePhrase(b)` |
| ---: | :--- | :--- | :--- | :--- |
| 1 | `author` | `written by` | `the author of {a}` | `the work written by {b}` |
| 2 | `based on` | `basis for` | `the source material for {a}` | `the adaptation of {b}` |
| 3 | `capital` | `capital of` | `the capital of {a}` | `the jurisdiction whose capital is {b}` |
| 4 | `cast member` | `appears in cast of` | `a cast member of {a}` | `the production featuring {b}` |
| 5 | `child` | `parent` | `a child of {a}` | `the parent of {b}` |
| 6 | `composer` | `composed` | `the composer of the music for {a}` | `the work with music composed by {b}` |
| 7 | `conflict` | `involved in conflict` | `the conflict involving {a}` | `the participant in the conflict {b}` |
| 8 | `creator` | `created` | `the creator of {a}` | `the creation of {b}` |
| 9 | `developer` | `developed` | `the developer of {a}` | `the product developed by {b}` |
| 10 | `director` | `directed` | `the director of {a}` | `the work directed by {b}` |
| 11 | `distributed by` | `distributor of` | `the distributor of {a}` | `the work distributed by {b}` |
| 12 | `drafted by` | `drafted` | `the team that drafted {a}` | `the player drafted by {b}` |
| 13 | `educated at` | `students/alumni` | `the institution that educated {a}` | `the person educated at {b}` |
| 14 | `employer` | `employee` | `the employer of {a}` | `the employee of {b}` |
| 15 | `father` | `child` | `the father of {a}` | `the child of {b}` |
| 16 | `follows` | `followed by` | `the predecessor of {a}` | `the successor to {b}` |
| 17 | `founded by` | `founded` | `the founder of {a}` | `the organization founded by {b}` |
| 18 | `headquarters location` | `headquarters of` | `the location of the headquarters of {a}` | `the organization headquartered in {b}` |
| 19 | `legislated by` | `legislates` | `the legislative body that enacted {a}` | `the law enacted by {b}` |
| 20 | `location` | `located entities` | `the location of {a}` | `the entity located in {b}` |
| 21 | `location of formation` | `formed in` | `the place where {a} was formed` | `the group formed in {b}` |
| 22 | `lyrics by` | `wrote lyrics for` | `the lyricist of {a}` | `the song with lyrics by {b}` |
| 23 | `manufacturer` | `manufactures` | `the manufacturer of {a}` | `the product made by {b}` |
| 24 | `member of` | `has member` | `the group to which {a} belongs` | `the member of {b}` |
| 25 | `mother` | `child` | `the mother of {a}` | `the child of {b}` |
| 26 | `mouth of the watercourse` | `river/source of mouth` | `the body of water into which {a} flows` | `the watercourse that flows into {b}` |
| 27 | `notable work` | `creator of notable work` | `a notable work by {a}` | `the creator known for {b}` |
| 28 | `occupant` | `occupied by` | `the occupant of {a}` | `the place occupied by {b}` |
| 29 | `operator` | `operates` | `the operator of {a}` | `the entity operated by {b}` |
| 30 | `owned by` | `owns` | `the owner of {a}` | `the property owned by {b}` |
| 31 | `part of` | `has part` | `the whole that includes {a}` | `the component of {b}` |
| 32 | `part of the series` | `series includes` | `the series that includes {a}` | `the installment in {b}` |
| 33 | `participant in` | `has participant` | `the event in which {a} participated` | `the participant in {b}` |
| 34 | `performer` | `performed by` | `the performer of {a}` | `the work performed by {b}` |
| 35 | `place of birth` | `people born in` | `the birthplace of {a}` | `the person born in {b}` |
| 36 | `place of death` | `people who died in` | `the place where {a} died` | `the person who died in {b}` |
| 37 | `place served by transport hub` | `served by transport hub` | `the place served by {a}` | `the transport hub serving {b}` |
| 38 | `present in work` | `work contains` | `the work in which {a} appears` | `the entity appearing in {b}` |
| 39 | `producer` | `produced` | `the producer of {a}` | `the work produced by {b}` |
| 40 | `production company` | `produced by` | `the production company behind {a}` | `the work produced by {b}` |
| 41 | `publisher` | `published` | `the publisher of {a}` | `the work published by {b}` |
| 42 | `record label` | `signed artist` | `the record label associated with {a}` | `the act or recording associated with the label {b}` |
| 43 | `residence` | `residents` | `the place of residence of {a}` | `the resident of {b}` |
| 44 | `screenwriter` | `screenwritten by` | `the screenwriter of {a}` | `the work scripted by {b}` |
| 45 | `series` | `has series` | `the series to which {a} belongs` | `the work in the series {b}` |
| 46 | `spouse` | `spouse` | `the spouse of {a}` | `the spouse of {b}` |
| 47 | `winner` | `won` | `the winner of {a}` | `the competition won by {b}` |
| 48 | `work location` | `works at` | `the place where {a} worked` | `the person who worked in {b}` |

---

## 3. Valid-Answer-Set (`S_recip`) Deterministic Verification Rules (Paper §4.1) / 有效答案集合三层核验与对称互逆补全规范

For complementary one-to-many evaluation (`Table 5` & `Table 6`), valid answer sets are constructed strictly from verified benchmark triples without introducing unverified external guesses:

1. **Verified Knowledge-Base Triple Foundation**: Candidate entities are aggregated exclusively from the `70,491` query-complete valid evaluation triples derived from entity-aligned `T-REx` and `zsRE` across the 100% manually verified 48 reversible relation schemas (`38,807` unique reverse keys: `31,563` single-valued and `38,928` multi-valued inverse facts).
2. **Manually Verified Deterministic Symmetric & Reciprocal Completion**:
   - `mother` / `father` $\Rightarrow$ `child`: `(s, mother|father, o)` deterministically completes `(o, child, s)`;
   - Uniquely evidenced `child` $\Rightarrow$ `mother` / `father`: `(s, child, o)` completes `(o, role, s)` **if and only if** `s` has a single unambiguous parental role (`mother` or `father`) attested in the corpus;
   - Symmetric `spouse` $\Leftrightarrow$ `spouse`: `(s, spouse, o)` deterministically completes `(o, spouse, s)`;
   - Co-directional `series` $\Leftrightarrow$ `part of the series`: both relations point from work to series in the source KBs and share equivalent target sets along the same direction.
3. **Normalized Whole-Entity Deduplication & Exact Matching**: Whitespace is collapsed, text is lowercased, trailing periods are stripped while **preserving internal commas within entity names**, and evaluation switches from substring matching to **exact normalized whole-entity matching** to prevent short-token false positives across multi-entity sets.
