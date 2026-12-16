# Template 3. BRIEF.md (all sizes)

Split from `templates.md` (keeps section numbers). Shared rules, frontmatter, part files: [templates.md](templates.md).

## 3. BRIEF.md (all sizes)

**Short version (size low)**: only five sections, each with the same content as in the full version below; AC per
content rules, still covering all four groups when applicable.

```markdown
## 1. Mục tiêu
## 2. Bối cảnh code hiện tại (đã khảo sát)
## 3. Phạm vi
## 4. Acceptance criteria
## 5. Thứ tự làm
## Lịch sử đổi
```

**Full version (size medium and up)**:

Before writing, split the note into three kinds: (a) stated explicitly by the sender: inviolable, the brief must not
contradict it; (b) inferable; (c) not stated in the note: fill by surveying code or turn into `Q-xx`, never invent.

```markdown
## 1. Mục tiêu
## 2. Bối cảnh code hiện tại (đã khảo sát)
## 3. Phạm vi
## 4. Contract / API / giao diện
## 5. Chi tiết từng phần việc
## 6. Guardrail an toàn
## 7. Data model và cách thực thi
## 8. UI
## 9. Acceptance criteria
## 10. Điểm yếu và giải pháp
## 11. Quyết định
## 12. Thứ tự làm
## Lịch sử đổi
```

**1. Mục tiêu**: the problem being solved, who has it (role, permission, how many shops if there is a number), and a
measurable definition of "done".
> Tell one concrete merchant case; linkable evidence (ticket, review, data). No numbers yet → write "chưa có
> số liệu", do not invent. New feature: where the post-launch metric is measured (event, BigQuery table), baseline,
> date to read it. Measurement source unknown → `Q-xx`.

**2. Bối cảnh code hiện tại (đã khảo sát)**: three parts, with the date the code was read.
- Table **Đã có, tái dùng được**: `Thứ | path:line | Ghi chú`.
- List **Chưa có, phải build mới**: each line says what was grepped, where, 0 hit. Not finding it is also a
  fact: it saves dev from searching again and from assuming it exists.
- **Không cần đụng tới**: parts that look like they need changes but do not.

Every path, function, collection in the brief is something just read. A guess is marked `CHƯA VERIFY` in place
with how to check (which file to read, what to call); if a first dev step can check it, put it in section 12.

**3. Phạm vi**: **Trong scope** numbered, each line Must (no launch without it) or Should (cut first when
running late). **Ngoài scope**: each line has a reason; never empty, because if you do not say what will NOT be done,
dev will expand it. Last line: appetite, the max dev+test days worth spending.

**4. Contract / API / giao diện**: request, response, error codes, real JSON examples for new or changed endpoints,
webhooks, payloads. Shapes come from code or Shopify docs already read; not called yet → `CHƯA VERIFY`.

**5. Chi tiết từng phần việc**: what each part does, via which function or endpoint (`path:line` or `MỚI`),
where the scope or credential comes from, known pitfalls with concrete consequences (e.g. missing scope
`read_customers` → GraphQL returns `ACCESS_DENIED`, the whole import fails).

**6. Guardrail an toàn**: what must never be touched and at which layer it is blocked. List separately the risks of
billing, auth, webhook (respond within 5 seconds, duplicates, out of order), schema change, backfill, multi-shop
data: each line `R-xx · rủi ro · cách giảm` (low, medium). High, xhigh: `R-xx` live in PRD §8; this section points there.

**7. Data model và cách thực thi**: new or changed collections, fields, indexes (`MỚI` or `path:line`),
sync or background, timeout. How installed shops receive the change: on by default or not, does old data
need migration or backfill.

**8. UI**: which page, which actions, which states display (empty, loading, error, success). New UI
strings in English, Polaris voice, all 6 locales.

**9. Acceptance criteria**: AC blocks per content rules, in four groups when applicable, then Hướng dẫn test, then
Kiểm sau bàn giao (checks outside the flow, no `AC-` code; drop the heading when there are none).

```markdown
## 9. Acceptance criteria
### Happy path
**AC-01** · <tên>
- **Given** <dữ liệu tester tự dựng được>
- **When** <đúng một hành động>
- **Then** <quan sát được trên UI, file, email>
- **Kiểm ở:** unit
### Biên
### Lỗi
### Phân quyền và nhiều shop
### Hướng dẫn test
### Kiểm sau bàn giao
- <ai kiểm · ở đâu · thấy gì>
```

Size medium: section 9 holds the full AC (no SRS at medium). Size high and up: section 9 is one line pointing to
`SRS.md` section 3.2 (AC defined in SRS, not copied).

**10. Điểm yếu và giải pháp**: every raw idea has holes; the brief exposes them, does not smooth them over. One
table per hole:

```markdown
### Lỗ 1 — <một dòng>

| Phương án | Được | Mất |
|---|---|---|
| A. <mô tả> | <lợi ích cụ thể, kiểm chứng được> | <chi phí cụ thể> |
| B. <mô tả> | … | … |

Khuyến nghị: A, vì <lý do>. Quyết định là của <người chốt>.
```

- Được/Mất concrete ("merchant phải cấp lại scope ở cả 7 shop thử"), not generic ("phức tạp hơn").
- If an option is a trap, say plainly that it is a trap and why.
- A project rule that seems to forbid it but on close reading does not cover this case: present both sides, do not lean.

**11. Quyết định**: three parts. Size high, xhigh: `D-xx`/`Q-xx` are defined in PRD section 12; this section is only one line pointing there (each ID in one place).

```markdown
### Đã tự chốt (nhóm A)
- **D-01** · <quyết định> — <lý do một dòng>

### Cần chốt (nhóm B)
- **Q-01** — <ai chốt>: <câu hỏi>. Đề xuất: <phương án> (bảng ở mục 10, Lỗ n). Chặn: <bước ở mục 12>.

### Input còn thiếu
- <credential, file, số liệu>: chặn <phần nào>; <phần nào> vẫn build được ngay.
```

- **Group A, decide yourself, do not ask**: file, function, route names per repo convention; choosing between existing
  patterns; order of work; default values, log format, how to write tests.
- **Group B, leave to the decider, never choose**: changes to merchant-visible behavior, scope, Shopify scope or
  credential, adding an approval step vs deleting outright, full vs partial scan, anything irreversible (deleting
  data, revoking permissions).
- Once decided: move the `Q-xx` to a `D-xx` under `### Đã chốt ngày <dd/mm/yyyy> (<người>)`, record the answer
  verbatim; edit in place, do not rewrite from scratch.
- Missing input: by default build all code and config, return status `skipped (not configured)` when missing;
  supplying the input makes it run, no code change.

**12. Thứ tự làm**: numbered list; each line has one checkable result, its check (citing AC), dependencies,
and whether it can be done now or waits on a `Q-xx`. `CHƯA VERIFY` check steps come first.
