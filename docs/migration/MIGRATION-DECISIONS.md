# Migration Decisions — FocusBuddy to FocusPaw

**Status:** Proposed decisions for owner review  
**Decision scope:** Migration architecture; no implementation authorization

## MD-01 — Preserve behavior, not the application wholesale

**Status:** PROPOSED

Do not copy/paste the FocusBuddy application. Preserve verified product behavior and business rules, rebuild critical components, and reuse source code/assets only after technical and licensing review.

**Rationale:** Timer correctness, data integrity, platform differences and asset rights require independent treatment.

## MD-02 — Platform split

**Status:** PROPOSED

- Android/iOS: React Native + Expo + TypeScript.
- Linux desktop: Tauri 2 + React + TypeScript.
- Share framework-independent TypeScript domain/application packages, not native UI implementations.

**Rationale:** Expo is the mobile runtime; Linux desktop requires a separate application runtime.

## MD-03 — Local-first persistence

**Status:** PROPOSED

Use SQLite as the local operational store with versioned schema migrations and transactional repositories. Supabase remains optional for users who enable account-based backup/sync.

**Rationale:** Core focus workflows must remain usable without a network or account.

## MD-04 — Rebuild timer engine

**Status:** PROPOSED

Implement a deterministic timer state machine using injected clock abstractions, persisted transition metadata, explicit recovery rules and idempotent completion events. UI intervals are presentation only.

**Rationale:** The source recovery path and completion handling are not sufficiently proven for cross-platform reliability.

## MD-05 — Reward ledger

**Status:** PROPOSED

Represent XP/coin changes as append-only transactions with unique idempotency keys and versioned reward rules. Progression snapshots are derived or reconciled from canonical events.

**Rationale:** Mutable balances alone cannot prevent or explain duplicate grants and corrections.

## MD-06 — Supabase security and sync

**Status:** PROPOSED

Use optional Supabase Auth, PostgreSQL RLS and server-validated operations. Implement durable outbox/retry/reconciliation only after local schema and domain contracts are stable. Never expose service-role credentials in clients.

**Rationale:** Cloud sync must not compromise local-first use or allow clients to arbitrarily mutate rewards.

## MD-07 — Asset rights gate

**Status:** REQUIRED GATE

No source artwork, animation, audio or fonts may be imported without per-file provenance and license clearance.

**Rationale:** Repository-level source licensing does not establish rights to every bundled asset.

## MD-08 — User data import gate

**Status:** REQUIRED GATE

No real user data is accessed or imported without explicit consent, a supported export/backup format, validation, preview, backup and transactional rollback.

**Rationale:** The static audit did not inspect installed user data; source data is not necessarily recoverable or consistent across versions.

## MD-09 — Security and dependency evidence

**Status:** REQUIRED GATE

Run current lockfile-based dependency vulnerability scans, license checks and secret scanning before approving dependencies or release workflows.

**Rationale:** Static package inspection does not establish a secure dependency state.

## MD-10 — Implementation authorization

**Status:** OWNER APPROVED — TOOLCHAIN / READINESS GATES PENDING

The owner explicitly approved MIGRATION-01 on 2026-12-27 and authorized proceeding. This satisfies the owner-approval prerequisite. Application implementation remains blocked until M01 validates the actual development-machine toolchain and the remaining implementation-readiness requirements in `docs/MIGRATION_PLAN.md` are evidenced. Approval does not authorize asset import, real-user-data import, production Supabase provisioning, merge or public release.

## Follow-up ADRs

After MIGRATION-01 approval, create separate ADRs for:
- Monorepo/package boundaries and toolchain versions.
- Timer state machine and recovery semantics.
- SQLite schema and migration strategy.
- Reward ruleset and immutable ledger.
- Supabase data model, RLS and sync protocol.
- Asset policy and original artwork pipeline.
- Linux desktop packaging and native adapters.
- CI/CD, security scanning and release permissions.



## MD-11 — Offline rewards and Supabase reconciliation

**Status:** APPROVED BY PROJECT OWNER — 2026-12-27  
**Scope:** Domain policy for a future implementation; no backend or client code is authorized by this decision.

### Policy

