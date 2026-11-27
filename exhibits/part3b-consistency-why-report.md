# WHY-REPORT — forensic diagnosis of the Consistency set validation run

*Diagnosis only. Nothing in the package or in `package/EVIDENCE.md` was edited. Sources: the sealed `ANSWER-KEY.md`, the four graded findings files, the four request/response JSONs, the prompt builder (`build_crossfamily_prompts.py`), the package texts as delivered, and — labelled DIAGNOSTIC ONLY wherever used — the two excluded Claude-family passes (`baseline-findings.md`, `with-set-findings.md`), which the founder's ruling bars from product evidence. Verdict labels: **PROVEN** = the receipts say it in so many words; **SUPPORTED** = the receipts point one way and no receipt points the other; **SPECULATIVE** = a plausible mechanism the receipts cannot separate from its rivals.*

---

## 1. Per-item matrix — 12 defects × 4 graded passes

C = caught (counts in headline), P = partial (right area, wrong conflict), ✗ = missed. FP = false positive.

| Defect | Class | Nemotron base | Nemotron set | GPT-OSS base | GPT-OSS set |
|---|---|---|---|---|---|
| D1 brother vs only child | A fact-vs-record | C | C | C | C |
| D2 lighthouse lit vs unlit since YT 209 | A fact-vs-record | C | C | C | ✗ |
| D3 remembers fire at 4, born 3 yrs after it | B timeline | C | C | ✗ | ✗ |
| D4 12-hour round trip in one morning | B timeline | ✗ | ✗ | ✗ | ✗ |
| D5 Halloway/Holloway | C spelling | C | C | C | C |
| D6 Sella/Sela | C spelling | C | C | C | C |
| D7 crew seven vs five | D figures | ✗ | ✗ | C | ✗ |
| D8 barrels sixty vs fifty | D figures | ✗ | ✗ | C | C |
| D9 sold bell rings | E decided | C | C | C | ✗ |
| D10 retired ferryman rows | E decided | C | C | C | ✗ |
| D11 lost key turns in lock | F object/state | C | C | C | C (+1 P on a second key finding) |
| D12 sunk skiff rows | F object/state | C | C | C | ✗ |
| **Total** | | **9** | **9** | **10** | **5** |
| False positives | | 0 | 0 | 1 ("YT eleven") | 1 ("YT eleven") |

**The miss-overlap pattern — PROVEN from the findings files:**

- **One universal miss:** D4, missed by all four passes. It is the only defect no graded checker even mentioned.
- **One family-specific miss:** D3, missed by both GPT-OSS passes, caught by both Nemotron passes. GPT-OSS never performed the birth-year subtraction in either condition; its baseline instead flagged the surface year string "YT eleven" (see §5). Nemotron did the subtraction both times ("Mara would have been born three years after the Night of Ashes" — baseline findings).
- **The misses live in two classes.** Of the 15 total misses across the four passes, 6 are Class B (timeline: D4 ×4, D3 ×2) and 5 are Class D (figures: D7 ×3, D8 ×2); Classes A, E, F account for 4 (D2, D9, D10, D12), all of them in the single GPT-OSS with-set pass, and Class C for none.
- **The GPT-OSS with-set miss set is not random:** D2, D9, D10, D12 were all caught by GPT-OSS's *own baseline*. The regression is concentrated exactly in the classes its self-written brief omitted (§2), plus two within-class misses (D7, D12) the brief nominally covered.

---

## 2. GPT-OSS regression forensics (10/12 → 5/12)

### 2.1 What the checker said about its own job — quoted from `gptoss-withset-findings.md`

The narrowing is not inferred; the checker announces it:

> "**Checker brief – defect classes scoped** — The brief asks the checker to look for the following concrete defect classes (**the only ones examined in this audit**)… **All other passages were read, but only the five classes above were flagged for reporting, as required by `checker_brief_scoping`.**"

The five classes it wrote for itself: date‑year, name/spelling, family‑relationship, numeric‑count, object‑status. Absent from the list: decided-item contradiction (Class E — both items missed), timeline/duration impossibility (D3, D4 missed), fact-vs-record as a general class (D2 missed), chapter-to-chapter state continuity (D12 missed).

