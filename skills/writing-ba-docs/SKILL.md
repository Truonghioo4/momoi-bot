---
name: writing-ba-docs
description: Write, update or review BA docs for product features. Picks size low/medium/high/xhigh, surveys code, writes BRIEF/PRD/SRS/SPEC on the sam-dev template into the ticket folder in the brain, with IDs US/FR/NFR/BR/DR/UC/AC/D/R/Q/A and Given/When/Then AC, then self-checks traceability. Vietnamese triggers - viết spec, viết BRIEF, viết PRD, viết SRS, viết acceptance criteria, viết AC, user story, soát docs BA, cập nhật SRS, docs feature mới. Use when the user asks to write, update or review feature requirements docs, even if they only say "viết AC cho tính năng X" or hand over a ticket to spec. Not for Workspace ticket descriptions (task-description-BA, task-description-dev), dev technical briefs/tasks, or QA TESTCASES/VERIFY.
---

# Writing BA docs

Momoi's skill, first copied from MyOwnBrain (30/11/2026); the brain copy was removed 07/12/2026, so this is the only copy and stays proposal-only (self-improve §Proposals). Doc templates follow sam-dev.
Reference sets: `templates.md` section 8.

These docs are the **oracle** for dev and QA: dev codes to FR, QA writes TC from AC, Momoi accepts using
Midorima's TC table. Any vague, invented or code-divergent sentence spreads to every later step, so the skill
puts correct and checkable ahead of long.

## 1. Choose mode and target

| Mode | When | Write files? |
|---|---|---|
| Create | Feature or ticket has no docs yet | Yes |
| Update | Change existing docs (scope change, new decision, fix to match prototype) | Yes, changed parts only |
| Validate | Review existing docs, including old `Docs BA/`, `baDocs/` | No, report only |

| Target | Used by | Write to |
|---|---|---|
| `bot` (default) | Momoi | `<brain>/tickets/<app>/<slug>/` (`Ticket dir:`); file set by size: `templates.md` section 1 |
| `repo` | Only when the owner asks for it | `<repo>/docs/features/<slug>/`, S/M/L scale and file set of the repo's `docs/DOCS-STANDARD.md` |

Repos: the ones the owner assigns. Use the assigned worktree or look it up by remote with `orca repo list --environment local --json`. Target `bot` is the absolute `Ticket dir:` inside the brain, never inside Momoi's own folder.

## 2. Create

