# Frontend audit: custom Angular vs configured Polari pages (2026-12-08)

Dustin 2026-12-08: "I am not sure what all was custom coded angular, I am concerned how much the code may have strayed
from what it should ahve been ... if it was adding on to the capabilities of configuring pages that would ahve been
fine however". Repo ~/mech-app/frontend, branch econ/mech-app-ui-20261126 (origin = isle-core isle-generic-frontend;
NOT pushed to the Angular origin). Read-only audit; nothing changed.

## A. Adds to page-configuration capability (fine, keep)
- generic/class-rows-action(.ts, -run.ts), class-rows-table: row-action download, refresh, engine refusals shown
  (0c2b74c6 part, d649d19d, 52e48a23 part).
- registerDisplayComponent entries (aquaponics-display-components, msim-display-components): makes a component
  pickable on a configured display page. The mechanism is right; what it registers is mostly bespoke (B).
- SimSpace viewer / d3 + three renderer additions (uncommitted, ~134 lines): field layers, tooltips, GLB part loading,
  part selection - shared viewer capability any configured SimSpace display can use. Mostly A.

## B. Bespoke pages with hard-coded routes (strayed)
| page | routes | size | owner (commits) |
|---|---|---|---|
| Assembly Bench | /assembly-bench, /parts/bench, /parts/table | ~1100 lines + 170 service | c919dbe4, 5f168f7d, 52e48a23 |
| Parts library | /parts, /parts/categories/:id, /parts/implementations/:id, /parts/generators/:family | ~250 + services ~240 | 180ee5cd, cea44133, b973e903, 0c2b74c6 |
| Compact part editor | /parts/customize | ~210 + service 94 | b4a5e39e, cea44133, cbecc274, d3285bca |
| Aquaponics pot studies + bottom-feed designer | /aquaponics/pot-flow, /aquaponics/bottom-feed-design | ~630 | 9c76bf39, 83b42b1b, af296f6d, c3710f07 |
| Solenoid study, field review (uncommitted, Codex, 12-05..12-08) | /solenoid-study, /simspace-field-review | ~200 + 5 JSON fixtures + 16 verification scripts | uncommitted |

Total bespoke ~3,000 lines of components/services (+ specs). The mech services do reach the backend only through
Polari doors (5f168f7d, row reads), so the DATA side stayed row-based; the stray is the hand-built page layout +
routes.

## C. Not mech (other sessions' isle / topology / operations work merged into this branch) - out of scope.

## Path back (proposal, not started)
1. For each B page, list what a configured page cannot express today (e.g. mate picker, revision-safe shape preview,
   linked sizing form) -> each becomes a GENERIC display capability (A), registered once, configurable per page.
2. Rebuild each B page as a configured Polari page over its rows using those capabilities; delete the route + bespoke
   component only after the configured page is shown working in live Polari ([[verify-in-live-polari]]) - keep old
   code until the tested replacement passes.
3. Codex's uncommitted solenoid/field pages: same treatment; the viewer/renderer additions are the part to keep.
