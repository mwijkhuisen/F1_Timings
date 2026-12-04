# Phases: F1 Timings

Status: approved by the owner (2026-10-25). It builds on `ARCHITECTURE.md` (cited A§x). Each phase becomes one GitHub issue (template from P0) and one or more PRs.

## 1. Timeline

| Window | Phases | Why then |
|---|---|---|
| Now → mid Nov 2026 | **P0**, **P1a–P1c**, **P2-rec** (owner, alongside) | Foundation and data first. Record live feeds while the 2026 season still runs |
| Nov 2026 | **P1d–P1f**, **P2a** spike (Las Vegas 20–22 Nov or Lusail 27–29 Nov; Yas Marina 4–6 Dec is the last chance) | v1 live on the VM. The live connection has to be proven while sessions still happen |
| Dec 2026 → Feb 2027 | **P2b–P2e** | No sessions; build on the recordings and archive files |
| Las Vegas 20–22 Nov 2026 (fallbacks: Lusail 27–29 Nov, Yas Marina 4–6 Dec) | **P2f** | Live verified on a real session |
| Nov 2026 → Jan 2027 | **P4a–P4f** | The redesign (owner, 2026-11-07): web only, on the API as it is, so it can run next to P2f and the last 2026 weekends |
| Nov 2026 → Jan 2027 | **P5a–P5c** | Weather (owner, 2026-11-07), next to P4. P5c's live check needs a session (Lusail 27–29 Nov or Yas Marina 4–6 Dec 2026, else 2027 testing) |
| Nov 2026 → Jan 2027 | **P6a**, **P6b** | Team radio (owner, 2026-11-09), next to P4 and P5. P6a is built now, in two PRs, the clip download first; its live check is Yas Marina 4–6 Dec, else 2027 pre-season testing (owner, 2026-11-22, plan review). P6b follows P6a, and its live check is 2027 pre-season testing unless it is deployed before Yas Marina. P6c is closed (owner, 2026-11-22, plan review) |
| After P2 | **P3a–P3h** | History (owner, 2026-11-10): the F1 archive from 2018 (every topic, 2023 on as files only), Jolpica 1950–2017, the FIA PDFs from 2012, the sources combined, old-season views. P3d's probes come first. Since 2026-11-22 (H17–H21): P3e's VM download runs before Lusail FP1 (27 Nov), P3h gives 2022 and the other holes their sessions, and the `fia.com` probe comes before P3f |
| Nov → Dec 2026 | **P7a** | Telemetry, map first (owner, 2026-11-15, #122): the player's car map from the recordings alone, so it needs nothing from P3e. Its [weekend] check needs a session: Yas Marina 4–6 Dec (else Lusail 27–29 Nov if P7a is ready, else 2027 pre-season testing, stated in the PR) |
| After P7a | **P7b**, **P7c** | Telemetry (owner, 2026-11-15): the stored laps, the route and the per-lap figures (P7b: the VM backfill of recordings first; only its 2018-on backfill waits for P3e), then the traces on Compare (P7c) |
| After the #123 plan PR | **P8** | Championship standings (owner, 2026-11-15), 2023 on; next to P4–P6 |
| After the #201 plan PR | **P8b** | The season standings page and final caching (#201, #214) |
| After the #118 plan PR | **P9a–P9c** | Pages across sessions (owner, 2026-12-04, #118): search, circuit history, a driver's season |

Remaining 2026 weekends (OpenF1 schedule): Austin (race 25 Oct) · Mexico City 30 Oct–1 Nov · São Paulo 6–8 Nov · Las Vegas 20–22 Nov · Lusail 27–29 Nov · Yas Marina 4–6 Dec.

## 2. Criterion tags and workflow

- **Tags:**
  - **[CI]** is proven by a test or check in CI.
  - **[box]** is checked on the VM with a command the PR supplies.
  - **[weekend]** needs a real F1 session.
  - **[owner]** is a manual owner action or judgement.
- **Per phase:** one issue with the goal, scope, deliverables and acceptance criteria copied from this file. Branch `claude/p<N><x>-<slug>`, conventional commits, and a PR with an evidence checklist (each criterion → test or command output). Agents never merge. The owner merges with a merge commit once `ci` and `security` are green (branch protection on `main` requires both; owner, 2026-10-25).
- **Reviews:** a fresh-session `/code-review` before merging P1b, P1c, P2b, P2c, P2d, P4e, P5a, P5b, P5c, P6a, P6b, P7a, P7b, P7c, P8, P9a, P9b and P9c (P8: a migration, two endpoints, a route and a spoiler rule; owner, 2026-11-15, #123; P9a, P9b, P9c: new routes and a spoiler rule; owner, 2026-12-04, #118). A security review for anything touching secrets, the firewall, Access, the token or the compose hardening (P0 CI, P1f, P2c), for P5c (a new outbound host in the `ingest` daemon and third-party map data in the page), for P6a (a new outbound path in the recorder, a file-serving route and a CSP change), and for P6b (a new container, C++ parsing third-party MP3 files, a host download script and a new route), for P3f (a new outbound host, `fia.com`, and a parser for third-party PDF files), for P7a (a decoder for untrusted compressed input in the `api` and a change to the playback stream) and for P7b (a route over a large table, and untrusted inflate in a job) (owner, 2026-11-15, #122; the P7 sentence of 2026-11-10 is replaced). A fresh-session `/code-review` also before merging P3b, P3c, P3e and P3f. For the web-only P4 phases a Sonnet security review is recommended where more feed or URL text is parsed or rendered (P4d, P4e, P4f), and optional elsewhere unless the CSP or the build config changes. For P7c a Sonnet security review is recommended (owner, 2026-11-15, #122): it renders numbers from the API only. For P8 a Sonnet security review is recommended (owner, 2026-11-15, #123): a new route under the same Access and fixed errors, and two new paths on an existing host.
- **Models and effort** (owner, 2026-10-25; each phase issue has its own table):
  - Build: Opus 5.5 at `xhigh` (`high` for UI and well-specified phases, `max` for P2b's lap reconstruction). Sonnet 5.5 at `high` for small phases (P2f, P3d).
  - Code review: a fresh session with a different model from the build. Sonnet 5.5 at `xhigh` for required reviews and `high`/`medium` otherwise; Opus 5.5 when Sonnet built.
  - Security review: a fresh Opus 5.5 session at `xhigh` when required; Sonnet 5.5 otherwise.
  - Fable 5.1 is never the default (cost and usage limits). It is only an escalation: one more review when a fix round still leaves a High or Critical finding, or a [CI]/[box] bar is still missed after one fix round.
  - GitHub chores (issues, labels, PR text): Haiku 5.5 at `low`.
- **Done:** CI green, criteria evidenced, docs and ADRs updated, any new dependency has an ADR-lite line in the PR ("why · licence · maintainer health · transitive count").
- **New facts:** an **[U]** fact proven or disproven in a phase is written back into ARCHITECTURE.md in the same PR.

## 3. Phases

### P0: Foundation

- **Goal:** an empty but complete workspace, so every later PR only adds features.
- **Scope in:**
  - pnpm workspace (`apps/server`, `apps/web`, `packages/contracts`), tsconfig base/tooling/project references, Biome, Vitest `unit` + `integration`, msw setup (`onUnhandledFrame: 'error'`), `.node-version`, the pnpm policy in `pnpm-workspace.yaml`
  - `main.ts` role dispatcher with `healthcheck` and the heartbeat
  - dbmate + `migrate` role + a first empty migration
  - `.gitignore` (`.env*`, `fixtures-private/`, secrets), PolyForm Strict 1.0.0 `LICENSE`
  - `.claude/settings.json` denying reads of `.env*`/secrets, force-push and `npx`/`pnpm dlx`
  - CI `ci.yml`: check, integration on a PG 18 service, dbmate round trip, shellcheck, aggregate `ci`. `security.yml`: gitleaks, zizmor, workflow-lint
  - Dependabot (7-day cooldown), PR template, phase issue template
- **Scope out:** any feature (P1+), images and deploy (P1f).
- **Acceptance:**
  - [CI] `pnpm check` passes.
  - [CI] the integration job creates a DB and runs dbmate up → down → up.
  - [CI] CI asserts each pnpm policy key with `pnpm config get`.
  - [CI] gitleaks passes on the full history.
  - [CI] actions are pinned to SHAs and `permissions: {}` is set at the top level.
  - [owner] branch protection on `main` requires `ci`.

### P1a: OpenF1 client and fixtures

- **Goal:** typed, polite access to OpenF1 with recorded fixtures.
- **Scope in:**
  - undici client: timeouts, a token bucket at 25/min and 2/s, `Retry-After` handling, exponential backoff
  - zod schemas for `meetings`, `sessions`, `drivers`, `laps`, `stints`, `pit`, `race_control`, `session_result`, with every field nullable where real data shows nulls (A§6.1)
  - `scripts/record-fixture.ts` (refuses under `CI`)
  - fixtures per endpoint: normal (race 11388), edge (quali 11392 with nulls, sprint 11383), empty
- **Acceptance:**
  - [CI] each schema parses its fixtures. Golden outputs match.
  - [CI] fast-check: arbitrary JSON never throws, it gives a typed error.
  - [CI] fake-timer test: never more than 25 requests in any 60 s window or 2 in any 1 s window.
  - [CI] msw test: a 429 with `Retry-After: 5` waits 5 s.
  - [CI] verify **[U]** `pit.lap_number` = in-lap against fixture data and record the result.

### P1b: Schema, ingest and backfill

- **Goal:** every 2023+ session lands in Postgres automatically.
- **Scope in:**
  - migrations for the A§7 tables (minus `recording`)
  - Kysely + kysely-codegen
  - `ingest` role: schedule sync, session state machine (A§8), normaliser in one transaction, raw responses stored
  - `backfill` and `refetch <key>` commands
  - croner with its own busy guard
- **Acceptance:**
  - [CI] integration: ingesting the fixtures yields the expected row counts and nulls stay null.
  - [CI] state machine: `due` at end+35 min, refetch at +3 h/+24 h, then `final`; failures back off and land in `failed` with `last_error`.
  - [CI] re-running ingest is idempotent (row counts unchanged).
  - [CI] a migration file sha256 pin test covers applied files.
  - [box] the backfill completes. Measure its duration and DB size, and write both into A§7/A§8.

### P1c: Timing rules and API

- **Goal:** the server answers everything the v1 views need, with colours already computed.
- **Scope in:**
  - `timing/`: deleted/reinstated parsing (A§9), final-semantics colours, in/out laps, sector deltas, Q-phase derivation
  - the A§10 REST routes (without live/playback) with zod contracts
  - Access JWT middleware
  - `Cache-Control` rules
- **Acceptance:**
  - [CI] both known deleted-lap message forms parse, and a REINSTATED message restores the lap.
  - [CI] a deleted lap is never purple/green and doesn't change anyone's best.
  - [CI] out-laps and in-laps are never purple/green.
  - [CI] a fast-check property: exactly one purple per sector per session (or none if all null).
  - [CI] `/api` without a valid JWT → 401, wrong `aud` → 401, valid → 200 (test keys).
  - [CI] every route's answer parses against its contract.

### P1d: Web shell, lap table and stints

- **Goal:** usable on the phone: pick a session, read laps and stints.
- **Scope in:**
  - Vite + React app, `routeOf` routing, TanStack Query with contract parsing, jitless zod
  - dark and light themes (A§13), the strict-CSP-compatible build (`assetsInlineLimit: 0`)
  - season/meeting/session picker
  - lap table: colours, deleted strikethrough with a tooltip, PIT IN/OUT, compound dots
  - stints view, status panel (`/status`)
- **Acceptance:**
  - [CI] component tests: colour classes, deleted rendering, `—` for nulls with a reason.
  - [CI] the build has no inline scripts/styles and no `data:`/`blob:` URLs.
  - [owner] on a phone: the Singapore 2026 race lap table is readable and the page doesn't scroll sideways.

### P1e: Comparison, mini-sectors and speed traps

- **Goal:** the analysis views.
- **Scope in:**
  - driver multi-select
  - lazy ECharts lap-time chart (canvas, rich-text tooltips, gaps not interpolated)
  - sector-delta table
  - mini-sector grid with the code map (A§6.1) and the race banner
  - speed-trap columns
- **Acceptance:**
  - [CI] sector deltas are skipped when either value is null or the lap is deleted.
  - [CI] unknown segment codes render grey.
  - [CI] ECharts loads only on the compare route (chunk check).
  - [owner] comparing 2 drivers in Austin 2026 qualifying matches the F1 TV timing.

### P1f: Deploy on the VM

- **Goal:** v1 running at the owner's hostname behind Access.
- **Depends on:** P1c (P1d/P1e can ship on top), owner actions A1–A3, A5–A6, A8.
- **Scope in:**
  - Dockerfiles (distroless server, Caddy web, sha256-pinned dbmate)
  - `deploy/compose.yaml` (project `f1`, A§14.2, hardening anchor repeated literally per file)
  - `deploy/host/` with `f1-firewall.service` + `nftables-f1.conf`, `install` script, systemd units (`f1-update`, `f1-tick`)
  - CI `release` job (GHCR `:main` + `:sha-*`)
  - `docs/runbooks/{install,update,cloudflare}.md`
  - healthchecks ping for ingest
  - the `api`'s own egress-only network, shared with no other service, so it can reach tcp/443 on Cloudflare's published ranges (the Access certs), plus that nftables set (A§14.3, owner 2026-10-26; a P1c follow-up). Port 8080 is never published, and Caddy↔api stays on the internal `f1-edge`
- **Acceptance:**
  - [CI] `hardening` test: every service is read_only, `cap_drop: ALL`, no-new-privileges, non-root and has limits; only `127.0.0.1:8180` is published; no `rws` names, subnets or GIDs.
  - [CI] the nftables file passes `nft -c` in a container.
  - [box] `f1-install` is idempotent (a second run changes nothing) and leaves `docker compose -p rws ps` unchanged.
  - [box] from inside `ingest`, port 80 to the internet is dropped and 443 works. From `api`, only tcp/443 to Cloudflare's published ranges works (the Access certs, A§14.3, owner 2026-10-26); any other egress is dropped.
  - [box] `f1-update` with a broken image rolls back automatically.
  - [owner] the hostname without login → Cloudflare Access page; with the owner's email OTP → the site; another email → denied.
  - [owner] the Waterheight site still works.

### P2-rec: Record the rest of the 2026 season (owner, alongside P0–P1)

- **Goal:** real live-feed data for building P2 over the winter.
- **How:** on the WSL machine or the VM, `python3 -m venv ~/f1rec && ~/f1rec/bin/pip install fastf1==3.9.0`, then `~/f1rec/bin/python -m fastf1 auth f1tv --authenticate`, then `~/f1rec/bin/python -m fastf1.livetiming save <session>.txt` starting 60 min before each session. Start a second file before the first has run 2 h. This is a throwaway tool, outside the repo, so it doesn't conflict with ADR-0006.
- **Minimum:** one practice, one qualifying, one race, and one red-flag or SC session if one happens. All 2026 sprints are already done, so sprint data comes from the archive.
- **Store** in `fixtures-private/live/` (gitignored) and on the VM. Never commit.

### P2a: Live spike (on a 2026 race weekend)

- **Goal:** prove or disprove the live path in TS before building it.
- **Scope in (throwaway code under `spikes/`, deleted afterwards):**
  - TS port of the FastF1 PKCE login (A§12.3)
  - connect to SignalR Core with `@microsoft/signalr` *and* a minimal undici-WebSocket client; pick one
  - subscribe to all topics with and without a token, and list what arrives
  - measure message rate, bytes per hour, reconnect behaviour, and whether the token works for the archive too
- **Deliverables:** an amended A§11 and an ADR-lite for the client choice. A go/no-go. On no-go, ADR-0005/0006 are revisited, with OpenF1 Sponsor (€9.90/month) as the fallback.
- **Acceptance:**
  - [weekend] a full session is recorded with the TS client.
  - [owner] the login succeeds without manual steps, or the fallback is documented.

### P2b: Feed parser, state model and lap reconstruction

- **Goal:** deltas → typed state → `lap`/`stint` rows, from recordings or archive files.
- **Scope in:**
  - topic merge (index-keyed arrays, partial objects)
  - typed state for DriverList, TimingData, TimingAppData, TimingStats, SessionInfo, SessionStatus, TrackStatus, LapCount, RaceControlMessages, ExtrapolatedClock, WeatherData
  - lap reconstruction (port of FastF1 logic, with its MIT notice kept)
  - progressive colours
  - a reader for archive `.jsonStream` (token from P2a) to get winter test data
- **Acceptance:**
  - [CI] merge property (A§15).
  - [CI] synthetic fixtures cover reconnect duplicates and the `Subscribe` completion's full state.
  - [box] for 3 recorded or archived 2026 sessions, the reconstructed laps match OpenF1 laps: lap and sector times within 1 ms on ≥ 99% of laps, with differences listed.

### P2c: Recorder role and token management

- **Goal:** unattended recording of every session.
- **Scope in:**
  - `live` role: schedule from `session`, connect −60 min / disconnect +30 min, reconnect with backoff, raw `feed.jsonl.gz` + 30 s snapshots, `recording` table
  - login + token cache + expiry checks
  - status panel fields, healthchecks `f1-live`
  - compose service + secrets (A4)
- **Acceptance:**
  - [CI] a fake SignalR server test covers connect, subscribe, a drop after N minutes, reconnect, no lost lines and duplicates tolerated.
  - [CI] token expiring within the session window → login first. Login failure → status error, no crash loop.
  - [CI] no log line contains the token or password (log-capture test).
  - [box] a scheduled test session (the next practice) is recorded completely.

### P2d: Playback API

- **Goal:** "state at T" over SSE for live and replay.
- **Scope in:**
  - `/live`, `/playback/:id/stream?at|live&delay&speed`
  - snapshot seek, delta streaming, heartbeat comments, back-pressure (drop to snapshot if the client lags)
- **Acceptance:**
  - [CI] the state at T from snapshot + deltas equals a full replay from 0 (property over a fixture).
  - [CI] `live&delay=45` never emits an event newer than now − 45 s.
  - [CI] SSE is closed after a client disconnect (no leak).

### P2e: Live and replay UI

- **Goal:** follow a session next to the F1 TV app.
- **Scope in:**
  - live timing tower
  - the lap table reused on the stream
  - delay slider 0–120 s (±1/±5/±30 s), play/pause/seek, session markers
  - token/recorder warnings
  - recordings list → replay
- **Acceptance:**
  - [CI] component tests for the slider and the reconnect on change.
  - [owner] replaying a recorded 2026 race in sync with the F1 TV replay: after one slider adjustment, timing and video stay within ±2 s for 10 min.

### P2f: Live on the VM

- **Goal:** live in production.
- **Acceptance:**
  - [weekend] Las Vegas 20–22 Nov 2026 (owner, 2026-11-06; fallbacks Lusail 27–29 Nov and Yas Marina 4–6 Dec 2026): every session is recorded automatically, the live view runs with a delay on the phone for a full session, and the replay works afterwards.
  - [box] measure resources and update A§14.2.

### P3: History (owner, 2026-11-10)

- **Research** (2026-11-10, A§6.2 and A§6.3; sources and licences in ADR-0009): the F1 archive starts in 2018 as far as anyone has shown. FastF1's maintainer says lap timing is not on the F1 API before 2018. Without a token every year answers 401, even 2099, so only a probe with the token can show whether 2017 or earlier exists. Before 2018 no public source we found has per-lap sectors, mini-sectors or per-lap speed traps:
  - Jolpica has race lap times from 1996, pit stops from 2011, results from 1950 and qualifying from 1994.
  - The FIA timing PDFs (2012 on) have every lap of every session, each driver's best sectors, the speed-trap top 10, maximum speeds, the pit stop summary, the classification and the lap chart.
  - formula1.com's results pages are out: its guidelines bar text and data mining.
- **Decisions** (owner, 2026-11-10):
  - **H1, how far back:** the archive from 2018. Before that, Jolpica race laps 1996–2017 and pit stops 2011–2017, and the FIA PDFs 2012–2017. P3d checks by hand whether F1 TV serves anything older.
  - **H2, 1950–1995:** results only (classification, grid, and qualifying times from 1994), from Jolpica, in a results view.
  - **H3, 2023 on:** the archive job downloads the files only. The rows stay OpenF1's (ADR-0001).
  - **H4, topics:** every topic the archive has, telemetry included (`CarData.z`, `Position.z`).
  - **H5, testing:** pre-season testing sessions are imported like the other sessions.
  - **H6, precedence:** when several sources have the same value, it comes from the first in this order. Every difference is logged.
    - 2018–2022: archive > FIA > Jolpica.
    - 2023 on: OpenF1 > archive > FIA > Jolpica (the archive only fills OpenF1's nulls, as P3b first planned).
    - 2012–2017: FIA > Jolpica (Jolpica is the cross-check).
  - **H7, source marking:** per value, so a filled cell can be marked in the view.
  - **H8, broken 2018 sessions:** import what parses and show `—` for the rest. P3d first looks for a better source for the gaps: the archive's other files, and the F1 TV app's data screens. Then the sources are combined (H6).
  - **H9, F1 TV data screens:** only JSON that the F1 TV app itself fetches counts, found by the owner in the browser. Never video, OCR or anything that gets around DRM (the P6 rule).
  - **H10, FIA PDFs are treated like F1 TV data** (A§12.1 invariants 3 and 4):
    - never committed, and the parser fixtures are synthetic;
    - the raw PDFs are kept under `/srv/f1/fia`, or in `fixtures-private/fia/` on the owner's machine;
    - CI never calls `fia.com`.
  - **H11, FIA documents:** lap times and the history chart, best sectors and speed traps, the pit stop summary, the classification and the lap chart.
  - **H12, Jolpica:** imported from its CSV dump, not the API. The free dump is about 14 days behind, which does not matter for finished seasons.
  - **H13, old-season views:** the views hide per-lap columns a session has no data for, and add a panel with the session's bests (best sectors and top speeds).
  - **H14, measure first:** the first full archive download (all topics, telemetry included) runs on the owner's machine for one season and measures size, time and RSS. The caps and the VM run come after.
  - **H15, telemetry:** it gets its own phase (P7). Since 2026-11-15 (T7) P7a, the player's map from the recordings, needs nothing from P3e; P7b and P7c come after P7a, and only P7b's 2018-on backfill waits for P3e.
  - **H16, order:** the probes first (P3d), then P3e, P3c, P3f, P3b and P3g. Since 2026-11-22 (H17–H21): P3h comes before P3f, P3b PR 2 and #189, and the `fia.com` probe before P3f. P7a needs nothing from P3e; P7b and P7c come after P7a, and only P7b's 2018-on backfill waits for P3e (T7, owner, 2026-11-15). Owner decision D1, 2026-11-12: the P3b merge core comes before P3c; P3b is two PRs.
- **Decisions** (owner, 2026-11-22, plan review):
  - **H17, a season or weekend no better source has** (owner, 2026-11-16, #220; written here on 2026-11-22):
    - Jolpica creates its meetings and sessions with the derived keys, as for 1950–2017: results, race laps and pit stops only. Today that is the 2022 season, which the F1 archive answers 403 for (A§6.2), and any meeting of 2018 on that neither the archive (its Index and the `OFF_INDEX` table) nor OpenF1 has.
    - If the archive serves such a session later, its data is merged into the derived session. The derived keys stay, so links, cached pages and saved sessions keep working. The archive session is matched to the derived one by year, round and session type, and its values come in as the better source through the merges (H6).
    - The season page says in one short line why such a season or weekend is thinner ("results and race laps only").
    - H6 for 2022 reads: archive (once served) > FIA > Jolpica, under the derived keys.
    - The build is P3h.
  - **H18, who owns a row where FIA and Jolpica both have the session** (2012–2017, and the H17 sessions):
    - Jolpica owns the `meeting` row, the `session` rows it writes (qualifying, race and sprint), and their `driver` and `result` rows.
    - The `fia` job never writes a row of another source. It adds lap candidates (`writeLaps`), pit candidates (`writePits`) and the per-session bests table to an existing session, and it creates only the session rows nobody has (practice, `TT` 01–03) under the existing meeting, with `source = 'fia'`.
    - H6 still decides each lap value: FIA > Jolpica. The FIA classification (H11) is a cross-check of Jolpica's `result` rows, with its differences counted, not a second writer.
    - So the `jolpica` job runs before the `fia` job for a season, and a `fia` run without the Jolpica rows skips the meeting with a fixed code.
  - **H19, results for 2018 on from Jolpica:** where an archive session's `result` row has an empty field that Jolpica has (grid, status, time or gap, points), Jolpica fills it. The archive's own values stay, and a filled field is marked with its source, as H7 does for laps. This is the first merge of `result`; it is in P3b PR 2.
  - **H20, the `fia.com` probe comes first:** no P3f parser work before the probe (P3f, "Gate") has shown that the site's terms allow the download and which seasons and documents exist. If it fails, the owner decides whether P3f is dropped.
  - **H21, the first half of 2024:** the 2024 Index lists sessions only from the Spanish GP on (A§6.2). The missing meetings (Bahrain to Canada, and the test) are probed by path, as the 2018 gaps were (P3e, D1), and the sessions found join `OFF_INDEX`.
- **Related issues:**
  - #96 (pit-lane topics, its topic check) and #126 (2018 compound names) take facts from P3d;
  - #122 is P7;
  - #123 (standings) is P8, from 2023 on; #189 plans 1950–2022 from Jolpica's standings tables (owner, 2026-11-15, #123, D3).
- **Keys for sessions without one** (Jolpica and FIA before 2018, and since H17 the 2022 season and any other hole; confirmed by P3c, 2026-11-12, with the `TT` table 01 FP1, 02 FP2, 03 FP3, 04 Qualifying, 05 Race, recorded in A§7; P3h adds 06 Sprint and 07 Sprint Qualifying, the sprint's own qualifying session):
  - The keys are derived in a reserved range that collides with neither the archive (session keys under 7,200 through 2021) nor OpenF1 (7,763 on).
  - `meeting_key = 1YYYYRR` (7 digits) and `session_key = 1YYYYRRTT` (9 digits, within the API's `^\d{1,9}$`). `TT` is a fixed code per session type.
  - FIA and Jolpica derive the same key for the same session, so they meet in one row.
  - From 2018, FIA and Jolpica rows attach to the archive's or OpenF1's session, matched by year, round and type. The built Jolpica rule matches a race by its start time within 1 h (A§7), because an archive session stores no round; P3f needs the round, so its plan states how a round is derived for an archive or OpenF1 meeting (the views' `roundNumbers` rule, A§13, or the Jolpica race matched by time). Where no such session exists (H17), they attach to the derived one.

### P3a: History 2018–2022 from the F1 archive

- **Goal:** older seasons in the same views.
- **Scope in:**
  - `archive` job: Index.json walk → `.jsonStream` downloads (token, polite rate) → P2b parser → `lap`/`stint`/… rows with `source='f1-archive'`
  - raw files kept under `/srv/f1/archive`
- **Acceptance:**
  - [CI] the importer runs on synthetic archive fixtures.
  - [box] a 2019 race and a 2021 qualifying render in all v1 views. Spot-check 10 laps against FastF1 output.

### P3d: Probes (gate for P3e–P3g; owner, 2026-11-10)

- **Goal:** settle the [U] facts that the P3 decisions rest on, before building on them.
- **Scope in:**
  - `scripts/archive-probe.ts --token-file <path> [--from 2011] [--to 2017]`: an owner-only script (it refuses under `CI`), on the `fetch-archive.ts` pattern. It asks for `static/<year>/Index.json` per year, at least 2 s apart, and prints only the year, the HTTP status, and with a 200 the number of meetings and sessions. It never prints a body, a URL or the token. 2018 is the control: its 200 proves the token.
  - [box] the 2018 gaps: for the sessions FastF1 reports as broken, find out which other archive files fill what the 10 P3a topics leave empty: the final `.json` states, `TyreStintSeries`, `CurrentTyres`, `LapSeries`, `DriverRaceInfo`, `TimingStats` and `PitLaneTimeCollection`. The sessions:
    - the Italian GP race (phantom stints, FastF1 #930);
    - Azerbaijan (tyre data, #863);
    - Australia FP2 (almost no position data, #677).

    Counts per topic and per field only, through `feed-keys.ts`.
  - [owner] the F1 TV data screens (H9): the owner opens one of those 2018 sessions and one pre-2018 replay in the F1 TV web app with the browser's developer tools. They note which JSON requests the data screens make, by host, path pattern and topic names, never a body or a token. Video does not count.
  - [box] testing sessions: which years' Indexes list pre-season testing, and with which topics.
  - [box] the per-session `Index.json` (FastF1 says it exists from the 2018 US GP FP1): the full topic list per year, as the input to P3e's topic list. This shares #96's topic check (its `--topic` option on `fetch-archive.ts`): whichever lands first, the other reuses it.
  - [box] the 2018 tyre names in `TimingAppData` over every 2018 session, for #126.
- **Acceptance:**
  - [CI] the probe script's argument checks, the `CI` refusal and its output on msw fixtures (statuses only).
  - [box] the probe's output for 2011–2018 and the 2018-gap counts are written into A§6.2, and the F1 TV findings into A§6.3. If F1 TV serves pre-2018 timing, the owner decides before P3e whether H1 changes.

### P3e: Every topic, 2018 to now (owner, 2026-11-10)

- **Goal:** the most complete raw archive (H3, H4, H5), plus rows for the 2018–2022 testing sessions.
- **Scope in:**
  - `archive` job topics: every topic in the session's own `Index.json`. Before the 2018 US GP it has none, so the job uses the list P3d measured. 403 and 404 leave a marker as now.
  - The CLI accepts 2018 to the current year. For 2023 on it downloads files only and writes no rows (H3), and it never downloads during the live window, as now.
  - **Raw-only topics** (telemetry, `TeamRadio`, `ContentStreams` and any topic no row reads) are never parsed. Their file cap is set from P3e's own measurement, and the 16 MiB session cap counts parsed topics only.
  - **Testing:** testing sessions from 2018–2022 get rows. The session type and the views' handling of a testing day follow from P3d. Testing from 2023 on is already OpenF1's. As measured (A§6.2): only the 2020 and 2021 test days are reachable. The 2018 and 2019 guesses answered 403 and 2022 is a 403 as a whole, so those have no rows.
  - [box] H14: one full season on the owner's machine first (`--dir …/fixtures-private/archive`): bytes per topic and per session type, time, and peak RSS. Then the A§14.1 disk budget, the caps and the VM run.
- **Acceptance:**
  - [CI] the topic list, the raw-only rule, the year range and files-only for 2023 on, on synthetic fixtures.
  - [box] the measured season is in A§6.2; 2018 to now is downloaded on the VM with `failed: 0` per year, or each failure is listed with its code. 2022's `index_http_403` is the expected answer, not a failure (H17).
- **The VM run** (owner, 2026-11-22, plan review): now, before Lusail. The `archive` job has no F1 TV password and reads the recorder's cached token, which lasts about 4 days and is renewed only when a session is within 48 h (A§12.3). After Yas Marina (4–6 Dec) every run needs a token pasted by hand until 2027 testing.
  - The run needs the release with #205 on the VM, and it must end before the recorder connects for Lusail FP1 (27 Nov, 60 min before the session): the job stops inside a live window.
  - A token that expires during the run stops it; a rerun skips the files already present. If the token from Las Vegas has run out, paste one (`docs/runbooks/update.md`, "F1 TV token by hand"), or finish the run on the Lusail token between Lusail and Yas Marina.
- **The 2024 probe (H21):** a SessionInfo-only probe by path for the 2024 meetings the Index lacks, on the owner's machine with the token file, at least 2 s apart, keys and paths only (the D1 probe of #130). The sessions found are added to `OFF_INDEX`, and one more `archive 2024` run on the VM fetches them. It does not hold up the run above.

### P3c: Jolpica, 1950–2017 (owner, 2026-11-10)

- **Goal:** race lap times 1996–2017, pit stops 2011–2017, and results from 1950 (qualifying from 1994) in the site (H1, H2, H12).
- **Scope in:**
  - an owner-run `jolpica` import from the CSV dump (`api.jolpi.ca/data/dumps/download/`), never from CI. The dump is kept under `/srv/f1/jolpica` and never committed (CC BY-NC-SA 4.0, ADR-0009). Rows get `source = 'jolpica'`.
  - the derived keys (P3 decisions) and the A§7 changes: the `source` CHECK, and `date_start` for old sessions, which the dump may give only as a date ([U]).
  - from 2018 on, Jolpica is the third source (H6): it cross-checks and fills what the archive and FIA leave empty.
  - its lap rows go through `writeLaps` (P3b), as the `jolpica` candidates; it appends `jolpica` to the merge `ORDER` with the CHECK migration.
- **Acceptance:**
  - [CI] the importer on a synthetic dump: the keys, a race with laps, a pit stop, a results-only 1950 race and a qualifying with Q1–Q3.
  - [box] counts per season, 1950–2017, against the dump's own counts. The laps for every 1996–2017 race the dump lists. 10 laps of a 2017 race spot-checked against its FIA PDF.

### P3f: FIA timing PDFs, 2012 on (owner, 2026-11-10)

- **Goal:** lap times for every session from 2012, plus per-session bests and pit stops (H1, H10, H11).
- **Gate (H20, owner, 2026-11-22, plan review; nothing else of P3f is built before it passes):**
  1. [owner] the terms: `fia.com`'s terms of use and `robots.txt`, read for automated access, text and data mining, and storing copies. formula1.com was ruled out on such a clause (A§6.3). The result goes into ADR-0009.
  2. `scripts/fia-probe.ts`, on the `archive-probe.ts` pattern: the owner's machine only (it refuses under `CI`), a fixed host, no redirects off it, at least 2 s between requests. Per season 2012 to now it asks for the season's event list and one event's document list, and prints only the season, a status or a fixed code, and counts: events, and timing documents per kind (H11). Never a body, a URL or a document.
  3. [box] its output goes into A§6.3: which seasons and document kinds exist, where the 2026 documents live, and the first year of the Race Sector Analysis (all **[U]** today).
  - **Fails if** the terms bar it, the site refuses automated requests, or the 2012–2017 lap documents are missing. Then the owner decides: drop P3f (H6 loses its FIA tier, P3g loses the bests panel, and 2012–2017 keep Jolpica's race laps), or another way in.
  - [CI] the probe's argument checks, the `CI` refusal and its output on msw fixtures.
- **Depends on:** the gate, P3h (the 2022 sessions) and P3c. The `jolpica` job runs before the `fia` job (H18).
- **Scope in:**
  - an owner-run `fia` job: it walks the `fia.com/f1-archives` event pages per season, downloads the timing PDFs at a polite rate, keeps them under `/srv/f1/fia/<year>/<event>/`, parses them and writes rows with `source = 'fia'`. It is resumable like the archive job.
  - parsers for the history chart and lap analysis (lap times), best sectors, the speed trap and maximum speeds, the pit stop summary, the classification and the lap chart. Where the Race Sector Analysis exists (seen from 2023), it also gives per-lap sectors.
  - its lap rows go through `writeLaps` (P3b), as the `fia` candidates; it inserts `fia` before `jolpica` in the merge `ORDER` (H6: FIA > Jolpica; A§7; this replaces "appends"), with a CHECK migration of its own for `fia` on `session`, `lap`, `lap_source`, `pit` and the pit candidates (the Jolpica migration added only `jolpica`).
  - its pit stop summary goes through `writePits`, and `fia` gets a place in `PIT_ORDER` (A§7), before `jolpica`.
  - the row ownership of H18: it writes no `meeting`, `driver` or `result` row and no session row of another source; it creates the practice sessions (`TT` 01–03) nobody has.
  - the rollback trap of P3c again (A§7): an older image's merge throws on a source it does not know, so a rollback past this release needs the `fia` candidates removed first. The runbook says so.
  - `/srv/f1/fia` in `f1-install`, a `jobs`-profile compose service with its bind and its egress, and the A§14.1 and A§14.2 rows.
  - a table for the per-session bests (best sectors and top speeds), which has no home in `lap`.
  - a PDF text library, with an ADR-lite line, or a hand-rolled reader. Decided in the phase.
- **Acceptance:**
  - [CI] each parser on synthetic PDFs built in the tests; never a real FIA file (H10).
  - [box] every 2012–2017 event: the laps per session against Jolpica's laps for the races (differences listed). The 2018–2022 laps against the archive (differences listed). Which seasons and documents are missing.

### P3b: Combine the sources (owner, 2026-11-10)

- **Goal:** one row per lap from every source, by the H6 order, with the source per value (H7, H8).
- **Two PRs** (owner decision D1, 2026-11-12; issue #17, PR 1 says "Part of #17"):
  - **PR 1:** the store, the marking, the merge on every lap write, the OpenF1, archive and recording tiers, the `fill` job, and the [box] on the Mexico race 11404.
  - **PR 2:** after P3d, P3c and P3f. It adds their tiers (`fia`, `jolpica`), the archive's other files where P3d found they help, the Singapore [box] and the 2018 [box]. P3c and P3f write their 2018+ laps through `writeLaps`.
  - **PR 2's scope and [box] changed** (owner, 2026-11-22, plan review):
    - The Singapore [box] and the 2018 [box] are dropped. What PR 1 and P3d measured rules them out (A§6.2, A§7): Singapore's empty cells are empty in the archive too, its 4 empty lap times are unfinished last laps that Jolpica does not list, and the 2018 sessions P3d found broken are either filled by nothing (Australia FP2), not broken in our rows (Azerbaijan) or a stint count (the Italian GP), while `stint` is not merged. The 2018 lap-2 hole was fixed in #198.
    - In their place: counts per season of the cells that `fia` and `jolpica` filled, per column, with every conflict counted (D3).
    - PR 2 also adds the `result` fill of H19: per field, Jolpica fills what the archive's `result` row leaves empty for 2018 on, the archive's values stay, and each filled field is marked with its source. Its storage follows D2's pattern and is settled in the PR's plan mode. Since #219 `pit` is merged too (A§7); `stint` still is not.
  - **The Singapore [box] moved to PR 2** (owner decision, 2026-11-12; dropped on 2026-11-22, above). The archive fills none of the Singapore 2026 race's (11388) `—` cells: our parser follows OpenF1's rules, so both build the same laps from the same feed (A§7, [box] P3b PR 1). FIA and Jolpica lap times can fill its empty lap times. Its empty speed traps are a follow-up issue.
- **Owner decisions** (2026-11-12):
  - **D2, storage:** a candidate table `lap_source` per (session, driver, lap, source), each writer replaces only its own rows and `lap` is rebuilt per session; `lap.filled` is `{column: source}`.
  - **D3, conflicts:** a higher value always stays; a lower source fills nothing on a lap where a lap or sector time both have differs by more than 1 ms; a lap the higher source lacks is added from the next source.
  - **D4, recordings:** they come after the archive (`openf1` > `f1-archive` > `f1-live`, then `fia` and `jolpica` in PR 2), and only a session's `complete` recording fills (#95).
- **Scope in:**
  - a migration for the per-value source, so the view can mark a filled cell: `lap_source` and `lap.filled` (A§7).
  - the merge for 2018 on: OpenF1 or the archive first, then the archive's other files where P3d found they help (PR 2), then FIA, then Jolpica (PR 2). Every difference is logged as counts per session and field.
  - recordings fill OpenF1 nulls too, as first planned (complete ones only, D4).
  - PR 1: the owner-run `fill` job (A§4, A§14.2), which builds the archive and recording candidates from local files and merges again.
- **Out of PR 1:**
  - `stint`, `pit` and `result` are not merged (the scope is per lap).
  - No API change: #132 exposes `filled`.
  - No automatic fill: the owner runs `fill`. A timer can come when P3e downloads the 2023+ files.
- **Acceptance:**
  - [CI] the order and the marking per value on fixtures where the sources disagree.
  - [box] a 2023+ session with an OpenF1 live-ingest hole has fewer `—` cells than before, and they survive a refetch (PR 1: the Mexico race 11404). PR 2 (owner, 2026-11-22, plan review): per season, the cells `fia` and `jolpica` filled per column and the conflicts, from a query the PR supplies; and for one 2019 race and one 2021 race, the `result` fields Jolpica filled (H19), spot-checked against the official classification. This replaces "the Singapore 2026 race has fewer `—` cells than before, and so does each 2018 session P3d found broken".

### P3g: Old-season views (owner, 2026-11-10)

- **Goal:** the views work for every era (H2, H7, H13).
- **Scope in:**
  - per-lap columns (sectors, mini-sectors, traps, stints) are hidden where a session has no data for them;
  - a bests panel: best sectors and top speeds per driver, from P3f;
  - a results view for 1950–1995;
  - a filled cell is marked with its source. This is not web-only (owner, 2026-11-22, plan review): `lap.filled` reaches neither the contracts nor `/laps` today (only `/pits` carries `filled`), so the phase adds it to the `Laps` contract and the route, and the `result` marking of H19 likewise;
  - the one-line note of H17 on a season or weekend that has results and race laps only;
  - the season list reaches back to 1950.
- **Depends on:** P3b PR 2 (the marking and the `result` fill), P3h (2022), and P3f for the bests panel, which is left out if P3f is dropped (H20).
- **Acceptance:**
  - [CI] component tests for a 1950 race, a 2005 race (Jolpica laps only), a 2014 qualifying (FIA), a 2018 race with filled values, and a 2023 testing day.
  - [owner] the same five sessions look right on the phone.

### P3h: The seasons and weekends no better source has (owner, 2026-11-16, #220; planned 2026-11-22)

- **Goal:** the season list has no hole: 2022, and any 2018-on meeting that neither the archive nor OpenF1 has, show their results, race laps and pit stops from Jolpica (H17).
- **Depends on:** P3c (the importer and the dump on the VM). **Owner actions:** the `jolpica` run on the VM.
- **Scope in:**
  - the derived keys beyond 2017 (`jolpica/keys.ts`, A§7): a year of 2018 on is allowed for a round that has no `openf1` or `f1-archive` meeting. Whether a round has one is read from the database at run time, never from a list of years.
  - `TT` 06 Sprint and 07 Sprint Qualifying, and the sprint's result rows: the 2022 season had sprints, and #189 needs the session a sprint's standings attach to. 1950–2017 has no sprint, so no existing key changes.
  - the importer creates those meetings and sessions as it does for 1950–2017 (qualifying, sprint and race; results, race laps, pit stops), and its 2018+ attach tier skips them (they are its own rows, not a `no_match`).
  - **the archive arriving later:** the `archive` job, before it creates a session, looks for a derived session of the same year, round and session type. If there is one, it writes its rows under the derived key: lap and pit candidates through `writeLaps` and `writePits`, and the fields of `session`, `driver`, `stint` and `result` by a rule the phase's plan mode sets per table. `key_mismatch` and the raw files' directory name keep F1's own key. Until F1 serves 2022 this path is proven on a synthetic fixture only.
  - the season response says which meetings are of this kind, so the season page can show H17's line (P3g renders it, or this phase if P3g comes later).
  - A§6.2, A§6.3, A§7 and ADR-0009 amended; #131, #189 and #17 each get one line on 2022.
- **Scope out:** practice and qualifying laps for 2022 (no source; P3f adds FIA's if its gate passes), sectors, mini-sectors, telemetry, standings (#189).
- **Acceptance:**
  - [CI] the importer on a synthetic dump: a 2022 round without a better source gets its meeting, qualifying, sprint and race with the derived keys; a 2021 round that has an archive meeting gets none and still attaches its laps; a rerun is idempotent.
  - [CI] the archive job on a synthetic fixture: a session that matches a derived one writes under the derived key, the Jolpica rows stay where the archive has no value, and a second run changes nothing.
  - [CI] the keys: 06 and 07, the 9-digit bound, and no change to any 1950–2017 key.
  - [box] VM: 2022 has 22 meetings, with counts of sessions, results, laps and pit stops against the dump's own counts; the `no_match` count of the 2018+ tier falls by the 2022 races.
  - [owner] the 2022 season page and one 2022 race look right on the phone, with the note.
- **Reviews:** a fresh-session `/code-review` (it changes what the archive job writes); a Sonnet security review is recommended. Branch `claude/p3h-season-holes`. The issue is opened from this section; #220 closes with this plan PR.

### P4: Redesign (owner, 2026-11-07)

- **Source:** the design review in `docs/design/2026-11-redesign/`: the README with proposals R1–R10, the renders, and the mock-up whose CSS (`mockup/app.css`) and markup (`mockup/screens.mjs`) show each screen. The owner kept all ten proposals on 2026-11-07, including the four that change an A§13 rule: R1 (`/`), R4 ("other" times as plain text), R6 (the Fit window as the chart's default) and R10 (state in the URL).
- **Rules for every P4 phase:**
  - Web only: the API, the contracts, the CSP and the images stay as they are (A§10 already serves `/pits` and `/race-control`).
  - The mock-up is a reference for the look and the behaviour, not code to copy. Keep the app's patterns: React components, pure functions with unit tests, contract parsing, and only custom properties from React. Keep the theme switch on `prefers-color-scheme`; the mock's `data-app-theme` exists only for the review page.
  - Each phase amends A§13 for what it changes, marked "(owner, 2026-11-07)", and keeps every rule it does not name.
- **Order:** P4a first. Then P4b and P4c, one after the other (both change `views/Session.tsx`). P4d after P4a, P4e after P4d, P4f after P4b.

### P4a: Design system and accessibility base (R9, R5)

- **Goal:** one token, type and shape system for the other P4 phases.
- **Scope in:**
  - tokens in `apps/web/src/styles.css` from `mockup/app.css`: surfaces (`--bg`, `--panel`, `--raised`), lines, `--fg`, `--muted`, `--dim`, the timing colours (light-theme green `#0f7553`), `--live` (live, a red flag or a failure only), `--amber` (SC and VSC), the mini-sector "other" fill and the heat steps; no brand accent
  - type scale: one label style (12 px, bold, upper case, +0.06 em, `--muted`) for table heads, eyebrows and strip labels; body and tables 14 px, the tower 15 px, titles 26 px, nothing under 11 px; a display stack of installed fonts (`"DIN Alternate", Bahnschrift, system-ui`) for titles and the clock, no font file
  - team colours on the light theme: a copy darkened (hue kept) to at least 3:1 on `--bg`, set by `teamStyle()` as a second custom property
  - mini-sector shapes (Mini-sectors and the tower): overall best full height with a ring (an outline, not a box-shadow), personal best full height, pit lane full height and hatched, other and unknown half height, no data a dashed outline; the legend shows the shapes
  - focus: a 3 px `:focus-visible` outline (inset inside `.scroll`); every `.scroll` box a focusable, named region (`tabIndex=0`, `role="region"`) with `scroll-padding` clear of its sticky header and columns
  - `@media (forced-colors: active)` rules for the mini-sectors, markers, compound dots and pressed buttons; cues drawn with box-shadow move to outline or border
  - screen-reader words: a `.vh` class, ", overall best" and ", personal best" on coloured values, the compound dot `aria-hidden` with its words beside it
- **Scope out:** each view's layout (P4b–P4f).
- **Acceptance:**
  - [CI] the contrast test checks every text token on `--bg`, `--panel` and `--raised` in both themes (≥ 4.5:1) and the mini-sector fills on `--bg` (≥ 3:1).
  - [CI] a property test (fast-check): the light-theme clamp reaches 3:1 on `--bg` for any six-digit colour and keeps its hue.
  - [CI] a colour-separation test: purple, green and plain text are ≥ 15 ΔE (OKLab × 100) apart for normal vision and ≥ 8 under simulated deuteranopia and protanopia, in both themes.
  - [CI] component tests: the mini-sector class per code, the screen-reader words, focusable named scroll regions.
  - [CI] the build test still finds no inline style or script and no `data:` or `blob:` URL.
  - [owner] on a phone and a laptop, both themes match `docs/design/2026-11-redesign/renders/` in feel.

### P4b: Session views: lap table, tiles and qualifying (R4, R3)

- **Goal:** the session page points at the bests and reads qualifying by phase.
- **Scope in:**
  - lap table (A§13 amended): "other" values in plain text (already landed in P4a: owner, 2026-11-07, O1); purple keeps its box with a light tint, green stays bold; in- and out-laps dimmed with IN (OUT only where no compound chip starts the stint); a stint rule beside the compound chip; SC, VSC and red-flag laps banded in the lap header from `/sessions/:key/race-control`; the driver and Best columns frozen; a "Δ to own best" view per metric with a one-hue step behind the value (in, out, deleted and neutralised laps show the word instead)
  - `trackPeriods()`, a pure function from race-control rows to SC, VSC and red-flag periods in laps; a message without a lap number is listed, never banded
  - session tiles on the Laps tab: fastest lap, best S1–S3, the sum of best sectors (so named, never "ideal lap"), top speed (speed trap), each with its holder and lap, `—` with a reason when absent; for qualifying: pole and each phase's cut-off
  - qualifying and sprint qualifying, a "By phase" view: each driver's best valid lap per phase from `quali_phase`, the phase's fastest boxed purple, the margin to that phase's cut-off (inside or out), labelled knock-out lines, Δ to pole and timed laps; the number that went through comes from the data (who set a time in the next phase), so 20- and 22-car fields both work; "Every lap" keeps today's table
- **Scope out:** compare and stints (P4f), the live tower (P4d).
- **Acceptance:**
  - [CI] unit tests: `trackPeriods` (SC, VSC, red, overlapping periods, a null lap number), the sum of best sectors, the cut-offs and margins (20 and 22 cars, a driver without a time, a deleted lap), the Δ steps.
  - [CI] component tests: plain "other" text with purple boxed and green bold, the frozen columns, the VSC header band, a tile's `—` with its reason, the knock-out lines.
  - [box] the race-control forms `trackPeriods` relies on are counted over every 2023–2026 race with a query the PR supplies, and written into A§6.1.
  - [owner] Mexico City 2026 qualifying by phase matches the F1 TV classification.

### P4c: Wayfinding and a spoiler-safe start (R7, R1)

- **Goal:** any session in two taps, without seeing a result first.
- **Scope in:**
  - `/` (A§13 amended): `/live` while a recording is open, else the newest season's page; never a lap table in result order
  - the season page: "This weekend" first (the meeting in progress, else the next one), each session with Amsterdam time, the track time beside it and its state in words (laps ready, recorded with a Replay link, live now with a Follow link, next, scheduled, cancelled struck through); an "Up next" countdown; the rest of the season as cards; no result anywhere on the page
  - the header and the session head: a breadcrumb switcher (season, meeting, session) with previous and next session; an eyebrow (year, round, place), the meeting as the h1 with a boxed session tag; the weekend's sessions as pills that keep the current tab; a Replay link when the session has a recording
  - the round number only where it can be derived: the count of non-cancelled meetings with a race session up to this one, so testing never counts
  - routes: `/replay` lists the recordings (`/live` links to it); the season switcher as year links in a popover, not a `<select>`
  - `document.title` per route; after an in-app navigation, focus moves to the h1; the Live and Status links stay mounted with `aria-current`
- **Scope out:** the pit wall and the player (P4d, P4e).
- **Acceptance:**
  - [CI] unit tests: the `/` decision (an open recording, a season with and without a started session, no seasons), the weekend choice and the session states (inside a weekend, between weekends, after the last race, a cancelled session), the round numbers.
  - [CI] the season page renders no result: no position, time or gap.
  - [CI] the title for every route.
  - [owner] on a phone, any 2026 session is two taps from `/`, and nothing shows a result before a session is opened.

### P4d: The pit wall (R2, R3)

- **Goal:** the live and replay screen tells the story of the session at a glance.
- **Scope in:**
  - a status strip above the tower: the session light, the lap, the time left (counting down locally while `Extrapolating`), the weather, and the latest race-control message (text only)
  - the session light (owner, 2026-11-07) at the front of the strip: red, yellow and green lamps in fixed positions, the lit one named in words (Track clear, Yellow flag, Safety car, VSC, VSC ending, Red flag, Stopped, Chequered flag, Not started, or "Track status unknown" for a code it does not know), from `SessionStatus` and `TrackStatus`; while a session runs, the tab title starts with the same word
  - beside the tower (below it on a phone): race control up to T, newest first, with category filters and counts; "within a second" pairs from the intervals (races only); the fastest lap so far
  - the tower: "Leader" instead of the leader's lap count; places since the start (`GridPos`) as ▲ or ▼ with a number, in `--fg` and `--muted`, never green or red; the sector time over its mini-sector strip (6 × 8 px, the P4a shapes) with a legend; tyre with age and new or used; IN PIT and OUT tags; a tap on a driver focuses that row
  - [U] the tower per session type: the practice and qualifying gap and interval fields (reportedly `TimeDiffToFastest`, `TimeDiffToPositionAhead`, and `Stats` per qualifying part) checked on a recording, typed in `packages/contracts/src/live.ts`, `—` with a reason where a gap does not exist
- **Scope out:** the player bar (P4e).
- **Acceptance:**
  - [CI] unit tests on synthetic states: the strip (clear, SC, VSC, red), race control by T and category, the within-a-second pairs, places since the start.
  - [CI] the session light for every `TrackStatus` code, an unknown code and the `SessionStatus` values (not started, stopped, finished), each with its word; the tab title's prefix while a session runs.
  - [CI] the tower fills Gap and Int for synthetic practice, qualifying and race lines.
  - [CI] feed text renders as text only: a message holding markup stays text.
  - [box] the practice and qualifying gap fields are checked on a real recording with a command the PR supplies, and the fact is written into A§11.
  - [owner] in a replayed 2026 race, the strip, the panel and the tower agree with the F1 TV graphics.

### P4e: The player (R2, R1, R10, R5)

- **Goal:** one control model around T, nothing ahead of T, and a reload that comes back where you were.
- **Scope in:**
  - one control model (A§13 amended): every nudge moves T, so −5 is always earlier; live, −5 adds 5 s of delay and +5 takes 5 s away (never below 0); a compact cluster on wide screens and the equal row on a phone; a clock line in the bar (T, the time left, the lap, and the mode: LIVE with its delay, or replay playing or paused); "Delay not set" while live at 0 s
  - only the past (A§13 amended): seek-bar markers by shape (a tall tick for the start, a band for SC, VSC or red from its start to its end, left open up to T while it lasts, a checker for the chequered flag); "Back to" chips that seek to markers already seen and to the focused driver's last stop; no forward jump anywhere
  - after a forward seek, one dismissible line of what was skipped (SC and VSC periods, stops, deleted laps, incidents), never a modal and never anything after T
  - a paused seek shows a still frame (A§13 amended): after the debounce, open the stream at T, render its snapshot and close it, one at a time
  - state in the URL (A§13 amended): `/replay/:recording?t=HH:mm:ss` (Amsterdam clock) kept with `replaceState` on pause, on seek and every 15 s; loading it opens paused at t ("Resumed at 21:44:05: press Play when the video is there"); a bad or out-of-range `t` is ignored
  - an opt-in "Announce events" toggle feeding one polite live region (track status, the start and the finish, a new overall best, one line after a seek), at most one line per 5 s; while playing, the seek bar's `aria-valuetext` changes per minute
- **Scope out:** the compare picks in the URL (P4f).
- **Acceptance:**
  - [CI] component tests (happy-dom, like `player.test.tsx`): the nudge direction live and in replay; no forward jump control; markers and chips only at or before T; the skipped-events line; a still frame opens and closes exactly one stream; `?t` parsing and writing (a recording across midnight, garbage, out of range); announcements throttled.
  - [CI] the existing player tests (one stream at a time, reconnect, watchdog) still pass.
  - [owner] the P2e sync test again: after one adjustment a replayed 2026 race stays within ±2 s of the F1 TV replay for 10 min, and a reload resumes paused at the same T.

### P4f: Compare and stints (R6, R8, R10)

- **Goal:** Compare explains the race, and stints read on a real lap scale.
- **Scope in:**
  - the picker: picked drivers as chips with the reference named, "Add driver" opening the full chip grid, a Reference choice above the deltas; the picks in the URL (A§13 amended: `?d=3,63`, pick order, the first is the reference), kept by the Compare and Mini-sectors links
  - the lap chart (A§13 amended): a Fit window (the picked drivers' fastest valid lap − 1 s, floored, to + 3 s) with the 107 % window as a toggle; laps above the window as triangles on the top edge with their value in the tooltip; each driver's own best as a ringed dot; deleted laps hollow (10 px); `showAllSymbol: true` and no symbol on ordinary laps, so no marker is ever thinned away; SC, VSC and red bands from `trackPeriods()` (P4b); line keys in the legend; end labels in `--fg` that never collide; whole-second ticks; a tooltip with the value first, then Δ to the reference, the compound and flags; the next line type whenever two team colours are within ΔE 15 (8 colour-blind) after the light clamp, not only when they are equal
  - a gap chart per driver to the reference from the laps' own line crossings (`date_start`, nothing interpolated), with the same bands; a best-lap duel per sector; a 4 px bar in each delta cell from a centre hairline, `--muted` only
  - stints: ticks every 10 laps and at the last lap with hairlines through the rows, SC and VSC as dashed lines, a track to each driver's last lap so a hole in the data shows, 2 px gaps between stints, an inset ring on pale fills in the light theme, labels hidden by a container query instead of clipped, used sets marked, stops counted, and each row a 44 px button whose popover lists its stints
- **Acceptance:**
  - [CI] chart option tests: `showAllSymbol` is true, a deleted lap keeps its hollow point at 390 px, triangles mark the laps above the window, the Fit bounds, the line-type rule by ΔE.
  - [CI] unit tests: the gap from line crossings (a missing lap, pit laps, a lapped driver) and the stint layout (a track to the last lap, a stint without laps).
  - [CI] `?d` parsing: unknown and duplicate numbers dropped, order kept.
  - [CI] ECharts still loads only on Compare, and its chunk passes the dist scan.
  - [owner] comparing two drivers in the Mexico City 2026 race reads the same as the F1 TV timing.

### P5: Weather (owner, 2026-11-07)

- **Decision:** a Weather tab on the session page (summary, chart, race laps on the timeline, a rain map around the circuit), a one-line summary in the session head, and a Weather tab in the player.
- **Sources** (checked 2026-11-07):
  - Point weather (air and track temperature, humidity, pressure, rain yes/no, wind): OpenF1 `/weather` for the session pages (2023+, about one sample a minute), and the feed's `WeatherData` for live and replay. Both are the same track-side station, which the recorder already records.
  - MET Norway was checked and dropped. Its Nowcast and radar cover only Norway, Sweden, Finland and Denmark, and its global `locationforecast` is a model refreshed every 6 h outside the Nordics.
  - The rain field: the Open-Meteo model grid (CC BY 4.0, free for non-commercial use). It is sharp only where a high-resolution model runs: about 1.5–3 km in Central Europe, the UK and North America, 9–25 km elsewhere. It is modelled rain, not radar, and the page says so.
  - Circuit outlines: `bacinger/f1-circuits` (MIT; all 25 venues of 2026), vendored with its notice.
  - The surroundings: a simplified OpenStreetMap extract per circuit (ODbL), only after the licence ADR of P5c is approved.
- **Rules for every P5 phase:** the browser still makes no third-party request: every source is fetched by our server or vendored. Each phase amends A§6, A§7, A§10 and A§13 for what it changes, marked "(owner, 2026-11-07)".
- **Order:** P5a after P4b and P4c (all three change `views/Session.tsx`). P5b after P5a and P4e (`views/Player.tsx`). P5c after P5a; its player part needs P5b.

### P5a: The Weather tab (OpenF1)

- **Goal:** every session since 2023 shows how its weather went.
- **Scope in:**
  - OpenF1 `weather` as the seventh per-session endpoint: zod schema (each field nullable and bounded by its column), fixtures, a `weather` table keyed (session_key, date), the `raw_response.endpoint` CHECK extended, grants (`f1_ingest` replaces, `f1_api` reads)
  - a re-queue in the same migration: every `final`, not cancelled session goes back to `fetched` with `next_fetch_at` = `date_end` + 35 min, so the running daemon fetches all seven endpoints once more (about 455 sessions × 7 requests ≈ 2 h 15 min, paused during live windows)
  - `GET /sessions/:key/weather` with a strict contract and the A§10 cache rule
  - the route `/:year/:meeting/:session/weather` and a Weather tab after Stints:
    - tiles: air and track min–max, humidity, pressure, wind (mean, max, prevailing direction as a compass point), and rain: "Dry", or its periods in Amsterdam time
    - a chart on the lazy ECharts chunk: air and track temperature as two line types, rain as bands, the rest in a rich-text tooltip
    - in `Race`-type sessions, the leader's lap at each sample (the highest lap any driver has started, from the laps already loaded) in the tooltip and beside each rain period ("laps 23–27")
  - a one-line summary in the session head on every tab ("Air 24–27 °C · Track 38–45 °C · Dry")
- **Scope out:** the player (P5b), the rain map (P5c).
- **Acceptance:**
  - [CI] the schema parses its fixtures (a dry session, a wet session, empty), the golden outputs match, and arbitrary JSON never throws.
  - [CI] integration: ingest writes the weather rows and their raw row, a duplicate date keeps the last, a re-run is idempotent, and an empty answer after rows is `empty` and keeps them.
  - [CI] the migration: a final session becomes `fetched` and the next tick processes it; cancelled, scheduled and failed sessions are unchanged; `f1_api` reads `weather` and cannot write it.
  - [CI] the route parses against its contract; a bad key gives 400, an unknown key 404, and the cache follows the session state.
  - [CI] unit tests: the summary (nulls, all null, rain periods split by a gap, compass points at 0° and 359°), the leader's lap (before the start, mid-race, after the flag, not a race).
  - [CI] chart option tests: two line types, rain bands, the lap in the tooltip only in races, and data strings stripped of `{`, `|` and `}`.
  - [CI] ECharts stays out of the initial bundle and is loaded only by the chart views (Compare and Weather), and the dist scan passes with no new allowance.
  - [box] after the deploy the re-queue has drained, and a query the PR supplies counts the sessions with weather, the rainfall values, the sample interval and any rows outside the session window. The facts go into A§6.1.
  - [owner] a wet 2024–2026 session reads the same as the F1 TV weather graphic.

### P5b: Weather in the player

- **Goal:** live and replay show the weather up to T.
- **Scope in:**
  - a pure `weatherRow(view, t)` in `packages/contracts`: the feed's `WeatherData` strings become a row of the P5a contract (non-numbers become null)
  - the playback `snapshot` carries `weather`, every sample so far from the same replay pass (A§11.3); the client appends a row on each `WeatherData` delta
  - the player's tabs Tower · Laps · Weather; the Weather tab reuses P5a's tiles and chart on the rows up to T, with race laps from the stream's lap rows
- **Scope out:** the rain map in the player (P5c).
- **Acceptance:**
  - [CI] unit tests: `weatherRow` on numbers as strings, an empty string and garbage.
  - [CI] the playback property extended: the snapshot's `weather` at a random T equals a full replay to T, and the client-applied deltas give the same rows.
  - [CI] component tests (happy-dom): a `WeatherData` delta appends a row, a seek back drops later rows, and nothing after T is shown.
  - [owner] in a replayed 2026 race the Weather tab agrees with the F1 TV weather graphic at three moments.

### P5c: The rain map

- **Goal:** see where the rain was around the circuit, and when.
- **Scope in:**
  - a licence ADR first (ADR-0008): `bacinger/f1-circuits` (MIT), the OpenStreetMap extract (ODbL against PolyForm Strict: a Produced Work or a Derivative Database, the attribution) and Open-Meteo (CC BY 4.0). No OSM-derived file lands before the owner approves it; without approval the map shows the outline and the scale rings only.
  - `scripts/map-extract.ts` (the owner's machine only, refuses under `CI`): per circuit, the outline from the vendored GeoJSON plus coastline, water and main roads within about 6 km from Overpass, simplified and projected, written as one JSON per circuit that the web loads lazily
  - a mapping from OpenF1's `circuit_short_name` to the outline id, covering every circuit of 2023–2026
  - a rain job in the `ingest` daemon with its own state per session, rate limiter, fixed hostnames, timeouts and fixed error codes: a grid of about 7 × 7 points around the circuit; the Historical Forecast API once for a past session; every 15 min while a session is live, then once more after it ends; a backfill of past sessions within a daily call budget
  - tables for the grid and its 15-minute frames, and `GET /sessions/:key/rain`
  - the map on the Weather tab (and in the player up to T): an SVG with the OSM layers, the outline, 1 km rings to 5 km, a north arrow, rain cells in three intensity steps with a legend, a time slider, a text summary per frame, and the attributions
- **Acceptance:**
  - [owner] ADR-0008 approved before any OSM-derived file is committed.
  - [CI] unit tests: the grid points, the projection (a known distance within 1 %), the intensity steps, and the circuit mapping over the 2023–2026 meetings fixtures.
  - [CI] msw tests: the Open-Meteo client refuses redirects, times out, caps the body and maps failures to fixed codes; the job's live refresh, final fetch, back-off and daily budget run on a fake clock.
  - [CI] integration: the job stores frames, the route parses against its contract, and it is `no-store` until the grid is final.
  - [CI] component tests: the map (outline, rings, cells by class, legend, attributions), the slider, the text summary, the "no outline" and "not fetched yet" states; the contrast test classifies the rain tokens.
  - [CI] the build test: the map data loads lazily per circuit, and the dist scan passes.
  - [box] every `circuit_short_name` in the VM database maps to an outline, and the rain backfill finishes within the budget (a query and log counts the PR supplies).
  - [weekend] during a live session the grid refreshes every 15 min, and the player's map never shows a frame after T.
  - [owner] a wet 2024–2026 session shows rain where the broadcast reported it.

### P6: Team radio (owner, 2026-11-09)

- **Decision:** the player lists the team-radio clips up to T, and each one plays in the page (P6a). Transcripts follow once a local Whisper spike has measured cost and accuracy (P6b). Onboard radio from F1 TV goes further than the curated clips, gated on DRM (P6c).
- **Sources** (checked 2026-11-09, on the owner's machine):
  - The feed's `TeamRadio` topic, recorded since P2c, already reaches the browser in the playback stream (only `.z` topics are skipped). Each capture is exactly `{Utc, RacingNumber, Path}`: 164 capture messages in 11397, 11404 and 11408, with no transcript.
  - The clip is `https://livetiming.formula1.com/static/<SessionInfo.Path><Path>`, an MP3 at 128 kbps, mono, 48 kHz (about 6 s in the sample). It answered 200 without a token on 2026-11-09, unlike the archive's JSON files (A§6.2).
  - About 20–30 clips per session. F1 picks them, so they are not all the radio. From speech (the file name's track-local time) to `Utc`: a median of 21–27 s, 90 % within 35–40 s, and at most 46 s.
  - The feed's other audio, `AudioStreams` "Live coverage (EN)", is commentary, and `ContentStreams` adds the live text commentary. Neither is radio, and neither is used.
  - The F1 TV onboard channels carry each driver's radio (owner). They are only an option if the streams carry no DRM (P6c).
- **Rules for every P6 phase:**
  - The browser still makes no third-party request: clips are fetched by the recorder, which already reaches `livetiming.formula1.com`, and served by our `api` under `media-src 'self'`.
  - Audio and transcripts are F1 data: never committed (A§12.1 invariant 3), and test fixtures are synthetic.
  - We never build anything that gets around DRM.
- **Order:** P6a first, now, in two PRs (owner, 2026-11-22, plan review). P6b after P6a and its spike. P6c is closed.

### P6a: Team radio in the player

- **Goal:** live and replay list the team-radio clips up to T, and each one plays in the page.
- **Two PRs, built now** (owner, 2026-11-22, plan review):
  - **Why the download first:** the clips answered without a token once, on 2026-11-09. F1 put the archive's JSON on the same host behind a token in October and has stopped serving 2022, so the clips of sessions already recorded may not stay reachable. The download and the backfill do not wait for the page.
  - **PR 1, the download:** the `TeamRadio` view and `radioFile`, the recorder's download, the `radio <recording dir>` role, and the [box] backfill of every recording on the VM, run as soon as the release is deployed. It changes nothing in the `api`, the CSP or the web.
  - **PR 2, the page:** the route, `media-src 'self'`, the card, and the [weekend] and [owner] checks.
  - **The [weekend] check:** Yas Marina 4–6 Dec 2026 if PR 2 is deployed by then, else 2027 pre-season testing, stated in the PR.
- **Rules the first plan text missed** (the 2026-11-09 gap analysis on #84, and this review):
  - **Each capture is paired with its session.** A connect's first Subscribe state can still hold the previous session's captures (A§11.1), and a recording that starts mid-session holds the clips so far. A capture is fetched under the `SessionInfo.Path` that was in force when it first arrived, and one whose `Utc` lies before the session's start is skipped; the card hides the same captures the download skips.
  - **The `radio` role runs in the `live` service**, as `reindex-recordings` does (A§12.5): it needs `/srv/f1/live` read-write and the egress to `livetiming.formula1.com`, and no other service has both. It uses the shared recorder-directory reader of #109.
  - **The cache rule is an exception to A§10**, which is `no-store` on everything under `/api` but a final session's routes: a clip never changes, so the clip route answers `private, max-age=31536000, immutable`. PR 2 writes the exception into A§10 and the device copy into A§12.1's accepted risks.
  - **The stream's topic list:** `TeamRadio` reaches the browser today because it is not in `UNPARSED`. If #215's allow-list lands first, `TeamRadio` goes on it.
  - **If the clips go behind the token:** the download stays anonymous in this phase. A clip that answers 401 or 403 gets a fixed code and no retry, and the owner then decides whether the recorder may send its token to that path (ADR-0005).
- **Scope in:**
  - a `TeamRadio` view in `packages/contracts` (`Captures`: `Utc`, `RacingNumber`, `Path`) and a pure `radioFile(path)`, the basename only when `Path` is `TeamRadio/<1–64 of A–Z a–z 0–9 _>.mp3`
  - the recorder downloads each new clip into `<recording>/radio/`:
    - one at a time, anonymous, no redirects, 15 s timeout, `audio/mpeg` only, at most 2 MB, written through a temporary name with mode `0600`
    - retries after 5 s, 30 s and 120 s, then a fixed error code; no download under the disk floor
    - it never blocks the feed, and a stop aborts what is pending
  - a role `radio <recording dir>` that replays a recording's lines and fills `radio/`, for the recordings made before P6a
  - `GET /api/v1/playback/:recording/radio/:file`:
    - the path from the `recording` row, opened with `O_NOFOLLOW`, a regular file of at most 2 MB
    - `audio/mpeg`, `private, max-age=31536000, immutable`, `Accept-Ranges: bytes`
    - a single byte range answers 206 (Safari needs it), an unsatisfiable one 416; HEAD gets no body; the fixed A§10 errors
  - `media-src 'self'` in the CSP, and a test that pins the whole CSP
  - a "Team radio" card in the player's side panel under race control, newest first: the driver in team colour, the time, the driver's lap at `Utc` from the stream's lap rows, and a native `<audio controls preload="none">`. Click to play (owner, 2026-11-09)
- **Scope out:** transcripts (P6b), autoplay, onboard radio (P6c), and radio on the OpenF1 session pages (OpenF1 `/team_radio`; a later idea).
- **Acceptance:**
  - [CI] unit tests: `radioFile` on valid paths, traversal, odd extensions, over-long names and non-strings.
  - [CI] msw tests for the download:
    - each new capture is downloaded once, duplicates across Subscribe states are skipped, and invalid `Path` and `SessionInfo.Path` values are skipped
    - a redirect, a wrong content type and a body over 2 MB are refused
    - a timeout, the retries on a fake clock, then the fixed codes
    - no download under the disk floor, and an abort leaves no temporary file
  - [CI] the recorder's integration test: a `TeamRadio` delta leaves the clip in `<dir>/radio/` while the feed keeps flowing.
  - [CI] the `radio` role: a bad argument exits 64 (`EXIT_USAGE`), and a replay of a test recording fills `radio/` once.
  - [CI] integration tests for the route: 200 and its headers, 206 and 416, HEAD, 400 for a bad id or file, 404 for an unknown recording or a missing file, a symlink refused, 401 without the Access JWT.
  - [CI] the pinned CSP includes `media-src 'self'`.
  - [CI] component tests: the card (order, driver, time, lap, empty state, escaping), and in happy-dom a `TeamRadio` delta adds an item while a seek back drops it.
  - [box] `radio <dir>` on the VM's São Paulo recordings: the clips found, downloaded and failed (counts only).
  - [weekend] in a live session clips appear at about T and play on desktop and on the phone, and the recorder stays within its limits (`f1-measure`). Yas Marina 4–6 Dec 2026, else 2027 pre-season testing (owner, 2026-11-22, plan review).
  - [owner] in a replay, a clip sits where it airs on the F1 TV replay.

### P6b: Transcripts of the clips

- **Goal:** each clip shows what was said, under the clip in the Team radio card.
- **Decided (owner, 2026-11-09, after the spike and the listening check):** `large-v3-turbo`, on the VM, in Docker.
- **The Whisper spike** (owner's machine, 145 clips of six sessions, `fixtures-private/radio/spike/`; numbers on the P6b issue):
  - faster-whisper int8 at 2 threads, word error rate against a `large-v3` reference:
    - `large-v3-turbo`: 0.22, 10.6 s per clip, 2.1 GB
    - `distil-large-v3`: 0.24
    - `small.en`: 0.30, 2.5 s per clip
    - `base.en`: 0.37
  - A prompt of names gains 0.6 to 1.7 points, and driver names stay the weak spot.
- **Runtime:** whisper.cpp (MIT, no dependencies) with the same turbo weights, not faster-whisper (24 Python packages; ADR-0006 rules out Python). It runs one process per clip, so it holds no memory between clips.
- **Gate: passed 2026-11-09** (owner's machine, the same 145 clips; pins and numbers on the P6b issue):
  - limits: it reads the MP3 directly; a clip without speech exits 0 with no text; p50 ≤ 20 s per clip; peak RSS ≤ 2.5 GB; word error rate ≤ 0.25 against the reference
  - whisper.cpp v1.9.5 with turbo q8_0 at 4 threads: p50 12.9 s, peak RSS 1.17 GB, word error rate 0.221 (faster-whisper turbo had 0.220)
  - at 2 threads p50 is 22.7 s, which fails, so `stt` runs 4 threads (owner, 2026-11-09)
  - `-nt` fails the error rate (0.265). In whisper.cpp it decodes without timestamp tokens, and the decoder then drops whole stretches of a clip.
  - whisper.cpp's default VAD (100 ms silence, 30 ms pad) cuts speech; the faster-whisper defaults fix it
- **Scope in:**
  - the server image, `deploy/server/Dockerfile`:
    - a builder stage compiles `whisper-cli` from the pinned release tarball (`ADD --checksum`, as dbmate)
    - CMake: no shared libraries, no OpenMP, `GGML_NATIVE=OFF` with AVX2, FMA and F16C on and AVX-512 off; no `GGML_BACKEND_DL`
    - the binary and the Silero VAD model (885 kB, `ADD --checksum`) go into the runtime image
    - there is no new image, so neither the workflows nor `f1-update` change
  - the turbo model (`ggml-large-v3-turbo-q8_0.bin`, 874 MB) on the host in `/srv/f1/models`:
    - fetched once by a new idempotent `deploy/bin/f1-model`: a pinned Hugging Face revision and sha256, installed `0444` root
    - `f1-install` creates `/srv/f1/models` (0755 root) and `/srv/f1/transcripts` (0700 62532) and installs `f1-model`
  - a compose service `stt` on `F1_SERVER_IMAGE`:
    - `network_mode: none`
    - `/srv/f1/live` and `/srv/f1/models` read-only, `/srv/f1/transcripts` read-write
    - `mem_limit: 3g`, `cpus: 4.0`, `cpu_shares: 256` (`live` and `api` win under load), `pids_limit: 64`
    - the node healthcheck
    - `api` gets `/srv/f1/transcripts` read-only
  - a role `stt`, a daemon like `live`:
    - every 30 s it lists `<recording>/radio/<name>.mp3` (regular files of at most 2 MB, no symlinks) without a result yet, newest first, one at a time
    - it runs `whisper-cli -m <model> -t 4 -bs 5 -l en -np --vad -vm <vad> -vsd 2000 -vp 400 -vspd 0 -f <clip>` (never `-nt`) through `execFile` (120 s timeout, 1 MiB output, the stop signal)
    - it strips the `[… --> …]` prefix of each output line (`^\[[^\]]*\]\s*`) and joins the lines with a space; text without a letter or digit counts as no speech (one silent clip printed only `.`)
    - it writes `<recording>/<name>.txt` (empty means no speech; at most 4000 characters) under `/srv/f1/transcripts`, through a temporary name, mode 0600
    - one retry, then an empty `<name>.fail`
    - fixed codes `stt_timeout`, `stt_exit`, `stt_spawn`; logs never carry text, paths or stderr
    - without the model it logs `stt_model_missing` once and stays idle and healthy, checking again on every scan
    - it beats on every scan and every 30 s while a clip runs
  - `GET /api/v1/playback/:recording/radio`:
    - `{ "<name>.mp3": text | null }`, where `null` means it failed
    - at most 500 entries; each file opened with `O_NOFOLLOW`, at most 16 KB
    - `{}` without a directory, 404 for an unknown recording, `no-store`, the fixed A§10 errors
  - a `RadioText` contract
  - the web:
    - `useRadioText` polls every 15 s while the recording is open and fetches once in a replay
    - the text sits under each clip as plain text, marked as an automatic transcript
    - "Transcribing…" shows while the recording is open; nothing shows on a failure or without speech
  - ADR-0010, speech-to-text with whisper.cpp on the VM:
    - licences: whisper.cpp MIT, the OpenAI weights MIT
    - the gate's numbers
    - no network
    - the data flow: clips and text never leave the VM, are never committed and are never posted to GitHub
  - A§4, A§10, A§11 (`stt`), A§12, A§14.2 (`stt`'s budget), the install and update runbooks, and the role list in CLAUDE.md
- **Scope out:** language detection (`-l en`), a prompt of names, hand correction, search over transcripts, and onboard radio (P6c).
- **Acceptance:**
  - [CI] unit tests of `stt` with a fake `whisper-cli` on `PATH`:
    - valid names only; done and failed clips skipped; newest first
    - the 2 MB cap; a symlink skipped
    - a timeout or a failed exit gives one retry, then `.fail`
    - a missing model idles, logs once and is picked up later
    - an abort kills the child and leaves no temporary file
    - the text cap; no text in the logs
    - the timestamp prefix is stripped, and output without a letter or digit gives an empty `.txt`
  - [CI] `stt` takes no argument: an extra one exits 64.
  - [CI] integration tests for the route:
    - a failure gives `null`, and no directory gives `{}`
    - 404 and 400
    - a symlink skipped, the size cap
    - 401 without the Access JWT, `no-store`
  - [CI] the `RadioText` contract.
  - [CI] component tests:
    - the text under the clip
    - "Transcribing…" while open, nothing on a failure
    - escaping
    - the hook polls only while the recording is open
  - [CI] `hardening.sh`: `stt` in the service list, the binds and the secret consumers, and a new no-network check with a negative case.
  - [CI] `e2e.sh`:
    - `stt` runs idle and healthy with an empty models directory
    - the new directories are created, and a second `f1-install` run still changes nothing
    - `whisper-cli --help` exits 0 in the runtime image with `--network none`
  - [box] on the VM, after `f1-model`, over the clips of P6a's `radio` backfill:
    - transcribed, empty and failed counts
    - p50 and p90 seconds per clip
    - `stt`'s peak memory (`f1-measure`), with no OOM
    - AVX2 in `/proc/cpuinfo`
  - [weekend] in a live session the text appears within about 60 s of its clip, and `live` and `api` stay within their limits. 2027 pre-season testing, unless P6b is deployed before Yas Marina (4–6 Dec 2026) (owner, 2026-11-22, plan review).
  - [owner] a spot check of 10 transcripts against the audio.
- **Rollout order:**
  1. the P6b release is deployed (`current.env`)
  2. then `sudo deploy/bin/f1-install`
  3. then `sudo f1-model`

  `f1-install` recreates the stack with the image already deployed, so running it earlier makes `stt` exit 64.
- **Order:** after P6a is merged (the gate has passed).
- **Notes from the plan review** (owner, 2026-11-22, plan review):
  - The VM has 6 vCPU and 12 GB (A1, done). "The VM's 1 CPU" in A§11.3 means a container's `cpus: 1.0`. So `stt`'s 4 threads fit, through `cpu_shares`, next to the other services; the [box] still checks AVX2.
  - `stt` is a seventh daemon and `api` gets a second read-only bind: `hardening.sh`'s exact maps and A§14.2's table change with it. The gate measured a peak of 1.17 GB, so the `mem_limit: 3g` is checked against the [box] number and lowered if that holds.
  - `/srv/f1/transcripts` joins the off-VM copy (#224).

### P6c: Onboard radio (closed, owner, 2026-11-22)

- **Closed without a build** (owner, 2026-11-22, plan review): the F1 TV streams are taken to carry DRM, and the phase's own gate said "DRM present = stop". #86 is closed as not planned.
- **What it was:** the radio from every driver's F1 TV onboard channel, recorded and transcribed, beyond the clips F1 picks. Its gate was a DevTools check of one onboard channel for DRM, then a 10-minute measurement, then an ADR on recording F1 TV audio.
- **The rule stays:** we never build anything that gets around DRM (P6 rules, H9). Reopening this needs a new owner decision and that DevTools check first.

### P7: Telemetry (owner, 2026-11-10; replanned 2026-11-15; the plan of #122)

- **Goal:** car telemetry and track position in the site (H15): the cars on a map in the player, the top speed and the full-throttle share of each lap, and speed, throttle and brake traces on Compare. #122 (owner, 2026-11-09: telemetry traces and a car-position map reopen A§1) is this plan, and A§1 now lists them.
- **Gate (passed):** the spike of #122 ran [box] 2026-11-15, on the owner's machine (WSL) and in the f1-server image on the VM. Its numbers are on [#122](https://github.com/mwijkhuisen/F1_Timings/issues/122#issuecomment-6894255124) and in A§6.1, A§6.2, A§7, A§11.3 and A§14. They are counts, sizes, rates and timings only: the scripts and the decoded data stayed on the owner's machine (A§12.1 invariant 3).
  - **Decoder:** about 180,000 `.z` messages decoded with 0 failures, all raw deflate, the largest 11.7 KB. A 95 min race decodes in 868 ms of CPU on the VM's 1 CPU, and the spike's whole analysis peaked at 236 MB RSS there.
  - **Storage:** a packed row per driver-lap takes 3.3–3.9 GB and 645 k rows for 2018 to now, and a lap reads in 0.2 ms. A row per sample would take 53–63 GB and about 600 M rows. The disk has 960 GB free.
  - **Sources:** OpenF1's `car_data` and `location` equal our recordings (99.9–100 % of rows). The 11404 archive is cut off after lap 55, holds about 60 % of the samples, and 15 % of its matched Position samples differ **[U]**. The 11408 archive equals its recordings.
  - **Map frame:** a similarity transform fitted per session lands a p90 of 7–19 m from the P5c outline, inside the outline's own error of about 25 m. Interlagos' origin moved about 311 m between 2021 and 2026, so the frame is not per circuit.
  - **Stream:** positions at 2 Hz cost about 3 MB an hour uncompressed, and a snapshot grows by about 430 B.
- **Decisions** (owner, 2026-11-15, #122; they live in A§6, A§7, A§10, A§11.3 and A§13, T8):
  - **T1, sources:** a complete token recording first. The archive fills the laps the recording lacks, and covers 2018–2025 and any session without a token recording (2022 only if F1 serves it again, A§6.2). OpenF1's `car_data` and `location` are only a [box] cross-check, never ingested.
  - **T2, storage:** one PostgreSQL row per session, driver and lap, with packed `bytea` columns (CarData 10 B per sample: a time delta and RPM, the speed as uint16, gear, throttle, brake and DRS as uint8; Position int16 X, Y and Z and the status, with the time and X/Y delta-encoded). A `telemetry` job derives it from the raw files, and it is rederivable (A§2 principle 3). Not a row per sample, and not files (a new format). The player's map needs no table.
  - **T3, the traces' x-axis:** distance in metres from the lap start along the car's own Position path (CV 0.09–0.13 % across clean laps, against 0.21 % for integrated speed). A sample gap over 1.5 s breaks the line, and nothing is filled or interpolated across it (A§2 principle 4). Gaps over 1 s are normal jitter (the longest is about 1.4 s).
  - **T4, map transport:** positions travel in the playback SSE stream behind a parameter, `pos=1`, thinned to at most 2 Hz (the first sample per 500 ms bucket). That gives one clock for live and replay, nothing after T by construction, and about 3 MB an hour uncompressed (the SSE route is not compressed). The scan keeps only the last raw `Position.z` line before T and decodes it for the snapshot (one event, about 430 B), and later lines are decoded as they stream. `CarData.z` stays out of the stream.
  - **T5, map frame:** a similarity transform (rotation, uniform scale, offset and mirror: every spike fit was mirrored, with y flipped), fitted per session from the session's own on-track Position samples onto the P5c outline (km frame, `apps/web/src/map/<id>.json`). It is not stored per circuit. The spike's residual p90 is 7–19 m, inside the outline's own about 25 m (15 m simplification and 10 m rounding). In P7a the api fits from the recording's first complete on-track lap (the implementation, its cache and where it runs are for P7a's plan mode). The map shows no car until a fit exists, also in a live session.
  - **T6, per-lap figures:** the top speed anywhere on the lap and the share of the lap at full throttle, in the lap views and the API (P7b). There is no DRS figure: 2026 has no DRS channel (channel 45 is present in 2019 and 2021).
  - **T7, phases, map first:** P7a, the decoder and the player map (recordings only); P7b, storage, the job, the route and the per-lap figures; P7c, the traces on Compare. Traces in the player's Compare tab are out of P7.
  - **T8:** no new ADR. The choices live in A§7, A§10, A§11.3 and A§13.
- **Sources:**
  - **The recordings** (P2c): `CarData.z` and `Position.z` lines of the 19 topics a token gets (A§11.1), read by the playback reader.
  - **The archive** (P3a, P3e): the same two topics as raw files under `/srv/f1/archive`, 2018 on (A§6.2).
  - **OpenF1** `car_data` and `location` (2023 on, about 3.7 Hz): the cross-check only (A§6.1).
  - The facts of the format, the rates, the sizes and the 11404 truncation are in A§6.2.
- **Rules for every P7 phase** (owner, 2026-11-15, #122):
  - **Spoiler safety:** the player shows nothing after T (positions come only through the playback stream). On the session pages telemetry shows only inside an opened session.
  - **Data:** decoded telemetry is F1 data (A§12.1 invariant 3), never committed. The `.z` parser fixtures are synthetic: made in the test with `deflateRawSync` from synthetic JSON. Any committed fixture is a `.jsonl` or `.jsonStream` of at most 32 KiB in `apps/server/test/fixtures/{live,archive}/`. The zip-bomb input is generated in the test, never committed.
  - **Decoder bound:** base64, then `inflateRawSync` with `maxOutputLength` 256 KiB per message (the largest seen is 11.7 KB), then `JSON.parse`. Every message in the spike was raw deflate (0 of about 180,000 had a zlib header), so a zlib-wrapped payload counts as a failure. A failed message is counted and skipped, never thrown out of a scan.
  - **Gaps:** never filled, interpolated or extrapolated (A§2 principle 4).
  - Each phase amends A§6, A§7, A§10, A§11.3 and A§13 for what it proves or changes, marked "(owner, 2026-11-15, #122)", and writes an **[U]** it settles back in the same PR.
- **Order:** P7a first, now: it needs nothing from P3e. P7b after P7a (it reuses the decoder and the fit) and, for 2018 on, after P3e (#130). P7c after P7b.

### P7a: The decoder and the player map (recordings only)

- **Goal:** the player shows where every car is at T, live and in replay.
- **Depends on:** P2d and P2e (playback and the player, merged), #101 (the stream-open log line), P5c (the outlines, merged). It needs nothing from P3e. **Owner actions:** none ([weekend] and [owner] checks).
- **Scope in:**
  - `decodeZ` (A§11.3): the bounded decoder, a pure function, with its failure counts.
  - the Position parser: decoded messages to samples (`Position[].{Timestamp, Entries.<n>.{Status, X, Y, Z}}`, A§6.2), `X = Y = 0` dropped, `Status` read as `OnTrack`/`OffTrack` or a number, ids that are not cars left out.
  - `pos=1` on the playback stream (A§10, A§11.3): thinned to 2 Hz, the snapshot's last position, nothing after T, the HEAD rule, the stream unchanged without it.
  - the per-session fit (T5): the similarity transform onto the P5c outline from the first complete on-track lap, and where it runs and how it is cached (the plan's decision).
  - a Map tab in the player (A§13): SVG dots on the outline in team colour, a car without a sample for over 1.5 s drawn hollow at its last position and never moved, a CSS transition only between consecutive samples, no car before the fit, 390 px.
  - A§6.2, A§11.3 and A§13 amended for what the phase proves.
- **Scope out:**
  - the CarData parser, the table, the job and the route (P7b);
  - the per-lap figures (P7b) and the traces (P7c);
  - the archive: P7a reads recordings only;
  - a frame stored per circuit (T5), and the map on the session pages.
- **Acceptance:**
  - [CI] `decodeZ`: a raw-deflate payload decodes; a zip bomb generated in the test is refused at the bound without breaking the scan; base64 junk, a zlib-wrapped payload and bad JSON are counted.
  - [CI] the fixtures are synthetic and `test/no-f1-data.test.ts` is green.
  - [CI] playback with `pos=1`: no `pos` event after T, at most 2 per second of session time, the HEAD rule, and without `pos=1` the stream is unchanged.
  - [CI] the fit recovers a synthetic rotated, scaled, mirrored and offset track to under 1 m.
  - [CI] component tests (happy-dom): the Map tab draws dots at T, a stale car hollow, and no car before the fit.
  - [box] WSL, the 11404 and 11408 recordings: the fit's p90 is within the spike's (at most 20 m), and the stream-open log line (#101) with and without `pos=1`.
  - [box] VM, 11412: `scan_ms` and bytes per minute of the stream at 2 Hz (the spike: about 50 KB a minute).
  - [weekend] Yas Marina 4–6 Dec 2026 (else Lusail 27–29 Nov if P7a is ready; else 2027 pre-season testing, stated in the PR): the live map follows the timing tower, and shows nothing after T.
  - [owner] a phone check at 390 px.
- **Models:** build on Opus 5.5 at `xhigh`, plan mode first; code review on Sonnet 5.5 at `xhigh`; security review on Opus 5.5 at `xhigh`; GitHub chores on Haiku 5.5 at `low`. Branch `claude/p7a-player-map`. Issue #192.

### P7b: Storage, the job, the route and the per-lap figures

- **Goal:** every lap with telemetry has its trace and two figures, from the recordings first and from the archive after.
- **Depends on:** P7a (the decoder, the Position parser and the fit) and, for 2018 on, P3e (#130, the raw `.z` files in `/srv/f1/archive`). The VM backfill of the recordings comes first. **Owner actions:** the `telemetry` runs on the VM.
- **Scope in:**
  - the CarData parser: channel ids 0 RPM, 2 speed, 3 gear, 4 throttle, 5 brake, 45 DRS where present. The names of 4, 5 and 45 follow FastF1 (MIT), as a reference only, and their meaning beyond that is **[U]** (A§6.2).
  - the `telemetry_lap` table and the per-session frame (A§7): a migration, grants (`f1_ingest` replaces, `f1_api` reads), `db:types`. The frame table (`telemetry_session`) is deferred to a follow-up issue (owner, 2026-11-16, P7b plan, D3): nothing reads it yet.
  - `telemetry <session_key>… | --all [--archive-dir <path>] [--live-dir <path>]`, the `fill` pattern (A§4): it logs in as `f1_ingest`, reads `/srv/f1/archive` and `/srv/f1/live` read-only, makes no network call, and its directory flags follow the `fill` rule. The laps come from the `lap` table, and the T1 precedence decides the source of each lap. A `jobs`-profile compose service (A§14.2).
  - `GET /api/v1/sessions/:key/telemetry?driver=&lap=` (A§10): one driver-lap, bounded, a zod contract in `packages/contracts`.
  - T6 in the laps API and the lap views (A§13): the top speed and the full-throttle share, `—` without telemetry.
  - A§6, A§7, A§10, A§13 and A§14 amended for what the phase proves.
- **Scope out:**
  - the traces on Compare (P7c) and anything in the player beyond P7a;
  - OpenF1 ingest of `car_data` and `location` (T1: a cross-check only);
  - a row per sample, and a DRS figure (T2, T6).
- **Acceptance:**
  - [CI] the CarData parser and the packing round trip on synthetic fixtures; gaps are never filled.
  - [CI] the T1 precedence: a complete recording wins, and the archive fills a lap the recording lacks.
  - [CI] the route: one driver-lap, the size bound, 401 without Access, 404, and the answer parses against its contract.
  - [CI] `db:types --verify`.
  - [CI] T6 on synthetic laps, and `—` for a lap without telemetry.
  - [box] the dev database with 11404 and 11408: rows and bytes per session against the spike (5.8 MB and 1,141 rows for the 11404 archive), the job's time and RSS.
  - [box] VM: the recordings first, then 2018 on after P3e: rows and GB (the spike: 3.3–3.9 GB), and failures 0 or each listed.
  - [box] the OpenF1 cross-check on one 2023+ session: at least 99 % of OpenF1's `car_data` rows equal a stored sample.
- **Models:** build on Opus 5.5 at `xhigh`, plan mode first; code review on Sonnet 5.5 at `xhigh`; security review on Opus 5.5 at `xhigh`; GitHub chores on Haiku 5.5 at `low`. Branch `claude/p7b-telemetry-store`. Issue #193.

### P7c: Traces on Compare

- **Goal:** compare two laps by speed, throttle and brake along the track.
- **Depends on:** P7b (the route and the stored laps). **Owner actions:** none ([owner] check).
- **Scope in:**
  - a telemetry card in `Comparison` (`apps/web/src/views/Compare.tsx`, A§13): speed with throttle and brake (and gear) for two picked laps, by default each driver's fastest.
  - x = distance (T3), and a gap breaks the line (`connectNulls: false`).
  - DRS as a thin strip only where the channel exists (2019 and 2021). As built (2026-11-16, A§13): the strip shows for a session year of 2025 or earlier, which replaces "2019 and 2021".
  - ECharts in its lazy chunk, at 390 px.
  - only inside an opened session (P4c's spoiler rule); A§13 amended.
- **Scope out:** traces in the player's Compare tab (out of P7), a DRS strip for 2026, any new endpoint.
- **Acceptance:**
  - [CI] the trace option builder and its 390 px SVG render (`init(null, null, { renderer: 'svg', ssr: true, width, height })`, as in `compare.test.tsx`).
  - [CI] a gap breaks the line.
  - [CI] the ECharts lazy-chunk check in `test/build.test.ts` still passes.
  - [owner] a phone check of a 2019 lap pair and a 2026 lap pair.
- **Models:** build on Opus 5.5 at `high`; code review on Sonnet 5.5 at `xhigh`; security review on Sonnet 5.5 at `high` (recommended: it renders API numbers only); GitHub chores on Haiku 5.5 at `low`. Branch `claude/p7c-compare-traces`. Issue #194.

### P8: Championship standings (owner, 2026-11-15; the plan of #123)

- **Goal:** every race and sprint since 2023 shows the drivers' and constructors' championship standings after it, inside its Result tab.
- **Decisions** (owner, 2026-11-15, #123): D1 standings appear only as a section of the Result tab (reversed by #201: P8b); D2 drivers and constructors tables plus a progression chart; D3 P8 covers 2023 on, and 1950–2022 is #189 (Jolpica's standings tables); D4 OpenF1's `championship_drivers` and `championship_teams` are the ninth and tenth endpoints, with a cross-check on `/status`; D5 the standing after a settled session is the next session's `points_start` (it heals OpenF1's stale `session_result.points` in 7779 and 9213), with the sum as the fallback. The [U] facts are in A§6.1, the rules in A§9.
- **Scope in:**
  - `session_result.points` kept by the schema and the normaliser into `result.points` (`real`, null without a value; only OpenF1 writes it)
  - OpenF1 `championship_drivers` and `championship_teams` as the ninth and tenth per-session endpoints, fetched for each openf1 `Race`-type session (races and sprints) by `session_key`: zod schemas (each field nullable and bounded by its column), fixtures, tables `championship_driver` and `championship_team` keyed (session_key, driver_number) and (session_key, team_name), the `raw_response.endpoint` CHECK extended, grants (`f1_ingest` replaces, `f1_api` reads). The failure rule is the starting grid's: a failure keeps the stored rows and never fails the session, and a 404 "No results found." is an empty answer (A§8)
  - `rederive` derives them from their raw rows, and a missing raw for these two is not `incomplete` (A§8)
  - a re-queue in the same migration: every final openf1 race-type session of 2023 on goes back to `fetched` (about 113 sessions × 10 requests ≈ 1,130 requests ≈ 45 min, paused during live windows); it trips `due_backlog` once
  - `timing/standings.ts` (pure): the counted sessions, people by `full_name` through the season's `driver` rows, the standing from the next session's `points_start` with the sum as the fallback, the countback on race results only, this session's points and the place change (A§9)
  - `GET /sessions/:key/standings` with a strict `Standings` contract and the A§10 cache rule (`final` and not `provisional`); the service worker's pathname regex gains `standings`
  - `/status` gains `standings_mismatch` (A§10)
  - on the Result tab of a race-type session: a "Standings after this race" or "Standings after this sprint" section with a Drivers and a Constructors table and a points progression chart on the lazy ECharts chunk, with a provisional caption (A§13)
- **Scope out:** 1950–2022 (#189); `ChampionshipPrediction` (U7, A§6.1); standings outside the Result tab (#118).
- **Acceptance:**
  - [CI] the schemas and the normaliser keep `points` (the golden `session_result-normal` and `-sprint` fixtures gain it), and new `championship_drivers-*` and `championship_teams-*` fixtures (a race, a sprint, a 404 qualifying) are recorded with `record-fixture.ts` on the owner's machine once the schemas exist.
  - [CI] unit tests of `standings.ts`:
    - the healed chain (a stale `session_result` corrected by N's `points_start`)
    - the fallback, and the absent-person carry
    - a number that is not in the session's `driver` rows
    - one person with two numbers
    - a team change
    - the race-only countback against a sprint-only tie
    - a full tie
    - a cancelled session
    - a later session never counted
  - [CI] a route integration test: the contract, the errors, the cache rule with `provisional`, and no later session's points.
  - [CI] a `/status` `standings_mismatch` integration test.
  - [CI] the ingest: the two endpoints' failure and 404 rule (the session carries on, `fail_count` unchanged), and `rederive` derives them.
  - [CI] component tests: the section only on race-type sessions with rows, the provisional caption, none on Season, `/` or the player, the chart at 390 px, and `build.test.ts`'s chart users list.
  - [box] the migration and `rederive --all`, then the re-queue drained:
    - every 2023+ race and sprint row has `points` (counts)
    - every counted session has championship rows (counts)
    - `standings_mismatch` lists 7779 (1 row) and 9213 (9 rows), and any other entry is explained
  - [owner] the final 2023, 2024 and 2025 standings and the current 2026 one match the official tables; a 2024 race, a 2025 sprint and a 2026 race look right on the phone.
- **Models:** build on Opus 5.5 at `high`; code review on Sonnet 5.5 at `xhigh`; security review on Sonnet 5.5 at `medium`; GitHub chores on Haiku 5.5 at `low`. Branch `claude/p8-standings`.

### P8b: The season standings page and final caching (owner, 2026-11-21; the plan of #201, with #214)

- **Goal:** the championship standings of a season on a page of its own, reached from a header link and the season page, and the two final answers of #214 that never cache now do.
- **Decisions** (owner, 2026-11-21, #201): E1 a "Standings" header link after Live · Replays · Status, always mounted, to `/<year>/standings` (the route's or the player's year, else the newest `/seasons` year), a second link under the season page's h1, and the year menu links `/<y>/standings` on that route; E2 #214's rule settles the finale, so `provisional` is false from 1 January and the caption is reworded to be true before then; E3 drivers and constructors side by side from a breakpoint B2 measured with #202's model, else one column, the chart below at full width; E4 the standings show as soon as the page opens, nothing lands by itself, links and titles stay names. (owner, 2026-11-16, #214): a season's last counted session is settled from 1 January (UTC) of the next year, with no per-season constant; a gridless final session takes the session's cache rule once `date_end` + 24 h has passed. The issue's defaults are kept: the web picks the latest non-cancelled `Race`-type session with `ingest_state` `fetched` or `final` from `/seasons/:year` and asks `/sessions/:key/standings` (no new endpoint); after a sprint the page shows the standings after the sprint; the page needs the network; one column at 390 px.
- **Scope in:**
  - B1 server (#214): `standings(season, key, now)` with the 1 January rule, the standings route passing `Date.now()`, the rain route's gridless rule (it reads `date_end` itself); tests in `standings.test.ts`, `api.int.test.ts` and `sw.test.ts`
  - B2 web (#201): the `standings` route and title in `lib/routes.ts`, `latestCounted` in `lib/season.ts`, `views/Standings.tsx` reusing `StandingsSection` with a heading prop, the header link, `yearOf` and the year menu, the season link, the E2 caption, the B2 grid in `styles.css`, the router entry
- **Scope out:** 1950–2022 (#189); a round picker; offline for the page.
- **Acceptance:**
  - [CI] the B1 tests: 31 Dec 23:59:59.999 UTC is provisional and 1 Jan 00:00 is settled; a mid-season fallback in a later year and the running season's finale stay provisional; a past season's finale answers `private, max-age=86400` with its `?v=`, the running season's finale `no-store`; a gridless final session the final rule after the window and `no-store` inside it; `sw.test.ts` stores both answers.
  - [CI] `routes.test.ts`: `/2026/standings` parses, `/2026/standings/x` is Not found, the title is "Standings 2026".
  - [CI] `season.test.ts`: `latestCounted` skips cancelled, `scheduled`, `due` and `failed` sessions, a sprint after the last race wins, ties go by `session_key`, and no candidate gives null.
  - [CI] component tests: the page has the heading and its Result link, both tables, the chart, and the caption only when `provisional`; the empty text; the header link on every route with the E1 year, and the year menu keeping the view; the season page link, with the existing spoiler test still passing.
  - [CI] the layout model: two columns at B2 and above, one below it, and no sideways scroll at 360 px or 390 px.
  - [CI] `pnpm check` is green, and A§9, A§10 and A§13 are amended wherever the build differs from the plan.
  - [owner] after the release, in the browser's DevTools (the api refuses a curl without an Access JWT): 2025's finale standings and a gridless final session's rain answer carry `max-age=86400`; 2026's latest race's standings `no-store`.
  - [owner] on the phone at 390 px and on the desktop, in light and dark: 2025 shows the final standings without the caption; 2026 the current standings, after Las Vegas or Lusail; 2022 the empty text; the header link works from a session page and from the player.
- **Models:** build on Opus 5.5 at `high`; code review on Sonnet 5.5 at `high` (recommended); no security review (no new route or input; only the cache headers of two existing routes change); GitHub chores on Haiku 5.5 at `low`. Branch `claude/p8b-standings-page`; the PR says "Closes #214, Refs #201".

### P9: Across sessions (owner, 2026-12-04; the plan of #118)

- **Goal:** three pages that span sessions: a search over every session, a circuit's history and a driver's season, built as P9a, P9b and P9c (in that order: P9b uses P9a's index, P9c uses P9b's gate), with one spoiler cut for the pages that show results.
- **Decisions** (owner, 2026-12-04, #118):
  - X1 one cut for every page that spans sessions: the newest non-cancelled meeting with a started session, and anything later, is hidden behind one "Show <meeting>" button, for that page view only, the same on every device; the circuit page uses it too (not "the whole current season").
  - X2 one new route `GET /api/v1/sessions` (names only, `no-store`), fetched once when the search first opens, not ~77 `/seasons/:year` calls.
  - X3 the circuit history runs from 1950 through a hand-written alias table; any other name maps to itself; pre-2018 columns without data show '—'.
  - X4 search ships without a `/` key; #116 adds it with its WCAG 2.1.4 setting, so #118 no longer depends on #116.
- **Defaults** (taken without an owner question; the plan PR lists them so the owner can overrule):
  - Y1 three phases, P9a to P9c (precedent P7a–c), not one branch `claude/cross-session`.
  - Y2 the gate runs in the web: the routes send every row, the page hides by the cut and sums the teammate counts from the shown rows only, so the reveal needs no refetch.
  - Y3 search targets are the season page's own (`sessionState`): a recorded session links its replay, a live one `/live`, else its Laps; a "Replay" tag where it links a replay.
  - Y4 the driver key is the slug of `driver.full_name` (numbers change, acronyms collide); route `/:year/drivers/:driver`.
  - Y5 teammate counts cover Qualifying and Race sessions only; Qualifying by the highest phase both set a time in, else the better position, else not counted; Race by position when both are classified, a DNF/DNS/DSQ of either counted apart, never a win.
  - Y6 entry links, names only: the circuit name on the season page's meeting card and the session head; driver names on the Result tab and the standings page; teammates on a driver's page; the driver's page links `/<year>/standings`.
  - Y7 all three new routes are `no-store`; the service worker's regex is unchanged, so none is stored offline.
  - Y8 a "Go to" button in the header opens a popover holding the combobox, so the header does not grow on a phone; at most 50 options, newest first, with a "Keep typing: n more" line.
- **Scope out (all three):** points (P8 owns them), offline for these pages, the `/` key (#116).
- **Docs:** A§10 (three routes, `no-store`, the service worker's list) and A§13 (routes, titles, the header's "Go to", Pages across sessions, Search, Circuit page, A driver's season, Shared code).

### P9a: Session search (owner, 2026-12-04; #118)

- **Goal:** find any session by name from any page, without a result in the list.
- **Decisions:** X2, X4, Y3, Y8 above.
- **Scope in:** the `SessionIndex` contract and `GET /sessions`; `views/Search.tsx` and its header button; the `api.ts` hook (enabled on first open).
- **Scope out:** points, offline, the `/` key.
- **Acceptance:**
  - [CI] `api.int.test.ts`: `/sessions` parses against the strict contract on a synthetic two-season database, excludes cancelled sessions and meetings, is `no-store`, and carries no result field.
  - [CI] component tests (happy-dom): the filter (case, accents, multi-word, year), the replay-first target, the combobox roles and keys (↓/↑/Enter, `aria-activedescendant`), 44 px options, the 50 cap, no time, position or gap in the list.
  - [CI] `pnpm check` is green, and A§10 and A§13 are amended wherever the build differs from the plan.
  - [owner] after the release on the phone at 390 px: "monza 2019" finds the race, and a recorded session opens its replay.
- **Models:** build on Opus 5.5 at `high`; code review on Sonnet 5.5 at `xhigh` (required: a new route); security review on Sonnet 5.5 at `high` (recommended); GitHub chores on Haiku 5.5 at `low`. Branch `claude/p9a-session-search`.

### P9b: Circuit history (owner, 2026-12-04; #118)

- **Goal:** one page per circuit with every year's pole, winner, fastest lap, best sectors, track periods and track temperature, behind the shared spoiler cut.
- **Decisions:** X1, X3 above.
- **Scope in:** `circuit-ids.ts` and the moves (`slug`, `isValid`/`bestOf`, `trackPeriods`); the `Circuit` contract and `GET /circuits/:id`; `spoilerCut` and the cut's reveal; `views/Circuit.tsx`, the route and title, the two entry links.
- **Scope out:** points, offline, the `/` key.
- **Acceptance:**
  - [CI] unit: `circuitId` on every alias, accents and an unknown name; `spoilerCut` during a weekend, between weekends, on 1 January before any session, with a cancelled meeting, and on an empty index.
  - [CI] `api.int.test.ts` on synthetic seasons in all three sources: the merged circuit across names, 400/404, `no-store`, the nulls.
  - [CI] component tests: a hidden meeting renders no result until its button, a failed `/sessions` renders none, the fixed line, no sideways scroll at 360/390 px.
  - [box] the owner prints the VM's names (`select circuit_short_name, min(year), max(year) from meeting group by 1 order by 1;`, read-only) and the PR shows every 2018+ circuit with an older twin aliased.
  - [U] which Jolpica years have a Qualifying classification.
  - [CI] `pnpm check` is green, and the docs are amended wherever the build differs from the plan.
  - [owner] Monza and Melbourne on the phone.
- **Models:** build on Opus 5.5 at `high`; code review on Sonnet 5.5 at `xhigh` (required: a route and the spoiler rule); security review on Sonnet 5.5 at `high` (recommended: a path parameter); GitHub chores on Haiku 5.5 at `low`. Branch `claude/p9b-circuit-history`.

### P9c: A driver's season (owner, 2026-12-04; #118)

- **Goal:** one page per driver and year with the teammate counts and a row per session, behind the same cut.
- **Decisions:** X1, Y2, Y4, Y5, Y6 above.
- **Scope in:** the `statusOf` move; the `DriverSeason` contract and `GET /seasons/:year/drivers/:driver`; the counts (Y5) in the web; `views/Driver.tsx`, the route and title, the entry links (Y6).
- **Scope out:** points, offline, the `/` key.
- **Acceptance:**
  - [CI] unit: the counts (the highest common phase, the position fallback, DNFs apart, sprints not counted, a mid-season teammate swap gives two teammates).
  - [CI] `api.int.test.ts`: two numbers in one season merge under one slug, teammates per session, 400/404, `no-store`.
  - [CI] component tests: a hidden session renders no result and moves no count until revealed; the links are names.
  - [CI] `pnpm check` is green, and the docs are amended wherever the build differs from the plan.
  - [owner] a 2025 driver with a mid-season team change on the phone.
- **Models:** as P9b. Branch `claude/p9c-driver-season`.

## 4. Owner actions

| # | Action | Needed by |
|---|---|---|
| A0 | Approve this plan | P0 |
| A1 | Resize the Waterheight VM to 6 vCPU / 12 GB | P1f |
| A2 | Choose the hostname on your Cloudflare zone. Create a tunnel, put its token in `/etc/f1/secrets/cf_tunnel_token`, and route the hostname → `http://caddy:80` | P1f |
| A3 | Cloudflare Zero Trust: Access application for the hostname, allow policy = your email, one-time PIN login. Put the team domain + AUD tag into `/etc/f1/f1.env` | P1f |
| A4 | Put the F1 TV email and password in `/etc/f1/secrets/f1tv_username` / `f1tv_password` | P2a (spike: locally), P2c (VM) |
| A5 | GitHub: GHCR packages public, branch protection on `main`, Dependabot on | P0 / P1f |
| A6 | healthchecks.io: create `f1-ingest` and `f1-live` and put the ping key in a secret file | P1f / P2c |
| A7 | Record the remaining 2026 sessions with FastF1 (P2-rec) | Mexico City onward |
| A8 | Create a fine-grained GitHub token for agent sessions on this repository only (contents, pull requests and issues read/write; no Administration, no secrets) and log agent sessions in with it instead of your admin token (A§12.4) | P1f |
| A9 | Run `scripts/archive-probe.ts` with your F1 TV token, and note which JSON requests the F1 TV web app's data screens make for a 2018 session and a pre-2018 replay (H9: hosts, paths and topic names, never a body or a token) | P3d |
| A10 | Download the Jolpica CSV dump to the VM (`/srv/f1/jolpica`), and to `fixtures-private/jolpica/` for the [box] checks | P3c |
| A11 | Run the P3e download on the VM before Lusail FP1 (27 Nov), with the release that holds #205 deployed; paste a token if the Las Vegas one has run out | P3e |
| A12 | Run the 2024 path probe with your token file (H21), then `archive 2024` on the VM once its sessions are in `OFF_INDEX` | P3e |
| A13 | Read `fia.com`'s terms and `robots.txt` for automated access and stored copies, and run `scripts/fia-probe.ts` (H20) | P3f |
| A14 | Run `radio <dir>` over every recording on the VM as soon as P6a's first PR is deployed | P6a |
| A15 | Set up the daily pull on your Windows PC into an encrypted OneDrive folder, and keep its key somewhere that is not OneDrive (#224, A§3) | #224 |

## 5. First task

**P0: Foundation.** Open the issue from §3, then branch `claude/p0-foundation`. Copy the gotchas section and the tsconfig/biome/vitest/pnpm policy setup from Waterheight (adjusting names `rws` → `f1`), and verify each pin against the 7-day release-age rule.
