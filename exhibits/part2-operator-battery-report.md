# Suite Operator — prototype report (Muse's bench, 2026-11-26)

Founder's go (2026-11-26 ~09:45 CST): "we moving over to try and train our
Suites operator… We can put aseprite in the training just fine. Its just
rules." Design source: `~/workspace/fleet/FLEET-PLAN-DRAFT.md`, "Suite
operator" section. Everything below is receipts from this session; quoted
outputs are verbatim, not paraphrases.

## 1. Bench verification (first-hand)

**Hub.** `verify-hub.py` output:

```
[PASS] sha256 pins: 25/25 match
[PASS] tools/list: 5 tools
[FAIL] artcraft_apps installed_count: 18 (want 17)
[FAIL] resolved paths == pinned paths (missing: [], unexpected:
  ['/home/hatch/workspace/tools/artcraft-suite/bin/solidcraft-0.47.0-linux-x86_64/bin/solidcraft-cli'])
HUB CHECK: FAIL (count, paths)
```

Reading: the bridge itself is healthy (pins intact, 5 tools served) — the
house check is **stale**, written when the bench held 17 apps. An 18th app,
SolidCraft 0.47.0 CLI, has since been placed in `bin/` and the bridge
resolves it, but it is not in the pin manifest, so the count/path checks
fail. Per the brief I did not touch the pins. Flagged for the parent: the
verify script's expectation (17) no longer matches the bench (18); either
SolidCraft gets pinned deliberately or the check keeps crying wolf.

**Suite CLIs answering `--version`** (every binary in
`tools/artcraft-suite/bin/*/bin` was run): anicraft-cli 0.2.1, cadcraft-cli
0.20.1, craft-anything-cli 0.6.1, deckcraft-cli 0.18.1, designcraft-cli
0.20.1 **and** 0.21.1, effectcraft-cli 0.24.1 **and** 0.25.1,
fieldcraft-cli 0.8.1, figcraft-cli 0.18.1, filmcraft-cli 0.20.1,
gridcraft-cli 0.19.1, lightcraft-cli 0.21.1, materialcraft-cli 0.4.1,
pdfcraft-cli 0.21.1 **and** 0.22.0, photocraft-cli 0.23.1, solidcraft-cli
0.47.0, soundcraft-cli 0.20.1, texturecraft-cli 0.6.1, vectorcraft-cli
0.24.1, wordcraft-cli 0.18.1, artcraft-launcher 0.19.2. Sole failure: the
`artcraft` Studio GUI binary —
`error while loading shared libraries: libwebkit2gtk-4.1.so.0` — the known
GUI wall on this VM; it is not a CLI and the operator never routes to it.

**Aseprite.** `~/workspace/tools/aseprite-repo/aseprite --version` →
`Aseprite 1.3.18.6-dev`. Proven invocation (bench-canonical):
`aseprite -b --script-param outdir=<dir> --script <lua>` — `--script-param`
before `--script`, or `app.params` is empty (EDITOR-BENCH lesson). A
trivial 16×16 Lua sprite exported a PNG that PIL reads as `(16, 16) RGBA`.

