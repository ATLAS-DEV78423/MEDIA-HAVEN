# MEDIA_HAVEN Core Journey: Explicit Source Selection, Episode Acquisition, and On-Demand Recovery

**Date:** 2026-11-27
**Status:** Draft — implementation requires approval
**Scope:** Plan only. No implementation or live environment actions are authorized by this document.

## Objective

Make the core journey truthful and reviewable:

1. Select a movie or a specific TV/anime episode.
2. Search the operator-configured source service for that item.
3. Show a bounded shortlist and require the operator to choose a specific result.
4. Bind acquisition and subsequent playback to the selected media identity.
5. Keep playback behind the existing probe and Defender verification gates.
6. If the Docker-managed backend is unavailable when the operator requests an operation, let the Windows host perform one serialized, bounded readiness/recovery operation on demand; never autostart at app launch or substitute a host backend.

The source-selection/acquisition work and supervisor lifecycle work are independent, separately reviewable tracks. They must not be merged into one broad transport refactor.

```mermaid
flowchart LR
  A[Select movie or episode] --> B[Search configured source]
  B --> C[Review shortlist]
  C -->|Operator confirms exact candidate| D[Acquire for selected media ID]
  D --> E[Probe and Defender verification]
  E --> F[Play same media ID]
  G[Operator requests backend operation] --> H{Backend ready?}
  H -->|yes| I[Forward signed named command once]
  H -->|no| J[Host: serialized bounded recovery]
  J --> K{Authenticated readiness?}
  K -->|yes| I
  K -->|no| L[Safe failure; do not forward]
```

## Evidence and governing constraints

- ADR-0024 requires operator-configured discovery and explicit human confirmation of a selected source. The existing `MediaDetailsPage.tsx` renders shortlist candidates with Confirm actions, but its Play path currently searches again, selects `items[0]`, and calls acquisition without that confirmation.
- `crates/core/src/acquisition.rs::source_set` associates acquisition with the supplied media ID. The frontend currently sends series IDs for series acquisition; that does not prove episode-level identity.
- The persistence schema already represents `media_items.kind = 'episode'` with `series_id`, `season_number`, and `episode_number`; `library_episodes` lists locally indexed episodes. Catalog wanted-item support creates movie/series rows, not a selectable episode row.
- `library_detail` does not return a standalone episode detail. `library_episodes` is the current episode-summary route. `playback_start` retains probe and Defender gates, and `media_source_path` resolves paths by ID.
- `apps/desktop/src-tauri/src/supervisor.rs` has bounded lifecycle operations. `lib.rs` does not manage/wire a supervisor, and renderer command forwarding to `127.0.0.1:8080` has no on-demand recovery gate. `apps/desktop/src/App.tsx` only presents the service-down state.
- `docs/architecture/docker-workspace.md` and roadmap P1-08 describe on-demand recovery; unconditional app-start autostart is out of scope.
- Preserve ADR-0005/ADR-0013 boundary: the host owns the supervisor and signed command boundary; the service remains in the Docker-managed WSL workspace. Stop with `compose stop`; do not use `down` for ordinary shutdown or recovery.

## Explicit non-goals

- No live Prowlarr/Torznab search, title submission, credential use, acquisition, WSL/Docker invocation, install, setup, or playback during implementation tests or planning.
- No source scraping, bundled tracker/indexer definitions, alternate source providers, or automatic source selection.
- No host-side backend fallback, Docker Desktop migration, WSL configuration changes, runtime installation, startup autostart, container `down`, or host-network listener.
- No weakening/bypassing of probe or Defender gates; no raw filesystem paths, source credentials, API tokens, or backend error strings in renderer DTOs.
- No general visual redesign, unrelated library cleanup, deletion/cleanup workflow changes, or release-readiness claim.
- No attempt to satisfy outstanding CP-0–CP-7 or P0-10/P0-13/P0-14 release evidence as part of this task.

## Track A — Explicit source confirmation and episode-bound acquisition

### A1. Establish behavior tests and preserve movie compatibility

**Likely files**
- `apps/desktop/src/pages/Details/MediaDetailsPage.test.tsx`
- `apps/desktop/src/pages/Details/MediaDetailsPage.tsx`
- Relevant API/types tests under `apps/desktop/src/services/`

**Work**
- Replace tests that currently bless Play selecting the first search result with assertions that searching only renders a shortlist and does not call `source_set` or begin acquisition.
- Verify that only the operator's chosen Confirm action submits that exact candidate to `source_set`.
- Verify empty results, search failure, no selection, repeated clicks, and loading/error states do not silently acquire anything.
- Preserve movie identity and movie playback behavior. If a movie is already playable, Play should continue directly to `playback_start`; do not introduce a redundant source search.
- Keep user-visible errors mapped to existing safe error handling. Never render magnet credentials/tokens, backend paths, or raw backend errors.

