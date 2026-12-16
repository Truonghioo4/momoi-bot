# Template 6. SPEC.md (medium, high, xhigh)

Split from `templates.md` (keeps section numbers). Shared rules, frontmatter, part files: [templates.md](templates.md).

## 6. SPEC.md (medium, high, xhigh)

Size medium has no PRD/SRS: the SPEC refines the BRIEF; risks and questions point to BRIEF §6/§10 and `Q-xx` in the BRIEF.

HOW to build, detailed enough for dev to split into tasks; length follows the feature, not a quota. BA writes it, dev
reads it as an approved plan: if it diverges from code, dev asks BA, never edits the SPEC.

```markdown
## 1. Introduction
## 2. System Architecture
## 3. Data Model
## 4. API Design
## 5. Business Logic / Services
## 6. Frontend Design
## 7. Background Jobs
## 8. Integrations
## 9. Security
## 10. Non-Functional Implementation
## 11. Testing Strategy
## 12. Migration Plan
## 13. Open Questions & Risks
## 14. Traceability Matrix
## 15. Sequence Diagrams
## Lịch sử đổi
```

**Anti-guessing rule (mandatory)**: every collection, field, route, function, file, webhook topic, scope name in the
SPEC carries exactly one label:
- `path:line`: exists, just read (record the code-read date in section 1);
- `MỚI`: to be created, named per the convention seen in the sample file (point to the sample file);
- `CHƯA VERIFY`: a guess, with how to check; the check step comes first in the order of work.

Architecture decisions with trade-offs: record the options considered and why one was chosen. Needs someone to
choose (change database, event architecture, infra cost) → `Q-xx` in PRD section 12, do not decide yourself.

**1. Introduction**: Purpose, References (which PRD, SRS versions), Glossary, Design Goals, code-read date.

**2. System Architecture**: context, components (what runs in functions, admin, storefront), stack
decisions with trade-offs.

**3. Data Model**: Firestore collections as a table or YAML (no TypeScript interfaces): field, type,
required, example, label. Indexes to add, security rules, BigQuery sync if any. Point to `DR-xx`.

**4. API Design**: auth; route catalog `Method | Path | Role | Request | Response | Notes | Nhãn`;
webhooks (topic, duplicates, ordering, respond within 5 seconds); error codes; Shopify rate limits.

**5. Business Logic / Services**: per service: responsibility, JSDoc-style method signatures (no function
bodies), side effects, error cases; point to `FR-xx`, `BR-xx`.

**6. Frontend Design**: routes, pages, shared components, state, forms, empty/error/loading states.

**7. Background Jobs**: scheduled, Firestore triggers, PubSub; how they are idempotent, retry, timeout.

**8. Integrations**: Shopify API (scope), email (cap per `emailAbuseGuard.js`), Slack, storage.

**9. Security**: per-shop authorization (other shops cannot see data), security rules, audit log,
protected customer data.

**10. Non-Functional Implementation**: how each `NFR-xx` is met (cache, 250-item pagination, batch).

**11. Testing Strategy**: unit, integration, E2E; seed data; which AC is checked at which layer (matching the
AC's `Kiểm ở` line).

**12. Migration Plan**: old data, backfill, settings seed, backward compatibility, rollback.

**13. Open Questions & Risks**: technical mitigations for the `R-xx` of PRD §8 (a new technical risk is added
to PRD §8, not defined here); questions point to `Q-xx` in PRD (do not define new `Q` here).

**14. Traceability Matrix**: each SRS FR (size medium: each BRIEF §9 AC) has at least one place in the SPEC.

```markdown
| FR | SPEC | Endpoint / service |
| --- | --- | --- |
| FR-05 | §5 ImportService, §4 | `POST /students/import/validate` (MỚI) |
```

**15. Sequence Diagrams**: `mermaid sequenceDiagram` for the most multi-step flows (max 5; fewer for features
with few flows).