And the record-anchoring, in its own summary:

> "Seven genuine contradictions were found, **each involving a fact that appears in the canon bible/ledger (the decided record)** and a conflicting statement in one of the chapter drafts."

That sentence is false of its own report — findings 3 and 7 are chapter-vs-chapter pairs with no record side — which makes it diagnostic gold: the checker believed its job was record-vs-chapter even where its own findings weren't. Its closing line confirms the frame: "**No other passages violated the scoped defect classes.**" The brief had become the boundary of the world.

**Verdict: the regression mechanism is brief-narrowing — PROVEN.** The checker scoped itself to five classes, reported (almost) only inside them, and said so. Two secondary effects ride on top:

- **Within-class satisficing — SUPPORTED.** Its seven findings map nearly 1:1 onto its five class slots, and it missed D7 (crew) despite "numeric-count" being in its brief and D12 despite "object-status" being in its brief. The pattern is consistent with finding an exemplar per class and stopping, not with exhausting each class. No receipt separates this from plain attention limits, so it stays SUPPORTED, not PROVEN.
- **Prompt bulk — SPECULATIVE.** The with-set prompt was 85,121 characters (~19,000 tokens; corpus delivered *after* 14 skills and 5 templates) against the baseline's ~3,500 tokens. Completion tokens were nearly identical (3,760 vs 3,771), so the output budget was not the constraint; if bulk hurt, it hurt through attention, which these receipts cannot measure.

### 2.2 The package language that plausibly induced it — candidates, ranked

**Candidate 1 — the run's own with-set brief (harness text, not package text). STRONGEST, with a caveat.**
`build_crossfamily_prompts.py` shows the exact instruction both with-set passes received:

> "before checking, **enumerate the defect classes your brief covers (per checker_brief_scoping), check the chapters against the decided record (per decided_record_check)**, and in your report state which defect classes were checked."

This orders the enumeration step and names the record as the comparison target. GPT-OSS's false summary sentence ("each involving a fact that appears in the canon bible/ledger") is this sentence's fingerprint. **Caveat that cuts the other way:** the package's own buyer protocol prescribes the same shape — `INSTALL.md`, "Prove it yourself," step 4: "have it check the same copy **with the set loaded and a checker brief written per `checker_brief_scoping`**." The harness followed the product's own instructions; the narrowing is therefore fairly charged to the set's procedure, not only to the test rig. But the exclusivity ("the *only* ones examined") appears in neither the brief nor the skill — the model added it.

**Candidate 2 — `checker_brief_scoping`'s framing of the class list as the pass's boundary. STRONG.**
The skill's opening: "**A checker finds the defect classes it is briefed on and reliably misses the rest.** A pass therefore means only that the named classes were looked for…" Its procedure: "**List the defect classes the check must cover before any checker starts**" and "**Name the classes deliberately left unchecked in the brief itself**, so the gap is a recorded choice rather than a silent hole." Nowhere — in this skill or any other — is there a residual instruction: *also report anything else you notice*. The doctrine is honest-width *reporting*; a literal reader converts it into honest-width *looking*. The skill even contains its own antidote as a calibration aside ("Plant a known defect from an unbriefed class in a test batch when calibrating a new checker, and widen the brief when the checker walks past it") — framed as advice to the brief-writer, not as a duty of the checker holding the brief.

**Candidate 3 — the skill's prose example list. SUPPORTED.**
`checker_brief_scoping` translates its visual classes for prose as: "a name spelled two ways, **a date or age that contradicts an earlier chapter, a counted figure (army size, distance, word count) that disagrees with the record, a fact stated as settled that the record only ever proposed**, and a 'variant' chapter or entry that differs from its sibling only by a swapped detail." GPT-OSS's five classes track this list closely (date-year, name/spelling, numeric-count), and the list's own anchors are record-ward ("disagrees with *the record*"). It omits decided-item-contradicted, object-state reversal, and duration — three of the four class-shapes GPT-OSS then omitted.