1. **Local-first award:** A valid focus completion awards progression immediately on the device. A network request, Supabase account or remote acknowledgement must never be required to complete a focus session or use locally earned progression.
2. **Append-only reward events:** The client records each award as a durable local event with a globally unique `event_id`, stable `user_id` or installation-scoped owner identifier, `device_id`, event type, source session ID, occurred-at timestamp, ruleset version, input facts and calculated deltas. Events are immutable; corrections are compensating events, not edits to old rows.
3. **Deterministic local processing:** The event and resulting local balance/progression update are committed in one SQLite transaction. A source session can produce at most one completion reward event. The timer's completion event must itself be idempotent.
4. **Outbox synchronization:** When the user opts into Supabase sync, pending events are uploaded through a durable outbox with retry/backoff. Each upload uses `event_id` as an idempotency key protected by a server-side unique constraint. Repeated upload must not create a second reward.
5. **Server reconciliation:** Supabase stores the event and reconciliation result; server-side code validates schema, owner authorization, allowed event type, source-session linkage, ruleset version and deterministic arithmetic. It recomputes the expected reward from the submitted facts rather than trusting client-supplied balances or deltas. It must reject or quarantine malformed, duplicate-conflicting, unsupported-ruleset or impossible transition sequences.
6. **Trust boundary:** Offline focus completion is locally attested, not cryptographic proof that a person actually focused. The app must not claim anti-cheat certainty. Until stronger verification exists, offline-earned progression is suitable for personal/local use; it must not be used as proof for public leaderboards, cash-equivalent value, trading or competitive rewards.
7. **Conflict handling:** Never resolve conflicts by last-write-wins on XP/coin balances. Merge immutable events by ID, replay valid events in deterministic order under the applicable ruleset, and expose reconciliation conflicts for review. A server rejection must not silently erase the user's local history or trigger an automatic destructive balance rollback. Preserve the rejected event and reason; define any user-facing remediation in a separate ADR.
8. **Ruleset evolution:** Every reward event records a ruleset version. Server validation must retain the applicable historical ruleset or an explicit migration/replay adapter. Do not retroactively apply new reward values to old events without a versioned migration decision.
9. **Optional cloud:** Supabase is a backup/sync service, not the operational source of truth for the local timer. Sync opt-in and account deletion/export semantics must be defined before enabling production sync. Service-role credentials remain server-side only.

### Proposed event envelope

This is a conceptual contract, not a finalized SQL schema:

| Field | Purpose |
|---|---|
| `event_id` | UUID/ULID idempotency key |
| `session_id` | Unique completed work-session identity |
| `user_id` / owner scope | Authenticated account or explicit local-only owner scope |
| `device_id` | Origin device identifier |
| `event_type` | For example `focus_session_completed`, `achievement_unlocked`, `shop_purchase`, `opening_balance_import` |
| `occurred_at` | UTC instant; local date/timezone facts separately retained where a daily rule depends on them |
| `ruleset_version` | Exact deterministic rules version |
| `facts` | Duration, streak snapshot/rule inputs, boost state and other inputs needed for replay |
| `calculated_delta` | Client preview only; server recomputes and compares |
| `sync_state` | Pending, accepted, rejected or needs-review; transport metadata is not a reward fact |

### Consequences and explicit limits

- This model prevents duplicate processing and balance overwrites; it does not prove the integrity of an offline timer or prevent a modified client from fabricating plausible events.
- Server validation and idempotency are mandatory for cross-device sync, but a server cannot independently verify the physical act of focusing.
- A future anti-cheat/competitive mode would require a different online-authoritative product policy and must not silently change the local-first contract.
- Rules for account linking, multi-device event ordering, timezone changes, conflict UX, deletion and retention require separate ADRs before implementation.

### Acceptance criteria for owner review

- [x] Owner accepts local immediate awards with offline attestation limits.
- [x] Owner accepts append-only events and no last-write-wins balance merge.
- [x] Owner accepts server-side idempotency and deterministic replay for synced events.
- [x] Owner accepts that no offline anti-cheat guarantee is claimed.
- [x] Owner accepts that Supabase remains optional and cannot block core timer/progression.

**Owner decision record:** The project owner explicitly approved MD-11 and authorized proceeding on 2026-12-27. This approves the domain policy only; it does not approve a final SQL schema, RLS implementation, production deployment, or user-data migration.

## MD-12 — Evidence-first owner review gate

**Status:** REQUIRED PROCESS

MIGRATION-01 follows `AUDIT → CORRECTIONS REQUIRED → OWNER REVIEW → APPROVAL`. Documentation evidence may be corrected on the migration branch, but only the owner may move the audit to APPROVAL. A clean PR diff, passing future CI, or completion of documentation corrections is not implicit approval. Implementation remains blocked until explicit owner approval.
