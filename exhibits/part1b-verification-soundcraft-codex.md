# VERIFICATION — Muse's landing check, 2026-11-27

Builder: Codex (ChatGPT lane), session launched 10:08 CST, finished EXIT:0.
Verified by Muse first-hand on the server after landing:

- `npm run build` re-run by Muse: PASS (936 ms; 925 ms after the fix below).
- Menu coverage, using the house checker (menu-coverage repo; its selftest
  passed first): **COVERAGE 20/20, MISSING: none** — File 6/6, Edit 2/2,
  Tracks 5/5, Transport 4/4, View 3/3. Re-run after the fix: still 20/20.
  The checker tree for this UI (soundcraft-tree.json, 20 ids) was generated
  by Muse from the command tree of this build and lives in the
  menu-coverage repo.
- GAP FOUND + FIXED FORWARD by Muse: as built, the Dockview layout was not
  persisted — panels move and resize, but a reload reset the arrangement
  (Prime's bar: "layouts that save, not just a build that passes").
  Fix in `src/main.ts`: restore from localStorage via `fromJSON` after the
  default panels are added, and save via `toJSON` on every layout change
  (key `webui-soundcraft-codex-layout-v1`). Rebuilt and re-verified after.
- Served (dist rebuilt with `--base=./` for subpath serving):
  served on the studio private network (/soundcraft-codex/) — HTTP 200.

Limits: this server has no browser, so there is no visual check. Layout
restore is proven by code + build; the visual proof is opening the page,
rearranging panels, and reloading.
