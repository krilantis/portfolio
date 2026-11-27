# VERIFICATION — Muse's landing check, 2026-11-27

Builder: OpenCode 2.4.2 on Inkling 2 Mini through the house gateway
(fleet lane, ticket webui-anicraft-1). Run 3 of the ticket: run 1 (GLM) was
stopped by the founder's fleet-model ruling; run 2 wrote partial files then
died on the runner's 300-second fetch timeout (runner patched: dispatcher
timeouts raised to 1800000 ms); run 3 completed — 803 events, 454.6 s,
artifacts including dist/ and RUN-LOG.md.

Verified by Muse first-hand on the server after landing:

- `npm run build` re-run by Muse: PASS (1.60 s; 1.50 s after the fix below).
- Menu coverage, using the house checker (menu-coverage repo; its selftest
  passed first): **COVERAGE 23/23, MISSING: none** — File 5/5, Drawing 6/6,
  Timeline 5/5, Layers 4/4, View 3/3. Re-run after the fix: still 23/23.
- GAP FOUND + FIXED FORWARD by Muse: as built, the Dockview layout was not
  persisted — panels move and resize, but a reload reset the arrangement
  (Prime's bar: "layouts that save, not just a build that passes").
  Fix in `src/main.ts`: restore from localStorage via `fromJSON` after the
  default panels are added, and save via `toJSON` on every layout change
  (key `webui-anicraft-1-layout-v1`). Rebuilt and re-verified after.
- Served (dist rebuilt with `--base=./` for subpath serving):
  served on the studio private network (/anicraft-inkling/) — HTTP 200.

Repo note: this Gitea repo was created at landing. Contents were copied
from the run site, excluding
node_modules and dist; dist is reproducible with `npm install && npm run build`.

Limits: the builder's own RUN-LOG states the panels were verified by build,
a strict typecheck, and an HTTP 200 smoke test — not visual inspection (the
server has no browser). Layout restore is proven by code + build; the visual
proof is opening the page, rearranging panels, and reloading.
