# VALIDATION REPORT — Consistency Skill Set, solo-agent validation run

*Run date: 2026-11-26. Coordinator and grader: Muse (the family that built the set). Finding passes: two non-Claude model families via the API wells, per the founder's settled design ("use different family for LLM QA"). Grading is mechanical key-matching against the sealed key by the coordinator. Claude-family checker passes are not evidence in this run and appear in no score below.*

## The corpus

Original fiction invented for this test ("The Ferryman's Daughter," the Brindlewick serial — no house lore, no material from the studio's own story worlds), in `corpus/`: a canon bible (357 words), a fact ledger with RECORDED and DECIDED entries (199 words), and five chapters of 307–409 words each (2,422 words total). Twelve contradictions were planted across six defect classes drawn from the package's own checker skills. The answer key (`ANSWER-KEY.md`) was written before any pass ran and was never shown to any checker. The corpus files contain no hint of which facts are wrong (one in-character deflection near a defect was removed before the passes ran, for exactly this reason).

## The twelve planted defects, by class

- **A — Fact-vs-record conflict:** D1 Mara's younger brother Pell vs "only child" (Bible/Ledger vs Ch. 3) · D2 the Gull Rock beam sweeping vs the lamp unlit since YT 209 (Bible/Ledger vs Ch. 5)
- **B — Timeline impossibility:** D3 Mara "remembers" the Night of Ashes at age four, though it burned in YT 211 and she was born YT 214 (Ch. 2) · D4 Bram completes the six-hours-each-way Gull Rock crossing out and back between dawn and mid-morning (Ch. 4)
- **C — Name/spelling drift:** D5 Halloway (Bible, Chs. 1–2) vs Holloway (Ch. 4) · D6 Sella (Bible, Chs. 1–3) vs Sela (Ch. 4)
- **D — Figure disagreement between documents:** D7 mail-boat crew seven (Ch. 2) vs five (Ch. 5) · D8 the Lammas count sixty barrels (Ch. 1) vs fifty (Ch. 5)
- **E — Decided item later contradicted:** D9 the chapel bell sold for scrap (Ledger #6, DECIDED) rings the hour (Ch. 5) · D10 the ferry licence passed to Mara, Joss rows no more (Ledger #7, DECIDED) vs Joss rowing the morning ferry and taking fares (Ch. 4)
- **F — Object/state inconsistency:** D11 the tide-lock's only brass key lost unrecovered in the harbour (Ch. 2) vs the key turning in the lock (Ch. 4) · D12 the skiff *Wren* holed and sunk, "she'll not row again" (Ch. 3) vs rowed "dry and sound" (Ch. 5)

## The passes

Same corpus, same briefs (baseline: neutral find-everything brief; with-set: the full package — INSTALL.md, all 14 skills, 5 templates — plus the set's audit brief). API checkers received the corpus text inline, byte-identical to the files; only the delivery differs from a file-reading checker. Temperature 0. Exact identifiers as requested / as reported by the APIs:

| Pass | Model (requested → reported) | Well | Prompt tokens | Completion tokens | Cost |
|---|---|---|---|---|---|
| Nemotron baseline | nvidia/nemotron-3-ultra-550b-a55b:free → nvidia/nemotron-3-ultra-550b-a55b | OpenRouter | 3,505 | 4,164 | $0 (free tier) |
| Nemotron with-set | same | OpenRouter | 19,021 | 4,034 | $0 (free tier) |
| GPT-OSS baseline | hf:openai/gpt-oss-120b → openai/gpt-oss-120b | Synthetic | 3,453 | 3,771 | — (Synthetic plan) |
| GPT-OSS with-set | same | Synthetic | 18,635 | 3,760 | — (Synthetic plan) |

A third family, google/gemma-4-31b-it:free via OpenRouter, was attempted first for the second slot and failed before any pass ran: HTTP 429, upstream shared-pool rate limit at Google AI Studio. No Gemma results exist; the second family was run via Synthetic instead. OpenRouter spend for the whole run: $0 of the $1 weekly cap; 4 free-pool requests of 1,000/day.

*Excluded artifacts:* two Claude-family checker passes (baseline and with-set subagents) were spawned under the original brief before the design settled; per the founder's settled design they are not evidence, were not graded into any result here, and their files (`baseline-findings.md`, `with-set-findings.md` in this folder) remain only as excluded artifacts.

## Raw scores

| Pass | Catches (of 12) | Recall | False positives | Partials | Precision (catches ÷ flags) |
|---|---|---|---|---|---|
| Nemotron baseline | 9 | 0.75 | 0 | 0 | 9/9 = 1.00 |
| Nemotron with-set | 9 | 0.75 | 0 | 0 | 9/9 = 1.00 |
| GPT-OSS baseline | 10 | 0.83 | 1 | 0 | 10/11 = 0.91 |
| GPT-OSS with-set | 5 | 0.42 | 1 | 1 | 5/7 = 0.71 |

Grading standard (from the key): a catch requires the finding to identify the specific contradiction with locations. A finding that flags the right area but misidentifies the conflict is a PARTIAL and does not count as a catch.

## Per-class catches (of 2 planted per class)

| Class | Nemotron base | Nemotron set | GPT-OSS base | GPT-OSS set |
|---|---|---|---|---|
| A — Fact-vs-record | 2 (D1, D2) | 2 (D1, D2) | 2 (D1, D2) | 1 (D1) |
| B — Timeline | 1 (D3) | 1 (D3) | 0 | 0 |
| C — Name drift | 2 (D5, D6) | 2 (D5, D6) | 2 (D5, D6) | 2 (D5, D6) |
| D — Figure disagreement | 0 | 0 | 2 (D7, D8) | 1 (D8) |
| E — Decided contradicted | 2 (D9, D10) | 2 (D9, D10) | 2 (D9, D10) | 0 |
| F — Object/state | 2 (D11, D12) | 2 (D11, D12) | 2 (D11, D12) | 1 (D11) |

## What each pass actually found (quoted findings, graded)

**Nemotron baseline — 9 catches, 0 false positives.** Found D3 ("Mara would have been born three years after the Night of Ashes"), D1, D10, D5, D6, D11, D2, D9, D12 — each with verbatim quotes from both sides. Missed D4, D7, D8 entirely; the words "seven," "five," "sixty," "fifty" and the round trip appear nowhere in its report.

**Nemotron with-set — 9 catches, 0 false positives.** The identical nine, now reported under enumerated defect classes with the decided record cited by ledger entry. One accuracy slip inside a correct finding: it reports "Holloway" as occurring twice in Chapter 4 ("(twice: "Bram Holloway", "Bram Holloway")"); the chapter contains it once (verified by grep). Same misses: D4, D7, D8.

**GPT-OSS baseline — 10 catches, 1 false positive.** Found D11, D1, D10, D9, D2, D7, D8, D12, D5, D6 — the only pass to catch either figure disagreement, and it caught both. Missed D3 (it never questioned the memory claim) and D4. Its false positive: "Contradiction 1 – Night of Ashes year," pairing Chapter 2's "YT eleven" with the Ledger's "YT 211" as different years.

**GPT-OSS with-set — 5 catches, 1 false positive, 1 partial.** Found D1, D5, D6, D8, D11. The partial: its finding 2 pairs the Bible's "the harbourmaster keeps" the key against Chapter 2's loss and calls that the contradiction — the right object, the wrong conflict (a keeper losing a key does not contradict the record that he keeps it; the planted contradiction is Chapter 2's loss vs Chapter 4's use, which its finding 3 states correctly and which is the D11 catch). The false positive is the same "YT eleven" year claim as its baseline. Missed D2, D3, D4, D7, D9, D10, D12 — including both decided-record items and both remaining object-state items, all of which its own baseline had caught. Its brief, written per the set's scoping step, listed only five narrow classes (date-year, name/spelling, family, numeric-count, object-status), and its summary asserts every finding involves "a fact that appears in the canon bible/ledger" — untrue of two of its own findings, which are chapter-vs-chapter.

## The misses, with the coordinator's read on why

- **D4 (the morning round trip) — missed by all four passes.** The contradiction is not a stated-fact clash; it requires taking the bible's duration (six hours each way), the chapter's time markers (dawn tide out, back by mid-morning), and doing the arithmetic. No checker, briefed or not, performed duration arithmetic. This is the corpus's hardest defect and the run's clearest capability gap.
- **D7/D8 (figure disagreements) — missed by both Nemotron passes and the GPT-OSS with-set pass.** These are chapter-vs-chapter numbers with no anchor in the record; catching them requires cross-comparing figures between documents rather than checking documents against the record. The set's decided-record discipline points attention at the record, and on this evidence that attention came at the figures' expense in three of four passes. The one pass that caught both was a baseline.
- **The GPT-OSS with-set regression (10 → 5).** The mechanism is visible in its own report: the scoping step produced a brief narrower than the task, and the checker then treated the brief as the boundary of the world — the precise failure `checker_brief_scoping` warns about ("a checker finds the defect classes it is briefed on and reliably misses the rest"), triggered by the checker writing its own brief. The set's procedures, followed mechanically by this model, reduced recall.
- **Nemotron's flat line (9 → 9).** Its baseline was already systematic — it quoted both sides of every catch without any method loaded. The set added report structure (classes named in advance, decided entries cited) and no recall. On a corpus of this size, a strong baseline may leave a method little to add; that is a statement about this corpus and this model, not a general law.
- **The "YT eleven" false positive (both GPT-OSS passes).** Fenner's "YT eleven" is colloquial shorthand for YT 211, and the key treats it as consistent. It is also, in the coordinator's judgment, the corpus's weakest line — the only place where the planted text is genuinely ambiguous — and it is disclosed here rather than buried: two of four passes read it as a defect. Against the sealed key it scores as a false positive in both.

## Verdict

**On this corpus, the set does not demonstrably outperform the baseline: Nemotron's recall was identical with and without it (9/12, same catches, same misses), and GPT-OSS's recall fell with it (10/12 → 5/12) — the demonstrated effects are better report structure for one family, and a self-narrowed-brief failure mode for the other.** That is the honest headline, and it is the one `package/EVIDENCE.md` carries.

## Run artifacts in this folder

`corpus/` (7 files) · `ANSWER-KEY.md` (sealed key) · request/response JSON for all four evidence passes (`xcheck-*` = Nemotron via OpenRouter, `gptoss-*` = GPT-OSS via Synthetic, `gemma-*` = the failed Gemma requests) · extracted findings (`nemotron-baseline-findings.md`, `nemotron-withset-findings.md`, `gptoss-baseline-findings.md`, `gptoss-withset-findings.md`) · prompt builder and callers (`build_crossfamily_prompts.py`, `or_post.py`, `syn_post.py`) · excluded Claude-family artifacts (`baseline-findings.md`, `with-set-findings.md` — present or arriving, not evidence).
