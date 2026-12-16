# Report, Update, Validate

Split from `SKILL.md` (keeps section numbers 6–8).

## 6. Report

The one report for every spec return (message body file to the coordinator; chat or Needs you on owner-direct
work), Vietnamese, result first:

```
Docs: <absolute path từng file> · cỡ <low/medium/high/xhigh>: <lý do>
AC: AC-01 <tên> · AC-02 <tên> … (chờ Q: AC-07 ← Q-03) · Kiểm sau bàn giao: <số dòng>
Đã tự quyết (nhóm A): D-xx <quyết định> — <lý do>
Cần chốt (nhóm B): Q-xx <câu hỏi> — A) … B) … Khuyến nghị: A vì <lý do>
Thứ tự làm: BRIEF §12 (low: §5) · Rủi ro: R-xx … · Builder check: <một dòng kết quả, mã còn mở>
Ngoài phạm vi có chủ ý: <một dòng> · Artifact phụ thuộc cần sửa: <DESIGN, prototype, mô tả ticket; không có thì bỏ>
```

Point to sections, do not copy them; the report is not a second copy of the docs.

## 7. Update

1. Read frontmatter and `Lịch sử đổi`; `grep -n` the IDs being changed across the set; read only the sections holding them.
2. A new request conflicts with a decided `D-xx` or with recorded out of scope: state the conflict and ask first,
   do not change it silently.
3. Edit only what changed. Old IDs stay; dropped AC/FR are marked "Đã bỏ", never renumbered.
4. `Lịch sử đổi` per `templates.md` §2 (row only after `approved`), update `updated`.
5. List tasks, TCs and other docs pointing at the changed IDs (grep the codes in the repo, the feature folder and `<worktree>/.run/test-cases*.md`).
6. Rerun section 5.

## 8. Validate

Read only. Use the closest template in `references/templates.md` as the yardstick, check per section 5, then report:
errors ordered by severity (wrong/missing traceability → vague → presentation), each with `file:line` and the fix.
Old non-standard docs (`Docs BA/`, `baDocs/`): report what must be added when moving them to
`docs/features/<slug>/`, do not move them yourself.
