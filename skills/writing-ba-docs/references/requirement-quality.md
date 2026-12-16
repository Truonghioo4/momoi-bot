# Requirement quality

Use when writing or reviewing FR/AC. Sources: ISO/IEC/IEEE 29148 (via secondary sources: NASA SE Handbook, SEBoK,
Femmer 2016), BABOK, INVEST (Bill Wake 2003), Cucumber Gherkin reference, Humanizing Work.

## 1. A good FR

| Criterion | Ask | Failure sign |
|---|---|---|
| Necessary | Drop this FR: what behavior does the system lose? | Nothing lost → delete |
| Right layer | Does the FR state behavior, or has it slipped into endpoint/collection/function? | Has API, Firestore, index names → move to SPEC |
| Unambiguous | Would two readers build two different things? | Has words from `banned-words.md`, the pronoun "nó" |
| Complete | Enough thresholds, conditions, limits that code need not guess? | "Tối đa", "nhanh" without a number |
| Singular | One FR, one capability? | Sentence with "và/hoặc" joining two different behaviors → split |
| Feasible | Within Shopify API, scope, plan limits? | Needs a scope the app lacks, exceeds rate limit |
| Verifiable | Can an AC with an observable Then be written? | No AC can be written → FR still vague |
| Correct | Has a source (ticket, decision `D-xx`, PO answer)? | No source → `[GIẢ ĐỊNH]` or `Q-xx` |

Also:
- Write affirmative sentences. When a negative is required ("không gửi email"), say what the system does instead.
- One concept, one name across the whole doc set (if "học viên", not "student" here and "khách" there).
- Where facts are missing: write the best estimate with reason and decider, then create a `Q-xx`. Never write `TBD`.

**Whole doc set:** no contradictions (PRD, SRS, prototype say the same thing), consistent terms, two-way
traceability: US → FR → AC → TC, and in reverse, so the impact of changing one FR can be assessed.

## 2. Classification (BABOK) and placement

| Type | Example | Lives in |
|---|---|---|
| Business | Goals, merchant/business problem, metric | BRIEF (Vấn đề, Tiêu chí thành công), PRD section 1 |
| Stakeholder | Needs of one role | PRD user story `US-xx` |
| Solution: functional | What the system does | SRS `FR-xx` (size low, medium: BRIEF section 3 Phạm vi and AC section) |
| Solution: non-functional | Limits, security, i18n, durability | SRS `NFR-xx` |
| Transition | Backfill of old data, shops installed before the feature | Separate FR, marked as transition work |

## 3. User story: INVEST

- **Independent**: can be done in any order (not always possible, but aim for it).
- **Negotiable**: the story keeps the core idea; details are decided gradually via `D-xx`.
- **Valuable**: has value to the merchant. Split stories vertically through all layers, never "the backend part".
- **Estimable**, **Small**: clear enough to estimate; a few person-days.
- **Testable**: if no checkable AC can be written, the story is still vague.

Sentence form: `Là <role>, tôi muốn <hành động>, để <lợi ích>.` The last column points to FR.

## 4. AC: Given/When/Then

- **Given**: context already in place (shop data, permissions, config). Contains no user action.
- **When**: a single event, caused by a person or the system.
- About 3–5 steps. Keep concrete business values (row counts, status names) since QA needs the oracle; drop
  mechanical UI detail ("click nút xanh góc phải").
- Declarative test: would this sentence need editing if the implementation changed? If yes, rewrite it as behavior.

## 5. Splitting a story or FR

Try in order, stop at the first way that yields evenly sized parts and lets you drop the low-value part:
1. By flow step (upload → map → review → result).
2. By operation (create / edit / delete; the word "quản lý" is often the signal).
3. By business rule variant (new / existing / revoked student).
4. By data variant, input method.
5. Simple first, complex later.

For a Shopify app, do **not** use "performance later": the 5-second webhook limit and rate limits are constraints
from the first story.
