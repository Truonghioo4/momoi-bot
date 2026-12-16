# Template 5. SRS.md (high, xhigh)

Split from `templates.md` (keeps section numbers). Shared rules, frontmatter, part files: [templates.md](templates.md).

## 5. SRS.md (high, xhigh)

Per IEEE 830, refines the PRD; no implementation yet (schema, API signatures go in SPEC).

```markdown
## 1. Introduction
## 2. Overall Description
## 3. Specific Requirements
### 3.1 External Interface Requirements
### 3.2 Functional Requirements
### 3.3 Non-Functional Requirements
### 3.4 Data Requirements
### 3.5 Business Rules
### 3.6 Use Case flows
### 3.7 Errors & recovery
### 3.8 Ngoài phạm vi
### 3.9 Hướng dẫn test
## 4. Traceability Matrix
## Lịch sử đổi
```

**1. Introduction**: Purpose, Scope, Glossary (only easily misread terms), References, Overview. First line: which PRD
version the SRS refines.

**2. Overall Description**: Perspective (where it sits in the app), Functions (summary), Users, Constraints,
Assumptions, Apportioning (parts left for a later version). Assumptions and dependencies go in one table with owner and deadline:

```markdown
| ID | Nội dung | Sai thì ảnh hưởng | Chủ | Hạn |
| --- | --- | --- | --- | --- |
| A-01 | Mọi shop đang cài đã có scope `write_customers` | FR-07, NFR-02 | Dev | Trước khi duyệt SPEC |
```

**3.1 External Interface Requirements**: UI (which screens), software (Shopify Admin API, webhook, Firebase),
communication (email, Slack). Behavior level, not signatures yet.

**3.2 Functional Requirements**: grouped by module; one block per FR, its AC right below it.

```markdown
#### FR-05 — Validate và review
Nguồn: US-02, D-18
Priority: Must
Description: <hành vi, một ý>
Input: <dữ liệu vào, ai kích hoạt>
Processing:
1. <quy tắc kiểm được, có ngưỡng số>
2. <…> (BR-03)
Output: <kết quả quan sát được>
Dependencies: FR-03, BR-03
AC: AC-04, AC-05

**AC-04** · Phân biệt hai loại trùng (FR-05) · biên
- **Given** file có hai dòng `an@example.com` khác hoa thường và một dòng `binh@example.com` đã là học viên
- **When** merchant mở Review
- **Then** hai dòng An đều invalid do trùng trong file; Bình được nhận là học viên đã có, không bị loại
- **Kiểm ở:** unit
```

- `Priority`: MoSCoW (Must, Should, Could, Won't).
- Each AC states its group at the end of its first line (happy, biên, lỗi, phân quyền).

**3.3 Non-Functional Requirements**: `- **NFR-01** — Integrity: <ràng buộc có con số>` by group
Performance, Security, Reliability, Usability, Maintainability, Compliance, Scalability (drop the line for groups
that do not apply). No number yet → point to `A-xx`. Language: list all of en, de, es, fr, it, ja.

**3.4 Data Requirements**: `- **DR-01** — <thực thể>: <thuộc tính nghiệp vụ, vòng đời, giữ bao lâu, ai
thấy>`. Concept level; collections and fields go in SPEC section 3.

**3.5 Business Rules**: `- **BR-01** — <luật kiểm được>. Nguồn: <D-xx hoặc ticket>`.

**3.6 Use Case flows**: `#### UC-01 — <tên>` with Actor, preconditions, numbered main flow, alternate and error
flows (which step they return to), postconditions. Branching flows get a `mermaid flowchart`.

**3.7 Errors & recovery**: table `Tình huống | Phản hồi cho merchant | Hành động tiếp theo / dữ liệu đã
thay đổi`. Review it with `edge-cases.md`.

**3.8 Ngoài phạm vi**: what QA may think was forgotten but is deliberately not done. Point to PRD section 9, add
only what the SRS refines.

```markdown
| Không làm | Vì sao / quyết định | Thay bằng / để bản sau |
| --- | --- | --- |
| Gửi email ghi danh từ import | Mail cap 100 người nhận/ngày (D-08) | Merchant tự thông báo; xem lại ở V2 |
```

**3.9 Hướng dẫn test**: how to build the data for the ACs (content-rules), then `Kiểm sau bàn giao` lines if any
(checks outside the flow, no `AC-` code).

**4. Traceability Matrix**: each PRD US has at least one FR; no orphan FR.

```markdown
| US | FR | AC |
| --- | --- | --- |
| US-01 | FR-01, FR-02 | AC-01, AC-02, AC-05 |
```
