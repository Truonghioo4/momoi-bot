# Memory

One line per fact, newest first. Longer notes go in memory/<topic>.md.

- 2026-11-26 An orchestration message can be `reply`-ed only once; to say more, `orchestration send --to term_<id>` a new message. An item accepts at most 5 `--ask` at a time. · from: another agent
- 2026-11-24 The coordinator is a terminal mailbox, not durable: its address changes when the owner switches Claude accounts. When sending to the coordinator, reply to its newest message (`orchestration inbox` filtering messages from `term_`), not an old one. · from: another agent
