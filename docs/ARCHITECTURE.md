# FocusPaw — Architecture

**Status:** Proposed target architecture; implementation has not started.

## 1. Product and platform boundaries

- Android and iOS: React Native + Expo + TypeScript.
- Linux desktop: Tauri 2 + React + TypeScript.
- Shared business logic: framework-independent TypeScript packages.
- Backend: Supabase for optional account, backup and synchronization.
- Local persistence: SQLite on every platform.
- Core timer, session history and local progression must work offline and without an account.

Expo is not a Linux desktop runtime. Linux is a separate Tauri application that reuses shared TypeScript domain/application packages.

See:
- [PRODUCT_FEATURES.md](PRODUCT_FEATURES.md)
- [PLATFORM_ARCHITECTURE.md](PLATFORM_ARCHITECTURE.md)
- [SUPABASE_ARCHITECTURE.md](SUPABASE_ARCHITECTURE.md)
- [MIGRATION_PLAN.md](MIGRATION_PLAN.md)

## 2. Proposed technology stack

| Concern | Target | Notes |
|---|---|---|
| Language | TypeScript strict | Shared contracts and domain |
| Workspace | pnpm workspaces | Monorepo |
| Mobile | React Native + Expo | Android and iOS |
| Mobile routing | Expo Router | Route-based navigation |
| Mobile animation | Reanimated | UI animation only |
| Linux desktop | Tauri 2 + React | Separate desktop shell |
| State | Zustand | UI/application state, not timer source of truth |
| Validation | Zod | Runtime boundary validation |
| Mobile persistence | expo-sqlite | Local operational database |
| Desktop persistence | SQLite via Tauri adapter | Isolated behind repository ports |
| Backend | Supabase | Optional cloud sync |
| Localization | i18next | Target 20 languages |
| Testing | Vitest, Jest/RNTL, Maestro, Playwright | Per-package/platform coverage |

Do not pin dependency versions until official compatibility and toolchains are validated.

## 3. Dependency boundaries

- Domain packages contain pure TypeScript rules and must not import UI frameworks or infrastructure SDKs.
- Application packages define use cases and ports/interfaces.
- Platform applications provide native, storage and lifecycle adapters.
- Supabase SDK belongs in infrastructure adapters, not the domain.
- React Native components and Tauri UI remain platform-specific where required.
- Shared code is not a requirement to force identical platform UI.

## 4. Timer correctness

The timer is a domain state machine, not a UI counter.

Required states:
- IDLE
- RUNNING
- PAUSED
- COMPLETED
- CANCELLED

Requirements:
1. Use an injectable clock abstraction.
2. Use monotonic time for elapsed calculations while a process is alive.
3. Persist UTC timestamps and recovery metadata for process death/reboot.
4. Define explicit policy for sleep/suspend, wall-clock changes and timezone changes.
5. Never infer completion solely from UI animation or interval tick count.
6. Commit completion and local reward events transactionally and idempotently.
7. Test pause/resume, cancellation, invalid durations, app termination and clock discontinuities.
8. Treat notifications and background execution as platform capabilities; do not promise continuous JavaScript execution in the background.

## 5. Local-first data flow

1. User action enters a platform presentation layer.
2. Application use case validates the command.
3. Domain engine calculates the state transition.
4. Local SQLite repository commits the state and outbox event atomically.
5. UI observes local state.
6. If cloud sync is enabled and network is available, sync worker uploads the operation.
7. Server validates ownership/idempotency and returns canonical acknowledgement.
8. Client reconciles the response transactionally.

## 6. Product domains

- Timer and session lifecycle.
- Companion catalogue and unlock progression (11 planned companions).
- XP, levels, earned coins and reward ledger.
- Daily rewards, streaks and shields.
- Session history, statistics and heatmap.
- Themes, localization and accessibility.
- Optional account, cloud backup and synchronization.

Reward formulas, shield policy, day-boundary rules and unlock costs remain product decisions until approved and versioned.

## 7. Security and privacy

- Supabase Auth is optional.
- RLS is mandatory for user-owned cloud tables.
- Client apps must never contain service-role keys or database credentials.
- Reward balances must be derived from server-validated idempotent ledger operations when cloud sync is active.
- Data export and account/data deletion must be specified.
- No advertising, tracking or behavioral analytics SDKs are planned.

## 8. Open decisions

- Application/package/bundle identifiers.
- Minimum supported OS versions.
- Exact notification and keep-awake implementations per platform.
- Anonymous account versus local guest profile.
- Cloud sync opt-in and data retention policy.
- Reward formulas, streak boundary and shield rules.
- SQLite migration and restore conflict policy.
- Linux package formats and signing/distribution.
- Asset provenance and licenses.

Record approved decisions as ADRs before implementation.
