# Vague words in requirements

Group source: the 9 "requirements smell" types of Femmer et al. (2016), drawn from the language criteria of ISO/IEC/IEEE
29148, plus NASA's list of unverifiable words. The Vietnamese entries are equivalents chosen by the team.

A flag does **not** mean an error: Femmer's tool was right about 59% of the times it flagged. For each flagged
spot, replace with a number, a closed list or a concrete condition; keep it if context is already clear.

Review docs against the **table below**. "Flag when" column: `always`, or `no digit` (flag only when the line has no digit at all, since "tối đa
1.000 dòng" is clear while a bare "tối đa" is not).

| Word | Group | Flag when | Fix to |
|---|---|---|---|
| thân thiện, dễ dùng, dễ sử dụng, trực quan, linh hoạt, mượt, mượt mà | Subjective | always | Measurable criteria: number of steps, completion time, specific behavior |
| user-friendly, easy to use, intuitive, flexible, seamless, smooth | Subjective | always | Measurable criteria |
| nhanh, nhanh chóng, chậm, đáng kể, tối thiểu, tối đa, ổn định, hiệu quả | Vague adverb/adjective | no digit | Number with unit: "≤ 2 giây", "tối đa 1.000 dòng" |
| fast, quickly, slow, significant, minimal, robust, efficient | Vague adverb/adjective | no digit | Number with unit |
| nếu có thể, khi cần, khi cần thiết, tuỳ trường hợp, tùy trường hợp, phù hợp, hợp lý, thích hợp | Loophole | always | Concrete condition, or remove |
| if possible, as needed, when required, as appropriate, where applicable | Loophole | always | Concrete condition, or remove |
| v.v., vân vân, bao gồm nhưng không giới hạn, và/hoặc | Open-ended, unverifiable | always | Closed list; "và/hoặc" → state each case |
| etc., and/or, but not limited to | Open-ended, unverifiable | always | Closed list |
| hỗ trợ | Open-ended, unverifiable | always | Name the action: "merchant chọn được…", "hệ thống tạo…" |
| cái này, cái đó, điều này | Vague pronoun | always | Repeat the noun |
| tốt nhất, tối ưu, tốt hơn, nhiều hơn, ít hơn | Comparative, absolute | no digit | Numeric threshold, or compare to a specific measured baseline |
| best, optimal, better, maximize, minimize | Comparative, absolute | no digit | Numeric threshold |
| như design, như cũ, như hiện tại, giống bên kia, xem tài liệu | Unlocatable reference | always | Link with the specific section, or `path:line` |
