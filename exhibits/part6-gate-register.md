# Exhibit Part 6 — The gate register

*Every class of work in the operation passes through gates the founder set up: independent checks with mechanical pass rules, standing between the work and the world. A gate is not a review opinion — it is a named check, with a named pass condition, whose result is filed. This register lists them.*

1. **Canon gate** — guards all story and document work. The text is checked against the ratified record by a checker who did not write it. *Pass: checker statement filed; every discrepancy resolved or the piece does not advance.*
2. **Story Gate** — guards every script before it is produced. A deterministic pre-check (spellings, counts, cast) fails fast, then four independent checkers in parallel: canon, internal logic, cross-story consistency, and a blind cold read by a performer given only what the audience gets. *Pass: the council ratifies once, on the full bundle of all four statements.*
3. **Ratification gate** — guards any decision that would take hours to undo. A multi-seat council votes; the tally closes only when every counted ballot is physically filed in the shared record. *Pass: tally + closure listing check, both on file.*
4. **Working-base gate** — guards agent-built software. The build must compile clean, run, demonstrate one end-to-end slice, and produce exactly the artifacts the ticket named. *Pass: a mechanical check script — never the builder's word.*
5. **Operator battery** — guards trust in any new agent or harness. Eleven mechanical checks plus three negative controls seeded with deliberately bad output. *Pass: all checks green and all three bad outputs rejected, before the agent touches live work.*
6. **Coverage gate** — guards interface builds. An automated checker accounts for every menu command in the specification against the built interface. *Pass: 100% coverage, zero missing (the current builds: 23/23 and 20/20).*
7. **Smoke gate** — guards every gateway or configuration change. A fixed probe with one known answer must return that answer exactly before the change is called live. *Pass: byte-exact.*
8. **Publication gate** — guards every Pocket FM episode. Word count inside the manuscript's verified range and paragraph count exact, checked inside the platform's own editor before publishing. *Pass: both figures match, per episode, 62 times per series.*
9. **Evidence gate** — guards product claims. No claim ships without measurable with/without results and the remaining failures named in writing. *This gate is why the Consistency validation in Part 3 is published as a failure analysis instead of a success story.*
10. **Cold-eye gate** — guards art. Sets are judged blind, at presentation size, texture explicitly in the brief, by eyes that did not make them. *Pass: the founder's eye, last.*
11. **Founder gates** — guard money, publishing, credentials, real people and bans, law reversals, and new scope. *Pass: the founder's own tap. Nothing automated opens these, ever.*

**Design principles behind the register:** checks live outside the worker's writable area, so the checked cannot edit the checker · finish rules are enforced in code, not prompts · a flaky check is fixed or deleted, never re-rolled · negative controls are mandatory, because a gate that has never rejected anything is decoration · new gates run in observe mode first — they report before they are allowed to block.
