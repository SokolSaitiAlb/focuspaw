# FocusPaw — React Native / Expo Migration Plan

**Status:** Architecture and MIGRATION-01 approved by owner on 2026-12-27; implementation not started. Next phase: M01 Toolchain Validation.  
**Decision baseline:** React Native + Expo + TypeScript for Android/iOS; Tauri + React + TypeScript for Linux; Supabase backend; SQLite local-first persistence.

## 1. Migration objective

Replace the initial Kotlin Multiplatform / Compose proposal with a TypeScript monorepo while preserving the product requirements in PRODUCT_FEATURES.md. This is an architecture transition, not a claim that application code exists.

## 2. Target stack

| Area | Target |
|---|---|
| Monorepo | pnpm workspaces |
| Shared language | TypeScript strict |
| Mobile | React Native + Expo |
| Mobile routing | Expo Router |
| Mobile animation | React Native Reanimated |
| Linux desktop | Tauri 2 + React |
| Desktop UI | React + TypeScript |
| Shared state | Zustand (UI/application state only) |
| Validation | Zod |
| Local mobile storage | expo-sqlite |
| Local desktop storage | SQLite behind a Tauri storage adapter |
| Backend | Supabase |
| Authentication | Supabase Auth, optional |
| Server-side rules | PostgreSQL functions / Edge Functions where justified |
| Localization | i18next |
| Unit/integration tests | Vitest for shared packages; Jest/RNTL where needed |
| Mobile E2E | Maestro |
| Desktop E2E | Playwright plus Tauri smoke tests |
| CI | GitHub Actions |

Versions must be validated and pinned together at implementation time. Do not copy unverified version numbers into the project.

## 3. Monorepo layout

    focuspaw/
    ├── apps/
    │   ├── mobile/                 # Expo Android + iOS
    │   └── desktop/                # Tauri + React Linux
    ├── packages/
    │   ├── domain/                 # Pure TypeScript entities and rules
    │   ├── timer-engine/           # Clock-driven timer state machine
    │   ├── gamification/           # XP, coins, levels, streaks, rewards
    │   ├── companions/             # Companion catalogue and unlock rules
    │   ├── statistics/             # Derived summaries and heatmap
    │   ├── contracts/               # Shared types and schemas
    │   ├── application/            # Use cases and ports
    │   ├── sync-engine/             # Outbox, retries, reconciliation
    │   ├── design-tokens/           # Semantic cross-platform tokens
    │   └── localization/            # Translation resources and setup
    ├── supabase/
    │   ├── migrations/
    │   ├── functions/
    │   ├── tests/
    │   └── config.toml
    ├── docs/
    ├── tests/
    ├── package.json
    ├── pnpm-workspace.yaml
    └── tsconfig.base.json

Shared domain packages must not import React, React Native, Expo, Tauri or Supabase SDKs. Depend on interfaces/ports; platform apps provide adapters. Do not force identical UI components where platform interaction patterns differ.

## 4. Architecture boundaries

- Domain: deterministic timer, session, reward, streak and statistics rules.
- Application: use cases, validation, orchestration and repository interfaces.
- Infrastructure: SQLite, Supabase, notifications, audio, lifecycle and filesystem adapters.
- Presentation: platform-specific screens, navigation and animation.
- Sync: durable outbox, retries, idempotency, conflict policy and reconciliation.

Timer correctness must not depend on React renders, animation frames or setInterval tick counts. Use injected clock interfaces and persisted state.

## 5. Migration phases

### M00 — Decision and source audit
**Status: OWNER APPROVED (2026-12-27).** Confirm repository identity and product scope; inventory existing documents and any later source/assets; confirm ownership/license provenance for reused material; record ADRs and resolve open product rules. MD-11 offline reward/Supabase reconciliation policy is approved. Asset rights remain independently unverified.

### M01 — Toolchain validation
**Status: NEXT — NOT STARTED.** Validate Node.js, pnpm, Expo SDK, React Native, TypeScript, Android toolchain and iOS build requirements. Validate Tauri 2, Rust toolchain and Linux system dependencies on CachyOS. Create no production code until the matrix is reproducible.

### M02 — Monorepo foundation
Establish workspace, lint, formatting, typecheck and CI. Add empty app shells only after toolchain validation. Add architecture dependency rules.

### M03 — Shared domain and timer engine
Implement state machine, injected clock and recovery policy. Add deterministic tests for pause/resume, suspend, reboot, clock changes and duplicate events.

### M04 — Local persistence and offline workflows
Define versioned SQLite schemas. Add transactional repositories and durable outbox. Verify local-only use without network or account.

### M05 — Mobile experience
Implement onboarding, timer, breaks, settings and local notifications. Add accessibility, reduced motion and keep-awake adapters.

### M06 — Companions and gamification
Add 11 companion catalogue entries using licensed/original assets. Implement versioned XP/coin/level rules, daily rewards, streaks and shields. Add idempotency tests.

### M07 — Statistics and localization
Implement session history, summaries and heatmap. Add localization pipeline and translation QA.

### M08 — Supabase backend
Add schema migrations, RLS, optional authentication and server-authoritative reward operations. Implement sync only after local data contracts are stable.

### M09 — Linux desktop
Integrate Tauri shell, desktop UI, SQLite adapter, notifications and packaging. Verify shared domain parity with mobile.

### M10 — Cross-platform QA
Test offline, reconnect, conflicts, data export/delete, timer lifecycle and RLS. Run Android/iOS/Linux acceptance matrices.

### M11 — Release readiness
Reproducible builds, signing handled outside source control, privacy documentation, license inventory and release approval.

## 6. Migration safety

- Keep main unchanged while architecture is reviewed.
- Use a dedicated migration branch and pull request.
- Do not delete old documentation until replacement is reviewed.
- No destructive database migration without backup, migration test and rollback plan.
- No credentials in Git.
- No production Supabase project or deployment as part of documentation work.
- No public release without explicit owner approval.

## 7. Definition of ready for implementation

- Platform toolchains validated on the actual development machine.
- Feature rules and acceptance criteria approved.
- SQLite schema and migration policy reviewed.
- Supabase data classification, RLS and optional-auth policy approved.
- Asset provenance documented.
- CI plan and repository protections understood.
