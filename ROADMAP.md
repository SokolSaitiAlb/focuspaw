# FocusPaw Roadmap 🐾

**Status key:** PLANNED · IN PROGRESS · DONE · BLOCKED

All milestones are planned. None should be interpreted as implemented until code, tests and acceptance evidence exist.

## Product and architecture

- [ ] **M00 — Product baseline and decisions** (PLANNED)
  - Approve product behavior, timer rules, reward economy and privacy boundaries.
  - Confirm app identity, package/bundle identifiers and asset ownership.
  - Record architecture decision records (ADRs).
  - Review PRODUCT_FEATURES.md and the migration specifications.

- [ ] **M01 — Toolchain and platform validation** (PLANNED)
  - Validate Node.js, pnpm, TypeScript, Expo, React Native and Android build toolchain.
  - Validate iOS build/signing requirements and available macOS build path.
  - Validate Tauri 2, Rust, WebView and Linux dependencies on CachyOS.
  - Verify current official compatibility matrices before pinning versions.

## Foundation and core experience

- [ ] **M02 — TypeScript monorepo foundation** (PLANNED)
  - Establish pnpm workspaces, shared TypeScript configuration and package boundaries.
  - Add lint, formatting, typecheck and GitHub Actions CI.
  - Create Expo mobile and Tauri desktop shells only after toolchain validation.

- [ ] **M03 — Shared domain and reliable timer engine** (PLANNED)
  - Implement focus, short-break and long-break state transitions.
  - Support start, pause, resume, skip, completion and cancellation.
  - Use injected clock and persisted recovery metadata.
  - Recover after process death, device restart, suspend and clock changes.
  - Make completion and reward operations idempotent.
  - Add deterministic unit and lifecycle tests.

- [ ] **M04 — Local persistence and offline-first operation** (PLANNED)
  - Define versioned SQLite schemas and migration policy.
  - Implement transactional repositories and durable sync outbox.
  - Verify timer, history and progression without account or network.
  - Define export, import, backup and restore behavior.

- [ ] **M05 — Android and iOS core experience** (PLANNED)
  - Build onboarding, focus timer, break flow and settings.
  - Add platform notifications, sound/haptics preferences and keep-awake adapters.
  - Validate lifecycle behavior and accessibility on both platforms.

## Product features

- [ ] **M06 — Companion collection** (PLANNED)
  - Add 11 original animal companions.
  - Add selection, unlock conditions and progression.
  - Record asset provenance and licenses; include reduced-motion fallbacks.

- [ ] **M07 — Gamification and daily loop** (PLANNED)
  - Add XP, levels and earned coins.
  - Add daily bonus, streak tracking and configurable streak shields.
  - Add earned-coin companion shop, with no real-money purchases.
  - Version reward rules and test anti-duplication/integrity.

- [ ] **M08 — Statistics and heatmap** (PLANNED)
  - Add session history and daily/weekly/monthly summaries.
  - Add focus heatmap derived from persisted session records.
  - Reconcile aggregates against source events.

- [ ] **M09 — Themes, localization and accessibility** (PLANNED)
  - Add Warm Pastel, Dark and Paper themes.
  - Build localization pipeline toward 20 languages.
  - Validate text scaling, contrast, keyboard navigation and reduced motion.
  - Do not mark a language complete until reviewed.

## Backend and desktop

- [ ] **M10 — Supabase backend and optional account** (PLANNED)
  - Design PostgreSQL schema, RLS policies and database migrations.
  - Implement optional authentication and explicit cloud-sync opt-in.
  - Add server-authoritative, idempotent reward operations.
  - Test sync retries, conflict resolution, export and account deletion.
  - Never ship service-role credentials in clients.

- [ ] **M11 — Linux desktop application** (PLANNED)
  - Build Tauri 2 + React desktop shell.
  - Integrate shared TypeScript domain packages and SQLite adapter.
  - Add desktop notifications, keyboard shortcuts and responsive layouts.
  - Validate Linux packaging and installation on CachyOS.

## Quality and release

- [ ] **M12 — Cross-platform QA and security** (PLANNED)
  - Run unit, integration and E2E test suites.
  - Validate Android, iOS and Linux feature parity.
  - Test offline/reconnect, timer recovery, sync conflicts and RLS isolation.
  - Complete privacy, dependency and asset-license audits.

- [ ] **M13 — Release readiness** (PLANNED)
  - Produce reproducible Android, iOS and Linux builds.
  - Complete platform permission/privacy documentation.
  - Verify signing and release artifacts without committing secrets.
  - Publish only after explicit owner approval.

## Definition of Done

A milestone is complete only when:
1. Acceptance criteria are documented.
2. Relevant automated tests pass.
3. Platform behavior is manually verified where automation is insufficient.
4. Privacy, accessibility and licensing implications are reviewed.
5. Documentation reflects actual behavior.
6. The owner accepts the milestone.

## Scope guardrails

- Core timer and local history must work without network access.
- Supabase account and cloud sync are optional; do not require sign-in for local use.
- No ads, trackers, behavioral analytics, paid tiers, subscriptions or paywalls.
- No copied source code or creative assets without verified reuse rights.
- Do not claim platform parity until each platform has been tested.
- Do not provision production services or publish releases without owner approval.
