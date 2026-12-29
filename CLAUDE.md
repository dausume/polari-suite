# Polari Suite — instance guide

**Read `README.md` first** — it is the authoritative build/run/test guide.
This file is the short version for AI instances.

## How to build / run / test — use the `pol` CLI

Do **not** hand-roll `docker compose` / `mvn` / `ng` invocations on the host.
The suite is orchestrated by one CLI, `pol` (installed via
`polari-cli/shells/install-cli.sh`). `pol help` and `pol <module> help` are
always current. Key paths:

- Credentials/certs: `pol security setup`
- Run combined suite: `pol suite up --env staging` (tiers: dev|staging|prod)
- Run standalone node: `pol node up --env dev|test|staging|prod|stateless`
- Integration tests: `pol node up --env test`
- Module selftests: `pol modules selftest <module>` (runs in-container)
- Build pipeline: `pol build render|parity|promote|clean`
- Run ONE of node/suite at a time (they share container names).

Run test suites through their Docker compose files or `pol` — the containers
carry the right DB/Keycloak/deps. Raw host `run_tests.py` / `mvn` is a fallback
only and boots a full server per test class (slow, noisy).

## Known gotcha — root-owned build artifacts (FIXED, keep it that way)

Compose services that bind-mount the repo used to run builds as root, leaving
root-owned `target/`, `test-results/`, `coverage/`, `.angular/` on the host
that broke native builds with `Permission denied`. All such services now run
as the host UID (`user: "${UID:-1000}:${GID:-1000}"` + in-container `HOME`) or
chown their output back to the host user on exit. Any NEW service with a
writable bind mount must use one of those two patterns. Also: PSC's cache is
**KeyDB** (`eqalpha/keydb`; the bitnami/redis base is dead — never reintroduce
it), and the PSC backend test stack is self-contained (own MariaDB/KeyDB/MinIO,
stubbed Keycloak). See README §7.

## Space on pol-core — you are NOT out of disk; clean up after every build

pol-core has ~2.6 TB: `/` is only the 117 GB system SSD, but Docker's data
lives on `/mnt/pol-archive` (458 GB), Claude's temp dir on `/mnt/pol-dock`
(1.8 TB), and `/mnt/pol-ssd` (229 GB) is free. Run **`pol tidy --space`**
before concluding anything is full. A build that dies is almost always
**memory** (15.5 GB RAM shared with VS Code, Chrome and the dev stack; swap
is small) or a Node `--max-old-space-size` cap you set — not disk. After any
image build, `ng test`/`ng build` in a scratch worktree, or release candidate,
run **`pol tidy`** (`pol build image` runs it itself): it removes dangling
images, release candidates beyond the newest 3, exited swarm tasks, stale
build cache and scratch `.angular/cache` — never volumes, data, or anything a
container uses. Don't let old builds pile up even though there is room.

## Plans & working docs

All AI-arc working documents live in **`AI-Notes/`** (restructured
2026-08-17) with sub-sections: `plans/` (plans+roadmaps), `handoffs/`,
`evaluations/` (incl. licence gates/audits), `designs/`, `ledgers/`
(TESTING_OWED, FRONTEND_WORK_MAP), `guides/`. Deliberately shelved
plans live in **`plans/shelved/`** — its README.md is the shelved-work
accountability ledger (state + revival path per arc); move a plan
back out on revival and update that table. Older references to
"<X>_PLAN.md at suite root" or "AI-Plans/<X>" mean
`AI-Notes/plans/<X>_PLAN.md` now. The suite root keeps only README,
GETTING_STARTED_DEV, and this file.

## Repo shape

Superproject with submodules — EVERYTHING is inside the suite:
`polari-cli`, `polari-rf-node` (`polari-framework` = Python/Falcon backend,
`polari-platform-angular` = Angular), `political-scorecard-node`
(`political-scorecard-frontend` = Angular, `political-scorecard-backend` =
Java/Spring), `polari-app-shell` (native shells — public as of
2026-08-17), and
`Isle-Mesh` (isle networking + isle CLI + store plumbing + the versioned
`polari-isle/` deployment sub-project). Active work is on `dev`. Commit
submodule contents before the superproject pointer (innermost-first);
`polari-cli/shells/push-all-dev.sh --with-isle` sweeps the whole forest.
NOTE: the LIVE Isle-Mesh working copy is `~/Isle-Mesh` on isle-core
(`ssh isle-core`, its own Claude) — when editing isle code there, keep the
suite's submodule pin synced to isle-core's dev tip; a fresh dev checkout
starts with `./bootstrap-dev.sh` (piece-wise pull of all sub-projects).
