# Template 4. PRD.md (high, xhigh)

Split from `templates.md` (keeps section numbers). Shared rules, frontmatter, part files: [templates.md](templates.md).

## 4. PRD.md (high, xhigh)

Input: `BRIEF.md` in the same folder. Before writing, check the BRIEF has at least 5/7: problem, users,
scope (including Ngoài scope), ≥ 3 main work parts, success criteria, constraints, code context. More than 2
missing → stop, report what is missing. 1–2 missing → report, infer the missing parts as `[GIẢ ĐỊNH]`.

The PRD says WHAT + WHY, not HOW.

```markdown
## 1. Tổng quan
## 2. Business Goals + Success Metrics
## 3. Personas & Use cases
## 4. User Stories
## 5. Functional Requirements (high-level)
## 6. Non-Functional Requirements
## 7. Business Rules
## 8. Constraints, Assumptions & Rủi ro
## 9. Out of scope
## 10. Success Metrics & KPIs
## 11. Release Plan
## 12. Open Questions và quyết định
## Lịch sử đổi
```

**1. Tổng quan**: problem, goal, scope, audience; point to BRIEF sections 1 and 3, write only what is new.
Add a table **Khác với hành vi hiện tại**: `Chủ đề | Hiện tại (path:line) | V1 | Quyết định`.

**2. Business Goals + Success Metrics**: business goals (fewer support tickets, higher activation…)
and the metrics that prove them.

**3. Personas & Use cases**: personas from the app's real roles (shop owner, staff, student, storefront
customer), 1–2 use cases per persona.

**4. User Stories**: grouped by Epic.

```markdown
### Epic 1 — <tên>
| ID | User story | FR | Xong khi |
| --- | --- | --- | --- |
| US-01 | Là merchant, tôi muốn <hành động>, để <lợi ích>. | FR-02, FR-03 | <một câu kết quả quan sát được> |
```

The "Xong khi" column is a summary result; Given/When/Then AC live only in SRS (never copied to two places).

**5. Functional Requirements (high-level)**: capabilities per Epic, in words, each line pointing to an FR in SRS
(`→ FR-04, FR-05`). Do not define `FR-xx` here.

**6. Non-Functional Requirements**: constraint groups (performance, security, i18n, durability) in words, pointing to
`NFR-xx` in SRS.

**7. Business Rules**: business rules in words, pointing to `BR-xx` in SRS.

**8. Constraints, Assumptions & Rủi ro**: appetite (max dev+test days), new Shopify scopes, protected
customer data, plan, surface (admin, storefront, checkout), API limits. Technical assumptions point to `A-xx`
in SRS. Risks: table `R-xx | Rủi ro | Cách giảm` (merchant loses data, money, trust; places where dev easily gets stuck).

**9. Out of scope**: what a reader could reasonably expect but is deliberately not done, with the reason. A bare
negative ("không có lỗi") is not out of scope.

**10. Success Metrics & KPIs**: event or BigQuery table, baseline, pass threshold, date to read, who reads.
Not measurable yet → `Q-xx` plus the work to build the measurement.

**11. Release Plan**: phases; how installed shops receive the change (on by default or not, which plans get it,
migrate/backfill, which shops first, which signal means stop, help doc or announcement needed).

**12. Open Questions và quyết định**

The only place `D-xx`/`Q-xx` are defined for size high, xhigh; BRIEF section 11 only points here.

```markdown
### Cần chốt
- **Q-01** — <ai chốt>: <câu hỏi>. Đề xuất: <mặc định>. Được: <…>. Mất: <…>. Chặn: <bước>.

### Đã chốt ngày 27/11/2026 (<người chốt>)
| ID | Quyết định | Phương án bị loại | Được / mất |
| --- | --- | --- | --- |
| D-13 | Export chỉ có All và Selected | Export theo kết quả search | Được: count và file cùng nguồn; mất: muốn xuất kết quả search phải chọn tay |

### Đang đề xuất
| ID | Đề xuất | Được / mất | Người cần chốt |
| --- | --- | --- | --- |
```

Do not invent features the BRIEF lacks: whatever the BRIEF does not say becomes a `Q-xx`.
