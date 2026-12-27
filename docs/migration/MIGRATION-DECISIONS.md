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

**Status:** BLOCKED

Do not begin application implementation until the owner explicitly approves MIGRATION-01 and the relevant toolchain/requirements gates are satisfied. This documentation branch and PR do not constitute implementation approval.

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

