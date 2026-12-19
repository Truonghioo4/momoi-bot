# Doc templates

Contents: 1. File set by size · 2. Frontmatter and file header · 3. BRIEF · 4. PRD · 5. SRS · 6. SPEC ·
7. Part files · 8. Real examples.

Doc structure copied from an internal product-docs plugin (skills `product-step0-brief-rewrite` and
`product-step1-brief-to-spec`, version 1.2.1, read 07/12/2026): BRIEF 12 sections, PRD 12 sections, SRS per
IEEE 830, SPEC 15 sections. Owner decision 07/12/2026: copy as-is, patch the original's weak spots (drop the KB threshold,
each ID defined in one place, SPEC labels instead of guessing, no TBD, mandatory final approval gate, PRD reads BRIEF
directly). Rules for writing FR, AC, ID follow `content-rules.md`.

Lead-in lines (`>` lines) are for **asking yourself while writing**, not for copying into docs.

## 1. File set by size

The one size table (SOUL, SKILL and po-flow point here, they do not restate it). Size = `Level` of the dev handoff:

| Size | When | File set | Level |
|---|---|---|---|
| low | Copy, i18n, constants, under ~50 lines. Coordinator work never comes to me as low; owner-direct only | `BRIEF.md` **short version**, 5 sections (section 3) | low |
| medium | One module, one risk area; does not touch schema, permissions, billing, webhook, multi-shop data | `BRIEF.md` + `SPEC.md` (AC in BRIEF §9, no SRS) | medium |
| high | Several modules or roles, or touches schema, permissions, billing, webhook, multi-shop data | `BRIEF.md` → `PRD.md` → `SRS.md` → `SPEC.md` | high |
| xhigh | Over 1 week, over 5 user stories, or several sensitive areas at once | Same as high, must split into parts (section 7) | high, per part |

Files are created only when they have content. Besides the doc set above, the feature folder
also has `README.md` (status) and `VERIFY.md` (acceptance) from size medium; size low has neither, its status
and result with MR link live in the feature's row in `tickets/<app>/INDEX.md`. `DESIGN.md`, `FEEDBACK.md`,
`BRIEF-<chủ-đề>.md` only when needed. Scratch files go in `$TMPDIR` (never `.run/`), deleted after the reply; not part of BA docs.

Torn between two sizes: pick the lower, unless it touches a sensitive area (schema, permissions, billing, webhook,
multi-shop): then at least high. Record the size with a one-line reason.

One folder per feature, named by slug: `<brain>/tickets/<app>/<slug>/` (`Ticket dir:`).

Section not applicable: **keep the heading**, write one line `Không áp dụng: <lý do>`. On review, a missing heading is an
error, to tell a deliberate skip from a forgotten one. Do not pad text to fill sections.

## 2. Frontmatter and file header

Every `BRIEF.md`, `PRD.md`, `SRS.md`, `SPEC.md`, bot target included:

```yaml
---
feature: student-import-export     # slug kebab-case tiếng Anh
app: <app>
issue: <TICKET>                    # mã issue/ticket; nhiều mã thì cách nhau dấu phẩy
size: high                         # low | medium | high | xhigh
status: draft                      # draft | approved | in-dev | shipped
owner: <BA hoặc người viết>
updated: 2026-12-07
---
```

Right below the title, the file header block:

```markdown
# <TICKET> — <Tên feature> — <Brief | PRD | SRS | SPEC>

> Ticket: <ticket-url> · Phiên bản 0.1 · <dd/mm/yyyy>
> Người viết: <người gửi note> (note gốc) + <BA> (khảo sát, viết)
> Đối tượng đọc: <BRIEF: dev, QA, reviewer | PRD → SRS → SPEC>
> Đọc trước: <docs, ticket liên quan; không có thì bỏ dòng>
```

`Lịch sử đổi` (the one rule): a new file has one row `0.1 · tạo mới`; edits before `approved` add no row; each
change after `approved` adds a row (`| dd/mm/yyyy | 0.2 | đổi gì | ID bị ảnh hưởng |`), bumps the version and `updated`.

## 3–6. Per-file templates

| Section | File |
|---|---|
| 3. BRIEF.md (all sizes) | [template-brief.md](template-brief.md) |
| 4. PRD.md (high, xhigh) | [template-prd.md](template-prd.md) |
| 5. SRS.md (high, xhigh) | [template-srs.md](template-srs.md) |
| 6. SPEC.md (medium, high, xhigh) | [template-spec.md](template-spec.md) |

## 7. Part files (xhigh, bot target)

xhigh is not coded in one pass: split it into parts, each part ≤ high. Each part that passes the gate gets a **part file**
`parts/<tên-phần>.md` in the feature folder (< 20KB; the part name is a content slug, not A/B/C): line 1 = paths of SRS, SPEC (the orchestrator hashes the whole part file, so write no SHA here); then the part's FR, AC, `D-xx`,
answered `Q-xx`, copied verbatim with their codes; for wider context point to `SRS.md#<mục>` or
`SPEC.md#<mục>`. Dev, QA, review read only this file. When docs change, update the part file too.

## 8. Real examples for comparison

No doc set has been written on this template yet. 
The first set written on this template, once the owner approves it, replaces this section.