**Candidate 4 — `decided_record_check` invoked as the audit's comparison procedure. SUPPORTED.**
The skill is, by design, entirely record-anchored ("Read the decided record first… Diff every draft against the record"). The harness brief named it as the checking procedure for a contradiction hunt, a job it was not written for — it governs status reporting and filing, not auditing fiction. Its presence in the brief plausibly reinforced the record-vs-chapter frame at the expense of chapter-vs-chapter pairs (D7, D11, D12 are chapter-anchored; GPT-OSS caught D11 and D8 but framed both in its summary as record findings).

**What the same evidence rules out:** the package was *not* under-delivered (§4), and the narrowing was *not* compelled — see the diagnostic-only contrast in §4.3.

---

## 3. Nemotron no-gain (9/12 → 9/12)

**The misses are identical — PROVEN.** Both passes caught the same nine (D1, D2, D3, D5, D6, D9, D10, D11, D12) and missed the same three (D4, D7, D8). The validation report notes of the baseline: "the words 'seven,' 'five,' 'sixty,' 'fifty' and the round trip appear nowhere in its report" — and the with-set report is the same on those items.

**"The set never engaged" is disproven — PROVEN.** The with-set output is visibly restructured by the set: it opens with a "Defect Classes Checked" enumeration ("Per `checker_brief_scoping`, this audit covers the following defect classes…"), cites the ledger by entry ("LEDGER.md (entries 2, 3)", "entry 7", "entry 6"), and sorts findings under class names. The baseline quotes the same catches without any of that scaffolding. The set was read and followed; it changed the report's shape and none of its catches.

**"Baseline already at this corpus's ceiling" is also disproven — PROVEN.** A ceiling claim predicts nobody catches more on this corpus. GPT-OSS's baseline caught 10, including both figure defects Nemotron missed twice. (DIAGNOSTIC ONLY: the excluded Claude baseline caught 12/12.) Nemotron's 9 is Nemotron's line, not the corpus's.

**What the receipts support instead — SUPPORTED:** the set added no detection procedure for the classes Nemotron was already missing. Its with-set class list defined the figure class as "**Counted figure contradiction — a number that disagrees with the record**" — and D7/D8 have no record side (the key confirms: "Bible and ledger state no crew figure"). Even its own enumeration aimed the figure hunt at the record, where these two defects do not live. Same shape as GPT-OSS, milder dose: identical recall because the baseline was already systematic *and* because the set's added structure pointed at the same targets the baseline already hit.

**One accuracy debit inside the gain column:** the with-set pass reports "Holloway" as occurring "(twice: "Bram Holloway", "Bram Holloway")" in Chapter 4. `grep -c` on `corpus/chapter-04.md` returns exactly **one** occurrence. The finding is real; the count inside it is fabricated — the set's reporting discipline did not prevent an unverified figure inside a receipt, which is the precise failure `counted_figure_reconciliation` exists to catch, in a pass that had that skill loaded.

---

## 4. The D4 universal miss — content gap, trigger gap, or bundle gap?

### 4.1 What the checkers were actually handed — bundle gap RULED OUT (PROVEN)

`build_crossfamily_prompts.py` builds the with-set prompt from `INSTALL.md` + **all 14 SKILL.md files** + all 5 templates, corpus appended, then the with-set brief. Verified against the delivered artifact: `gptoss-withset-request.json` is 85,121 prompt characters and contains `counted_figure_reconciliation` and `checker_brief_scoping` in full; the Nemotron request is the same construction (87,450 bytes). Every graded with-set checker held the entire set. Nothing was left out of the bundle.

### 4.2 Was a recompute instruction in it? — NO (PROVEN, content gap)

Grepped the whole package for the relevant vocabulary. The results:

- "arithmetic" appears only twice in the skills, both times about checking an *answer key's* totals (`evaluation_integrity`, `blind_test_integrity`: "check its own arithmetic first"). Nothing instructs arithmetic on the *work's* stated quantities.
- "duration", "travel", "elapsed", "journey", "recompute": **zero hits** in any skill.
- The one skill a buyer would expect to cover D4, `counted_figure_reconciliation`, is about a different problem: counts *of* documents (word counts) and the method that produced them — "State the counting method beside every counted figure you report, naming the tool or rule that produced it and the files or records it covered." It never asks a checker to pair quantities stated *inside* a narrative, and never mentions times or durations.
- No other skill fills the hole: `canon_record_setup` lists "numbers" as load-bearing record content (a setup duty, not a checking procedure), and `delegated_work_verification` says "check them against the sources yourself" of *reports'* numbers. Neither tells a checker: take the bible's "six hours each way," take the chapter's dawn/mid-morning markers, and do the sum.