**Acceptance**
- No Play path chooses a candidate implicitly.
- A confirmed movie candidate starts acquisition only once for that movie ID and exact selected source.
- Existing available-movie playback and playback verification gates remain unchanged.

### A2. Add an episode identity for wanted catalog series without inventing a provider

**Likely files**
- `crates/app-core/src/domain/media.rs`
- `crates/app-core/src/ports/library.rs`
- `crates/app-core/src/application/library.rs`
- `crates/core/src/routes.rs`
- `crates/persistence/src/sqlite/library_repo.rs`
- `apps/desktop/src-tauri/src/commands/renderer.rs` and command registry, if host forwarding is needed for the new route
- `apps/desktop/src/services/api.ts`
- `apps/desktop/src/services/types.ts`
- `apps/desktop/src/pages/Details/MediaDetailsPage.tsx` and its tests

**Work**
- Add a narrow, validated operation to select/create a wanted episode under an existing series identity. Inputs must identify the parent series and positive season/episode numbers; any optional display title is bounded and treated as display data only.
- The backend must verify that the parent exists and is a series, reject invalid or out-of-range identity fields, and be idempotent for the same `(series_id, season_number, episode_number)` so repeated UI requests do not create duplicate logical episodes.
- Keep generated/stored IDs internal to the application and return the resulting safe `EpisodeSummary`/identity. Do not accept an arbitrary filesystem path or media kind from the renderer. Use a transaction and a durable uniqueness strategy that is compatible with existing episode rows; inspect current data and migration conventions before choosing the uniqueness mechanism. Do not delete or rewrite existing media rows to force uniqueness.
- Add the smallest useful episode selector to the series detail flow. Reuse locally indexed episode summaries when present; for a wanted series without local episodes, allow the operator to identify a specific episode by season/episode number. Do not add a new catalog provider or claim that catalog episode titles are available when they are not.
- Keep series wanted identity distinct from episode wanted identity. A series row alone must never be passed to episode acquisition.
- Expose the selected episode identity in the detail/acquisition flow without leaking backend paths.

**Acceptance**
- A series must exist before a wanted episode can be created.
- Invalid parent kind, missing parent, non-positive season/episode, and malformed title/IDs are rejected at the backend trust boundary.
- Repeating the same episode selection resolves to the same logical episode identity.
- Existing local episode rows remain readable and unchanged.

### A3. Search using selected episode identity and require explicit candidate confirmation

**Likely files**
- `apps/desktop/src-tauri/src/commands/renderer.rs`
- `apps/desktop/src-tauri/src/discovery.rs`
- `apps/desktop/src/pages/Details/MediaDetailsPage.tsx`
- `apps/desktop/src/services/api.ts`
- `apps/desktop/src/services/types.ts`
- `apps/desktop/src/pages/Details/MediaDetailsPage.test.tsx`
- Discovery and command contract tests

**Work**
- Preserve the configured Prowlarr JSON/Torznab fallback and its fixed, sanitized error mapping. Continue taking source configuration only from the operator-configured settings path.
- For an episode, build the query from series title/year plus season and episode identity (`SxxExx` and any available episode title). The episode ID—not the parent series ID—must be sent as the acquisition target. Keep movie query behavior unchanged.
- Validate query components and lengths at both renderer-command and backend boundaries. Do not add raw provider errors, credentials, filesystem paths, or unrestricted provider responses to renderer DTOs.
- Render the shortlist as candidates. The source-confirmation action must submit only the exact selected result through the existing explicit `source_set` operation. Remove the Play behavior that re-searches and silently selects the first result.
- Separate “search/choose source” from “play existing verified media.” After acquisition, retain the existing polling/download status path; only navigate to playback for the same episode ID when that item becomes playable.
- Preserve safe handling of a cancelled/failed acquisition and do not change cleanup or download deletion semantics.

**Acceptance**
- Movie search remains movie-based.
- Episode search includes the selected series and episode identifiers and acquisition receives the episode ID.
- No search result triggers acquisition without an operator Confirm action.
- No unconfirmed source is persisted or downloaded.
- No episode is played by substituting its series ID.

### A4. Prove episode-bound acquisition through persistence and playback