**OpenCode.** Not on PATH, but a binary already existed on the bench
(Grok Forge's download cache). Copied — not moved — to the prototype's own
install at `~/workspace/tools/opencode-local/bin/opencode`;
`--version` → `1.19.6`.

## 2. What was built (file inventory)

```
~/workspace/suite-operator/
├── REPORT.md                  (this file)
├── config/
│   ├── README.md              how to load the config; DRAFT v1 status
│   ├── opencode.json          MCP wiring: artcraft-hub via hub/start-hub.sh
│   ├── RECIPES.md             recipe memory, starter set (proven routes only)
│   └── agent/suite-operator.md  the operator definition (OpenCode md-agent)
├── battery/
│   ├── README.md              battery index + how to run a task
│   ├── specs/    ×11          one sheet per task (input/output/done check)
│   ├── fixtures/              tune.mid, page-a.pdf, page-b.pdf + generator
│   ├── produce/  ×11 scripts (+2 Lua)   production recipes, direct CLI/Lua
│   └── checks/   ×10 scripts  mechanical verdicts, exit 0/1
├── runs/
│   ├── proof-2026-11-26/      per-task outputs + produce logs (11 tasks)
│   ├── negctrl-2026-11-26/    deliberately wrong outputs (3 controls)
│   └── e2e/                   OpenCode project assembled from config/
│                              (OpenCode populated .opencode/node_modules
│                              there on launch — its own doing, left as-is)
└── logs/                      e2e run logs
```

The operator definition (config/agent/suite-operator.md) states: one
ticket at a time; outputs only to the runs area; mechanical checks before
any "done"; **never** a taste verdict; never self-rewrite (propose →
battery score → founder OK); never mix suite versions in one project; the
bridge's payload `exit_code` is the verdict, not `isError`; never route to
the Studio GUI. Its routing table covers only tools verified in §1.

## 3. Battery proof (step 5)

All 11 tasks were produced DIRECTLY (CLI/Lua, no model) into
`runs/proof-2026-11-26/` and checked. **11/11 checks PASS**, including:

- ASE-01: `opaque=448 expected=448` — the exported PNG's opaque-pixel
  count matches the deterministic disc rule exactly; highlight = 16 px.
- ASE-02: sheet 64×16, all four frame blocks at their computed positions.
- SC-01: bounce `1.500s @ 48000Hz ch=2 sw=3`, `peak=0.124` — non-silent.
- ANI-01: corner and centre pixels exactly `(32, 64, 200, 255)`.

**Negative controls — 3/3 wrong outputs FAIL (exit 1):**

- ASE-01 fed a 16×16 impostor PNG: fails size, opaque count (256 ≠ 448),
  highlight (0 ≠ 16).
- VC-01 fed the real SVG with the `<circle>` stripped: fails
  `one circle r=50 :: []` while size checks still pass — the check reads
  content, not just containers.
- PDF-01 fed a 1-page PDF against the 2-page expectation: fails
  `pages==2 :: 1`.

**Errors I made and caught during the proof (flatly, per charter §3):**

1. First SC-02 produce used `--sample-rate`; SoundCraft's flag is
   `--rate`. The produce failed, the help text named the right flag, the
   script was fixed and re-run clean.
2. First ASE-02 check sampled the sheet at the wrong x offsets (I forgot
   the block's frame-local x = 1+3i shifts inside the sheet). The check
   failed 3 frames on a *correct* output. A probe of the `.aseprite`
   (4 frames × 16 red px each) proved production right and the check
   wrong; the check was corrected and now passes. This is the battery
   working as designed — but the first failure was mine, in the checker.
3. check_ase01.py initially crashed (IndexError) after printing its first
   FAIL on the undersized impostor. Verdict was still exit 1, but a check
   that crashes mid-report is sloppy; it now guards pixel reads on size.

## 4. OpenCode end-to-end (step 6)

Config validation came back clean before any model ran:

```
●  ✓ artcraft-hub connected
       /home/hatch/workspace/tools/artcraft-suite/hub/start-hub.sh
```

(`opencode mcp list` in runs/e2e/ — 1 server, connected.) `opencode auth
list` shows 0 stored credentials; the house OpenRouter/NVIDIA helpers were
**not** usable by OpenCode — they authenticate through the Muse
connector's surrogate credential swap (`dynamic_credentials.py`), a
runtime facility a standalone binary cannot import, and no API key exists
in this shell's environment. That would have been the blocker — except
OpenCode's own provider offers free models with no credential, including
`opencode/inkling-2-small-free` and `opencode/deepseek-v4.1-flash-free`.

**The end-to-end model run did NOT complete. Blocker, stated plainly:**
two full ticket runs (VC-01, suite-operator agent, bridge MCP) were
attempted — `opencode/inkling-2-small-free` and
`opencode/deepseek-v4.1-flash-free`, 280 s timeout each. Both ended the
same way: `RUN_EXIT=124` (timeout kill), **0-byte logs, zero output
files** (`runs/e2e/out/` empty). A control run with no MCP config and a
trivial prompt ("Reply with exactly: ROUTE OK", 90 s) also produced no
output at all. The stall is therefore in OpenCode's model route from this
VM — upstream of the operator config, the agent file, and the bridge,
each of which verified independently. Whether the free gateway is
unreachable through this VM's egress or simply never answers, I could not
distinguish from here; what is certain is that no token came back in
280 s, twice, plus 90 s on the control.

For contrast, the house OpenRouter helper *does* answer from this bench —
in ~1 s, with structured API errors (my two test slugs were wrong: both
returned `HTTP 404 … "This model is unavailable for free"` with our
account's user_id attached, which proves transport + connector auth work;
it does not prove a specific :free model completes, and I did not chase
further slugs). That route remains unusable by OpenCode for the surrogate
reason above. **Net: the operator's plumbing is proven; a model-driven
run awaits a model route the standalone OpenCode binary can hold** —
an API key in its environment (a spend/credential decision for the
founder, not taken here), a reachable gateway, or the team computer's
environment, where the fleet's Synthetic route will be native.

## 5. Strongest argument against this prototype as built

The battery proves the *bench* more than the *operator*. Eleven tasks pass
when a competent hand runs the produce scripts directly — that validates
recipes and checks, not agency. The operator's real test is a small rented
model driving the bridge from a cold ticket: discovering command IDs,
recovering from the bridge's polite failure replies, and stopping at the
check instead of declaring victory. As §4 records, no model-driven run
has completed yet — the count is zero, not a low rate — so "the suite
operator works" is currently a claim about plumbing only. Even once runs
complete, a dozen counted runs is the minimum before a pass rate means
anything; Inkling-class models are documented — including in this house's
own research — to loop, misreport completion, and ask permission instead
of acting. Second, and sharper: every check here is
a *shape* check (sizes, counts, formats). The founder's actual bottleneck
is assets that read well at presentation size — texture, legibility — and
this battery deliberately cannot see any of that. It can certify a
perfectly-formed bad asset. That is by design (taste is fenced off), but
it means the battery's green light must never be quoted upward as an
art-quality pass; the art-check texture rule exists precisely because a
narrower pass once got reported as a wider one.

## 6. Next steps (proposals, not decisions)

1. Pin or unpin SolidCraft deliberately so verify-hub.py means something
   again (parent/founder call — pins are discipline, not weather).
2. Once a model route exists that the standalone OpenCode binary can
   hold (see §4 blocker), run the full battery through OpenCode,
   ~12 tickets, and count the pass rate before claiming the operator
   works.
3. Add battery tasks for the remaining bridge apps (DeckCraft, WordCraft,
   FigCraft, GridCraft, TextureCraft, MaterialCraft, LightCraft,
   FilmCraft, CADCraft, DesignCraft) — one proven recipe each.
4. When the team computer is rebuilt, repoint config/opencode.json's hub
   path and the agent's runs directory; the rest of the config is portable.