The defect itself (from the corpus): BIBLE.md — "The crossing takes a full tide — **six hours each way**"; chapter-04.md — "He went out on the **dawn tide**… and he was **back at the Gull and Glove by mid-morning**, …with the account settled." Catching it requires deriving a quantity (elapsed time) from fuzzy narrative markers and comparing it against a stated duration. The set contains no procedure for derived quantities of any kind — the same hole, incidentally, that leaves chapter-vs-chapter figures (D7/D8) without a pairing procedure; they were caught only by unaided baselines.

### 4.3 Did any pass attempt the recomputation?

- **Graded passes: no.** Neither baseline nor with-set output from either family mentions the round trip at all. There is no failed attempt to inspect; the defect was never approached.
- **DIAGNOSTIC ONLY (excluded Claude passes): yes, both.** The excluded baseline's finding 6 is titled "Bram makes a twelve-hour round crossing in a single morning" and concludes: "A crossing of six hours each way cannot be completed out and back between the dawn tide and mid-morning." The excluded with-set pass caught it under a self-enumerated class its brief *did* contain: "**Travel time and physical possibility under the record's rules** — journeys that cannot fit the recorded crossing times and tide rules," plus classes for "Counted figures" and "Chapter-to-chapter continuity of state." This proves the corpus item is catchable and that the enumeration procedure *can* yield the missing class — in a checker that generates a wide brief. It does not rescue the product claim: the set's text gave GPT-OSS and Nemotron no such class, and neither generated it.

### 4.4 Verdict on D4

**Content gap — PROVEN as the primary cause.** The instruction does not exist in the set. **Trigger gap — SUPPORTED as a contributing cause:** even the classes the with-set checkers did enumerate were framed too narrowly to reach D4 (Nemotron: "Chronology contradiction — a *date or age*"; GPT-OSS: "*date-year* inconsistency"), so a duration item had no slot to land in even if noticed. **Bundle gap — disproven.**

---

## 5. Test-design audit — grading the instrument itself

The run was honestly conducted (key sealed and written first, identical corpus and briefs per condition, temperature 0, per-family reporting). As a *measurement*, it is weak in ways that cut both directions:

- **n = 12, two per class.** One item is 8.3 points of recall; one miss halves a class score. The Nemotron-vs-GPT-OSS baseline gap (9 vs 10) is a single item — indistinguishable from noise. Only the GPT-OSS 10→5 drop (five items) is larger than the instrument's jitter, and even it rests on **one run per cell** — no repeats exist, and API models at temperature 0 are not deterministic.
- **Difficulty is top-heavy with free catches.** D5 is telegraphed by the bible itself ("Spelling: Halloway, with an *a*"); D6 is a one-letter drift in a 2,400-word corpus; the DECIDED ledger entries announce themselves. Four of twelve defects (D5, D6, and the heavily-signposted D9, D11) sit near the floor of difficulty, compressing all four passes into the 9–12 band and leaving almost no headroom in which a method could show a gain. The one genuinely hard item (D4) is also the only derived-quantity item — a class of one, carrying the whole weight of the run's most interesting question.
- **One key entry is genuinely contestable.** Fenner's "YT eleven" is scored as a false positive when flagged; both GPT-OSS passes flagged it. Colloquially it reads as shorthand for YT 211, but a checker that flags it is making a defensible call, and the key penalizes it in both conditions. The run's own report discloses this; it still means GPT-OSS's precision figures (0.91 / 0.71) are understated by one contested item.
- **The corpus is 2,422 words.** A consistency *method* — records, briefs, gates — earns its keep at scales where unaided reading fails: tens of thousands of words, dozens of documents. At 2,400 words a strong baseline holds the whole corpus in view at once, so the test is structurally biased *against* the set on the benefit side… and it still surfaced a real harm on the cost side (brief-narrowing needs no scale to operate). Both halves of that sentence matter.
- **One corpus, one planting, one genre.** Defects were planted by the same hand that wrote the key, in classes drawn from the set's own skills — a home fixture. Nothing here estimates performance on a buyer's real, messy record.