**Likely files**
- `crates/core/src/acquisition.rs`
- `crates/core/src/routes.rs` tests
- `crates/persistence/src/sqlite/library_repo.rs` tests
- `crates/persistence/migrations/` only if A2's compatibility-safe uniqueness needs a migration
- `apps/desktop/src/pages/Player/PlayerPage.test.tsx`

**Work**
- Add repository/application tests that create a series and episode, set a source for the episode, and verify acquisition rows/file mappings carry the episode ID (not the series ID).
- Add route/contract tests for invalid IDs and wrong parent kind.
- Add playback tests showing that `playback_start` resolves the exact episode ID and continues to reject missing/unverified media via the existing probe and Defender gates.
- If a schema migration is needed, it must be additive, preserve all existing rows and file mappings, and include a test against a pre-migration database fixture. No source/download row cleanup is in scope.

**Acceptance**
- The same episode ID is observable across wanted-episode selection, source confirmation, acquisition status, and playback request.
- Existing movie and locally indexed episode playback tests pass.
- Probe and Defender rejection tests remain passing.

## Track B — Host-owned, serialized, on-demand backend recovery

### B1. Define the host lifecycle seam and preserve bounded supervisor behavior

**Likely files**
- `apps/desktop/src-tauri/src/supervisor.rs`
- `apps/desktop/src-tauri/src/wsl.rs`
- `apps/desktop/src-tauri/src/supervisor` unit tests

**Work**
- Introduce the narrowest injectable lifecycle/transport seam needed to test readiness, start, wait, and failure handling without invoking WSL, Docker, or a real socket. Keep the existing concrete WSL implementation as production adapter.
- Keep existing operation time bounds (`START_TIMEOUT`, `READY_TIMEOUT`, poll interval) and user-safe/redacted error mapping. No unbounded polling or retry loops.
- Make the readiness distinction explicit: a listening loopback port is not sufficient if the authenticated backend `/readyz` contract is available. Use the existing signed host command machinery or a shared internal client; never expose or duplicate the install token in renderer state.
- Ensure concurrent recovery requests serialize through one host-owned lock/state. A waiting caller should observe the result of the in-flight readiness attempt rather than start another compose operation.

**Acceptance**
- Supervisor behavior is unit-testable offline with deterministic fake results and a fake clock/sleeper where required.
- Repeated/concurrent callers cannot start multiple workspaces simultaneously.
- Failures map to fixed safe errors and never include install tokens or unredacted secret-like output.

### B2. Wire the on-demand recovery gate at the Tauri host boundary

**Likely files**
- `apps/desktop/src-tauri/src/lib.rs`
- `apps/desktop/src-tauri/src/commands/mod.rs`
- `apps/desktop/src-tauri/src/commands/renderer.rs`
- `apps/desktop/src-tauri/src/supervisor.rs`
- Tauri host command tests / command transport tests

**Work**
- Construct and manage supervisor/recovery state in the Tauri host using the repository's existing runtime/layout configuration; do not invent a new installation location or host fallback. Resolve the distro and compose path through the established configuration/layout contract.
- Place a read-only readiness check before forwarding a requested backend command. If unavailable, call the serialized bounded supervisor recovery path, wait for readiness, then forward the original command once. Do not retry a mutating request after it has been sent: ambiguous transport failures must not duplicate `source_set`, download, playback, or settings mutations.
- Keep recovery on demand: do not run it from Tauri setup/startup/window creation or run a background daemon/poller. App launch with backend stopped must not call `wsl.exe`, `docker`, or compose.
- Preserve named Tauri commands and signed loopback requests. Keep `127.0.0.1` binding. Do not add a generic renderer passthrough or expose container-management commands to the renderer.
- Use `compose stop` for ordinary shutdown if lifecycle shutdown is part of existing host ownership. Do not call `compose down`, remove volumes, clear databases, or delete downloaded/source media.
- Return stable, user-safe unavailable/starting/failure results to the renderer; raw WSL/Docker/compose output, distro paths, credentials, and tokens stay host-side.

**Acceptance**
- A backend command while already ready forwards without starting/recreating the workspace.
- A backend command while stopped triggers at most one bounded recovery, then forwards once after authenticated readiness.
- A failed or timed-out recovery returns a safe error, with no command forwarded before readiness.
- No startup autostart, host backend fallback, non-loopback listener, or container teardown is introduced.

### B3. Add offline regression tests and boundary checks

**Likely files**
- `apps/desktop/src-tauri/src/supervisor.rs` tests
- `apps/desktop/src-tauri/src/commands/renderer.rs` tests
- `apps/desktop/src-tauri/src/lib.rs` tests or a small host-state test module
- `apps/desktop/src/services/transport.test.ts` only if renderer-visible error mapping changes