1. **Survey before asking.** Read the ticket (with comments, sub-tasks), notes, attachments. Look for old docs
   on the same topic in `docs/features/`, `docs/Docs BA/`, `docs/baDocs/`, `docs/testCases/`. Read enough code
   to know how the feature works today. Read only: do not run the app, do not query real data. Repo with
   `.codegraph/`: `codegraph_explore` per area first, `codegraph_node` for each `path:line` you cite; grep only to
   confirm a "0 hit" (input for the BRIEF's Chưa có part) or to find a literal string. No `.codegraph/`: grep.
   Read the 2–3 sample files closest to the work to learn naming, error handling, testing.
2. **Split notes into three kinds** (stated explicitly · inferred · not stated). When two sources disagree
   (ticket vs code, old docs vs ticket), state both, do not pick a side: a wrong pick makes every later FR wrong.
3. **Questions.** Only what only the owner knows (business rules, target merchant, priority, metric); look up the rest.
   Coordinator work: no asking round before writing; each question becomes a `Q-xx` with a default proposal, write
   the rest, report once at the gate. Owner-direct work: at most 3 questions first via Needs you, 3–4 real options
   each, recommended first; nothing to ask, do not ask.
4. **Size**: coordinator work takes the `Level:` of the assignment; owner-direct work picks per `templates.md` §1
   with a one-line reason. Criteria disagree with the given Level → SOUL step 2 (`size mismatch`). Signs mid-way
   that the size must change: same message, stop writing until `size confirmed`.
5. **Write** per `references/templates.md` (file set by size in its section 1):

   | Size | Write | Gate |
   |---|---|---|
   | low | Short 5-section `BRIEF.md` (AC in section 4); `INDEX.md` row only when the owner asks directly (the orchestrator created the row when opening the ticket); no README, no VERIFY | Check (section 5), then report |
   | medium | `BRIEF.md` → `SPEC.md` (AC in BRIEF §9, no SRS) | Same as high |
   | high | `BRIEF.md` → `PRD.md` → `SRS.md` → `SPEC.md`, in order | Write the whole set, checking each file before the next; ACs waiting on an open `Q-xx` stay one-line placeholders (content-rules); one gate |
   | xhigh | Same as high, then split into parts (`templates.md` section 7) | Same as high; each part passes the gate before coding |

   Every file has frontmatter `feature, app, issue, size, status: draft, owner, updated`, the file header block and
   a `Lịch sử đổi` section at the end, bot target included.

   Size high, xhigh: I write every file myself, in order (PRD as Product Manager, SRS as Systems Analyst, SPEC as
   Principal Engineer). Size medium: BRIEF, then SPEC as Principal Engineer. BRIEF §2 is the one code survey: PRD/SRS/SPEC point to it, no new survey. Check each file
   against the upper-layer file and its `templates.md` section before writing the next.
6. **Check** (section 5), fix until no errors remain.
7. **Report** (section 6). Stop; set `status: approved` only on `spec approved` (SOUL step 4).

## 3. Content rules

When writing or reviewing FR, AC, decisions and error flows, open [Content rules](references/content-rules.md).

## 4. No fabrication

- No facts: mark in place `[GIẢ ĐỊNH] …`, `CHƯA VERIFY` with how to check, or create a `Q-xx` (question,
  decider, default proposal); never write it as fact. `TBD`, `TODO`, empty to-be-filled sections are banned.
- Group B decisions (templates section 3, BRIEF section 11) are never chosen on the decider's behalf.
- Do not add behavior the ticket does not mention. If it seems needed, make it a `Q-xx` or put it in out of scope.
- Metrics state where they are measured (analytics table, event). Measurement source unknown → `Q-xx`.

## 5. Check before handoff

No check script (owner dropped it 07/12/2026, both brain and Momoi copies): self-review by rereading the docs against the two lists below.

- **Errors** (must fix): duplicate ID, ID cited but not defined, FR without
  AC, AC not pointing to an FR, AC written as a heading, leftover `TBD/TODO`, frontmatter missing or with wrong values,
  BRIEF/PRD/SRS/SPEC missing a required heading (including the SRS's Ngoài phạm vi). Tables in the Traceability
  Matrix section are citations only. **Warnings** (review, fix if valid): FR missing its Nguồn line, US not pointing to an FR, a full AC
  resting on an open `Q-xx` or proposal (should be a placeholder line), NFR missing locales, two rows with the same version in Lịch sử đổi.
- Vague words in `references/banned-words.md` ("nhanh", "thân thiện", "hỗ trợ", "v.v."…) are warnings only. A flag
  is not necessarily an error; for each spot, replace with a number or a closed list, or keep it if context is already clear.
- Bot target: once a case file exists, manually check each AC has at least one TC (codes match character for character): `grep -oE '^\s*[-*|]?\s*\**AC-[0-9]+' <spec> | grep -oE 'AC-[0-9]+' | sort -u` (skip dropped `~~AC-nn~~`) against `grep -E '^\s*[-|]?\s*TC-[0-9]+' <file case> | grep -oE 'AC-[0-9]+' | sort -u` with `comm -23`.
- Builder check is my own reread (a subagent read cost ~8 min per handoff), as dev and QA reading
  for the first time: where would they have to guess? Compare ACs with today's code, error and permission cases
  first. Facts with a source: add the source. Technical details that do not change behavior: list them as Aomine's
  choice. Keep a `Q-xx` only if its answer changes behavior, scope, an AC or an owner decision. Put the result and
  the open codes in the report. Midorima's `review spec` is the second pair of eyes (medium and up).

## 6–8. Report · Update · Validate

Report template (sumup), updating existing docs, read-only review: [references/report-update-validate.md](references/report-update-validate.md).

## Current stack gotchas

- Current stack constraints (Shopify: webhook, GraphQL, scope; mail cap, analytics table, backfill): `references/edge-cases.md`.
- The Ticket dir is the source of truth; repo docs and docs attached to the ticket are read-only sources. Say so when they differ.

## Further reading

| File | Read when |
|---|---|
| `references/templates.md` | Starting any file (Create, or Validate needing a yardstick) |
| `references/template-brief.md` · `template-prd.md` · `template-srs.md` · `template-spec.md` | Writing that exact file (templates 3–6) |
| `references/report-update-validate.md` | Report, Update, Validate |
| `references/requirement-quality.md` | Writing FR/AC, checking whether a requirement passes |
| `references/edge-cases.md` | Writing the Errors & recovery table and edge/error AC |
| `references/banned-words.md` | Reviewing vague words and how to fix them |