**Plain verdict on the instrument:** it was strong enough to catch a real failure mode and to falsify "the set demonstrably helps on a small clean corpus." It is **too weak to prove anything general in either direction** — it cannot convict the set as useless (no scale, no headroom, n=12, single runs) and it could not have acquitted it either (a 12/12 with-set pass on this corpus would have proved almost nothing). Treat it as a smoke test that found smoke, not a measurement of the fire.

---

## 6. Cause summary

| # | Cause | Verdict |
|---|---|---|
| 1 | GPT-OSS's self-written brief narrowed its search to five classes and it reported only inside them | **PROVEN** (its own words, §2.1) |
| 2 | The set contains no residual "report anything else you notice" instruction; its scoping doctrine frames the class list as the pass's boundary | **PROVEN** as a textual fact (quoted, §2.2); its causal weight vs. the model's own literalism is **SUPPORTED** |
| 3 | The harness brief + `decided_record_check` framing anchored both with-set passes on record-vs-chapter, costing chapter-vs-chapter defects | **SUPPORTED** (GPT-OSS's false summary sentence; Nemotron's "disagrees with the record" class definition) |
| 4 | Nemotron's flat line = set engaged, added structure, added no detection procedure for its existing misses | **SUPPORTED** (engagement itself **PROVEN**; ceiling explanation **disproven**) |
| 5 | D4 missed by all because the set has no derived-quantity procedure (durations, elapsed time, in-world figure pairing) | **PROVEN** (grep receipts + full-text read, §4.2); bundle gap **disproven** |
| 6 | Prompt bulk (≈19K tokens of set before the corpus) degraded with-set attention | **SPECULATIVE** |
| 7 | Single-run variance inflates or deflates every figure in the run | **PROVEN** as a design fact (one run per cell); its size here is unknowable from the receipts |

---

## 7. Fix candidates

### (a) Set-text fixes

**A1. Add a residual class to `checker_brief_scoping`, as a duty of the checker, not a caveat:** the enumerated brief is a floor — "also report any contradiction you notice outside the enumerated classes, flagged as out-of-brief; the list scopes what the report *certifies*, never what the checker may *see*."
*Strongest counter-argument:* the skill's honest-width doctrine exists because inflated passes are the house's historical failure mode; a catch-all invites checkers to pad reports with out-of-scope noise and invites readers to treat the pass as wider than it was. The fix must be worded so the residual findings are labelled, or it trades a recall failure for a precision-and-trust failure.

**A2. Add a derived-quantities procedure** (new skill or a section in an existing one): list every quantity the record states — dates, ages, durations, counts, distances — and every quantity the chapters state or imply; pair them; recompute the implied ones (age from birth year and event year, elapsed time from stated travel times and narrative markers) and report any pair that cannot both be true.
*Strongest counter-argument:* narrative time markers are fuzzy by design ("dawn", "mid-morning", "a while later"); a recompute duty aimed at prose will manufacture false positives out of ordinary storytelling slack, and a checker that cries wolf on times will be ignored on facts. The procedure needs a tolerance rule (flag only impossibilities, not tight fits) that is itself hard to state without examples.

**A3. Fix the figure skill's aim:** either extend `counted_figure_reconciliation` or add a companion making explicit that quantities stated *inside* the work (crew sizes, inventories, prices) must be paired across documents and reconciled — today the skill reconciles counts *of* the work only.
*Strongest counter-argument:* scope creep in the set's most house-specific skill; its current text solves a real, different problem (two counts of the same files mistaken for two drafts), and bloating it risks making the original procedure harder to follow. A companion skill avoids the bloat but adds a fifteenth file to a prompt already suspected of bulk problems (cause 6).

**A4. Rewrite the prose example list in `checker_brief_scoping`** to include the classes this corpus exposed: decided-item contradicted, object-state silently reversed, chapter-vs-chapter figure disagreement, derived-quantity impossibility.
*Strongest counter-argument:* example lists anchor — that is the very mechanism of cause 3. A longer list may simply move the narrowing boundary outward rather than remove it, and the next corpus will plant a class the new list also omits. A4 without A1 is paint over the crack.