**Required cases**
- Backend ready: no recovery call; original named command forwarded once.
- Backend stopped: one serialized start/wait/readiness sequence; original request forwarded once.
- Concurrent commands: one in-flight recovery, no duplicate compose starts.
- Engine absent, start failure, readiness timeout, and malformed/failed health response: safe failure, no request forwarded prematurely.
- A transport failure after forwarding a mutating command does not cause an automatic second submission.
- App initialization alone does not invoke recovery.
- Secret-like output and paths do not appear in serializable renderer errors/log assertions.
- Existing command signing/parity tests remain green.

**Acceptance**
- Lifecycle and recovery tests run without installed WSL/Docker and without external network.
- Test seams do not alter production timeouts, loopback binding, token handling, or named-command contracts.

## Integration sequence and review boundaries

1. Capture baseline status and run the focused frontend and Rust test suites before edits.
2. Implement Track A with failing tests first; review episode identity and source-confirmation changes as one isolated review boundary. Keep movie behavior tests explicit.
3. Implement Track B as its own review boundary after or alongside Track A only if the worktree and reviewers can keep the diffs independent. Do not fold lifecycle code into acquisition/domain types.
4. Run focused checks after each track, then run the broader required verification matrix below.
5. Review the full diff against ADR-0005, ADR-0024, `Development.md`, and this plan. Stop if runtime/layout requirements are ambiguous rather than adding a fallback.
6. Update `progress.md` and the relevant roadmap status only after implementation evidence exists. Do not close P1-08 or release checkpoints based solely on offline tests.

## Verification commands

Run from the repository root; use the repository's pinned package manager and Rust toolchain. If the exact package-manager command differs from current scripts/lockfile, inspect first and record the actual command.

- Frontend focused: `npm --prefix apps/desktop test -- src/pages/Details/MediaDetailsPage.test.tsx src/pages/Player/PlayerPage.test.tsx`
- Frontend suite: `npm --prefix apps/desktop test`
- Frontend types/lint: `npm --prefix apps/desktop run typecheck` and `npm --prefix apps/desktop run lint`
- Rust workspace: `cargo test --workspace`
- Host tests: `cargo test --manifest-path apps/desktop/src-tauri/Cargo.toml`
- Formatting: `cargo fmt --all -- --check`; run the repository's configured frontend formatter/check if present.
- Build check: `cargo check --workspace` and the repository's documented desktop build/typecheck command, without invoking WSL/Docker or installing host features.
- Diff review: `git diff --check`, inspect changed files, and confirm no credentials, personal paths, live endpoint results, or generated artifacts were added.

Do not claim a command passed unless it was run and its observed exit code was successful. If workspace tests are blocked by missing local prerequisites, report NOT RUN and the exact blocker rather than installing dependencies.

## Overall acceptance criteria

- The operator explicitly chooses each source; no auto-first-result acquisition path remains.
- Movie behavior remains compatible and does not require episode selection.
- TV/anime acquisition is episode-granular from selected identity through source, download, verification, and playback.
- Wanted episodes can be represented under a valid series without a new catalog/source provider and without mutating or deleting existing media.
- Playback continues to enforce the current probe and Defender gates.
- Backend recovery is host-owned, serialized, bounded, on demand, and testable without live WSL/Docker.
- The Docker-managed backend boundary, signed named commands, loopback-only policy, and user-safe errors are preserved.
- Source selection and lifecycle recovery remain separate commits/review tracks.
- No live search/acquisition, runtime installation, host configuration changes, or release-readiness claim is made as part of offline implementation.

## Open review questions (resolve before implementation approval)

1. Is manual season/episode-number selection for wanted series the accepted minimal UI when catalog episode metadata is unavailable, or should the task be held until an already-approved catalog source can provide episode labels? No new provider should be added implicitly.
2. What is the canonical installed distro/compose-path resolution contract for constructing `Supervisor` in the Tauri host? Confirm from existing install/runtime code before implementation; do not infer paths or create fallback behavior.
3. If existing episode rows contain duplicate `(series_id, season_number, episode_number)` identities, choose a migration/constraint strategy that preserves all rows and does not delete or silently remap them.

## Stop conditions

- Stop before implementation unless this plan is approved.
- Stop if the proposed episode selector requires an unapproved catalog provider, source list, credential, or data-sharing behavior.
- Stop if safe recovery would require WSL/Docker configuration, host feature enablement, administrator access, non-loopback networking, or a host-side backend fallback.
- Stop on any implementation that weakens source confirmation, probe/Defender playback gates, or no-data-loss guarantees.
