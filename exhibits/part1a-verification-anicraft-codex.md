# VERIFICATION — Muse's landing check, 2026-11-27

Builder: Codex (ChatGPT lane), session launched 10:08 CST, finished EXIT:0.
Verified by Muse first-hand on the server after landing:

- `npm run build` re-run by Muse: PASS (911 ms; 899 ms after the fix below).
- Menu coverage, using the house checker (menu-coverage repo; its selftest
  passed first): **COVERAGE 23/23, MISSING: none** — File 5/5, Drawing 6/6,
  Timeline 5/5, Layers 4/4, View 3/3. Re-run after the fix: still 23/23.
- Brief discrepancy (Muse's error, flagged independently by the builder):
  the ticket text said "24 command IDs" in one line; the listed tree is 23.
  23 is correct. All 23 are present in the tree, the Commands panel, and the
  top menu bar.
- GAP FOUND + FIXED FORWARD by Muse: as built, the Dockview layout was not
  persisted — panels move and resize, but a reload reset the arrangement
  (Prime's bar: "layouts that save, not just a build that passes").
  Fix in `src/main.ts`: restore from localStorage via `fromJSON` after the
  default panels are added, and save via `toJSON` on every layout change
  (key `webui-anicraft-codex-layout-v1`). Rebuilt and re-verified after.
- Served (dist rebuilt with `--base=./` for subpath serving):
  served on the studio private network (/anicraft-codex/) — HTTP 200.

Limits: this server has no browser, so there is no visual check. Layout
restore is proven by code + build; the visual proof is opening the page,
rearranging panels, and reloading.

## Founder visual check — 2026-11-27 11:36 CST

Krilantis opened the served page on his phone: it renders correctly (menu
bar, Commands tree, Preview canvas, Layers, Properties, Timeline, Bridge
Log all present). Verdict: the base is accepted. His named gap — windows
need move + resize on touch — is ticketed as
2026-11-27-webui-window-move-resize; its phone test also closes the
layout-persistence visual proof.