### (b) Corpus / protocol fixes

**B1. Scale and stratify:** ≥10,000 words, ≥30 defects, ≥4 per class, explicit difficulty tiers, distractors that are consistent-but-similar (this corpus had some — e.g. Chapter 1's agreeing "six hours on" passage — keep that practice).
*Strongest counter-argument:* cost and rate limits are real — the free-tier pool already killed the first-choice second family (Gemma, HTTP 429) before any pass ran, and a 30-defect corpus at 10K words multiplies grading labour, which is done by hand against the key.

**B2. Repeat every cell ≥3 runs and report the spread,** pre-registering the pass bar before running.
*Strongest counter-argument:* triples API spend and grading time to measure an effect that may still be smaller than cross-corpus variance; repeats on one corpus measure the model, not the set.

**B3. Run the with-set condition two ways:** (i) exactly as a buyer would — set loaded, brief written per the set, no coordinator-authored task text beyond INSTALL's protocol; (ii) the current harness brief. This separates "the set's procedure" from "the harness's wording," which this run confounds (cause 3's caveat).
*Strongest counter-argument:* condition (i) is under-specified by design — INSTALL's protocol is an outline, so every runner improvises the brief differently, and the resulting variance may swamp the comparison it was meant to clean up.

**B4. Repair the contested key item:** rewrite the "YT eleven" line so the corpus contains no genuinely ambiguous dating, or pre-register it as a non-scored distractor.
*Strongest counter-argument:* real records are full of colloquial dating; removing all ambiguity makes the corpus less representative even as it makes the scoring cleaner. Pre-registering it as a distractor keeps the realism and fixes the scoring — but only if done before the passes run.

---

## 8. A re-run design that could actually discriminate

1. **Two corpora:** a development corpus (used while fixing the set) and a **held-out corpus** written after the fixes freeze, by a different planting pass, neither shown to the fix-writers. ≥10,000 words each, ≥30 planted defects, ≥4 per class across at least the six current classes **plus derived-quantity** as a named class (≥4 items: two duration, two age/date), difficulty-tiered and recorded in the key.
2. **Conditions:** baseline vs with-set, per family, **3 runs per cell**, temperature 0, identical corpus text; the with-set condition run in the B3(i) buyer shape. At least three families, none of them the family that built the set.
3. **Pre-registered bar, written before any pass runs:** the set passes only if (a) mean with-set recall ≥ baseline recall in *every* family, (b) no family's with-set recall drops more than one defect below its baseline in any single run, and (c) with-set recall on the derived-quantity class is > 0 in at least two families. Failure on any leg is reported as failure, in the sheet.
4. **Grading:** mechanical key-matching by someone who did not plant the defects, partials and false positives scored as this run scored them, contested items pre-registered as distractors.
5. **Reporting:** per family, per run, per class — no blending; the misses named at the same strength as the catches, per the evidence standard.

This design can return a verdict a buyer could rely on in either direction — which is precisely what the 2026-11-26 run, for all its honesty, could not.

---

## 9. The strongest argument against this diagnosis

The diagnosis charges the set's text with a regression that the same text, in the same run, did not produce in the only other with-set checker whose full output survives in diagnostic form: the excluded Claude with-set pass enumerated *nine* classes — including travel-time and chapter-to-chapter continuity — and caught 12/12. On that evidence, the scoping procedure does not compel narrowing; a checker that generates a competent brief is unharmed, and GPT-OSS's five-class brief may say more about GPT-OSS (a 120B open-weight model following an enumeration instruction with excessive literalism) than about the set. Add cause 7 — one run per cell — and the entire regression could, in the worst case for this report, be one model's bad afternoon, unrepeatable on a second run. The honest reply is narrow: the product's claim is that the set improves *checkers*, full stop, and a procedure whose failure mode activates in exactly the weaker hands that most need a method is a product defect even when it is also a model defect. But anyone citing this report should cite that reply as an argument, not a receipt — the receipts (§2.1) prove what GPT-OSS did; why it did it is, at the level of the set-versus-model split, **SUPPORTED at best**, and this report has labelled it that way throughout.
