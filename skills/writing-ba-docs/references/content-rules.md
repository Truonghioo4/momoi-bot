# Content rules

**FR** (Functional requirement)
- Derive FRs from user flows and business rules, do not list them from nothing. One checkable behavior
  per FR: who does what, under which condition, observable result.
- An FR says **what**, not **how**. Endpoints, collections or data tables, indexes, function names go in
  SPEC (high, xhigh) or BRIEF sections 4–7. Exception: technical limits the merchant can feel (file limit, link retention time).
- Each FR has a line `Nguồn: US-xx, D-xx` (or "suy ra — <người duyệt>") and ends with a line
  `AC: AC-01, AC-04`. An FR without a source is a sign of self-added scope.

**AC** (Acceptance criteria): one format only, because Midorima only accepts lines
**starting with** `AC-n` (`**`, `-`, `|` may precede it). A `### AC-01` heading is not read.

```
**AC-01** · Template và điểm vào (FR-01, FR-02)
- **Given** shop có 1 khóa Published và chưa có học viên
- **When** merchant mở Students và chọn `Import students`
- **Then** modal mở ở bước Upload, có link `Download template`; tải template không đổi dữ liệu shop
- **Kiểm ở:** unit
```

- Testers must not need to read code to test: **Given** is buildable (the tester can
  create that data), **When** is exactly one action, **Then** is observable on UI, file or email, no DB checks.
- Each AC has a line `- **Kiểm ở:** unit | real app` (Midorima's run modes).
- An `AC-` is only what the flow's own checks verify at the assigned Level (low: unit; medium/high: unit and real app
  by Midorima). Checks by people outside the flow (staging QA, the owner's visual review) go under
  `### Kiểm sau bàn giao` at the end of the AC section: plain lines, no `AC-` code, not part of done.
- Docs have a **Hướng dẫn test** section (BRIEF §9 low, medium; SRS §3.9 high and up): how to build the data, with sample
  files (CSV…) attached to the ticket or placed in the feature folder when an AC needs a file; no `path:line` pointers.
- Include negative cases ("không tạo trùng", "không gửi email"). The ticket's AC set covers four groups when applicable:
  happy · biên (edge) · lỗi (error) · phân quyền (permission: another shop cannot see the data).
- An FR with more than 5–6 AC gets split.
- A dropped AC keeps its number, written `~~AC-12~~ · Đã bỏ: <lý do>`, so it is not counted as an AC missing a TC.

**ID**: `US-` · `FR-` · `NFR-` · `BR-` (business rule) · `DR-` (data) · `UC-` (use case) · `AC-` ·
`D-` (decision) · `R-` (risk) · `Q-` (question to decide) · `A-` (assumption, dependency with owner and deadline,
in SRS) · `TC-` (QA's). Two digits (`FR-01`). Each ID is defined in exactly one place: `US`, `D`, `R`, `Q` in
PRD (high, xhigh: `R` in PRD §8; BRIEF §6 and SPEC §13 only point to it or add a mitigation) or BRIEF (low, medium); `FR`, `NFR`, `BR`, `DR`, `UC`, `AC`, `A` in SRS (high and up) or BRIEF (low, medium).
Never reuse, never renumber; on removal leave a "Đã bỏ" line. Lower layers cite upper-layer IDs, never copy
the text.

**Decisions**: each `D-xx` has a one-line Được/Mất (gain/loss). Separate tables **Đã chốt ngày …** and **Đang đề xuất**
(with a column for who must decide). An AC that rests on an open `Q-xx` or a proposal is one placeholder line,
`**AC-nn** · chờ Q-xx: <hành vi một câu>`, no Given/When/Then; written in full once the owner answers
(`spec approved` or `spec changes`). Full ACs for proposals got dropped within minutes before.
