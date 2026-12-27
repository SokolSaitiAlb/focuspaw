# MIGRATION-01 — FocusBuddy Source Audit

**Status:** DRAFT — awaiting owner approval  
**Audit date:** 2026-12-27  
**Target repository:** [SokolSaitiAlb/focuspaw](https://github.com/SokolSaitiAlb/focuspaw)  
**Working branch:** `migration/react-native-expo-supabase`  
**Reference source:** [toprakpt1/Focusbuddy](https://github.com/toprakpt1/Focusbuddy)  
**Source baseline:** `3d6cc6202f755c453aa1facd72d6d374717ab425` (2026-12-21, version 1.0.2)  
**Scope:** Static source and repository inspection; no implementation.

## 1. Executive decision

FocusPaw will **not** be produced by copying the FocusBuddy application wholesale. The intended approach is to preserve verified product behavior, rebuild correctness-critical and platform-specific components, and reuse only code or assets whose technical compatibility and licensing/provenance have been independently cleared.

This report is a migration decision input, not an authorization to implement, import assets, provision infrastructure, migrate live user data, or release software.

## 2. Evidence labels

- **VERIFIED STATIC** — directly observed in repository metadata, source, tests, configuration or file inventory at the stated source commit.
- **PARTIAL** — evidence exists, but coverage or correctness is incomplete.
- **PLANNED** — described as intended behavior, not demonstrated as implemented.
- **NOT FOUND** — not found within the inspected repository scope; this is not proof that it exists nowhere.
- **NOT RUN** — a runtime, device, security or other execution check was not performed.

## 3. Main findings

| Area | Finding | Status |
|---|---|---|
| Source identity | FocusBuddy, `toprakpt1/Focusbuddy`, baseline commit above | VERIFIED STATIC |
| App stack | Expo SDK 54, React Native 0.81.5, TypeScript | VERIFIED STATIC |
| Product behavior | Focus timer, breaks, progression, companions, rewards, streaks, achievements, settings and statistics exist in source | VERIFIED STATIC / PARTIAL |
| Companion catalogue | 11 stable animal IDs found | VERIFIED STATIC |
| Localization | 20 JSON locale files; 249 keys each, structurally matching English | VERIFIED STATIC (structure only) |
| Persistence | Zustand + AsyncStorage JSON namespaces | VERIFIED STATIC |
| Individual session history | Daily aggregates exist; detailed per-session records were not found | NOT FOUND |
| Timer lifecycle | Timestamp-based timer and resume synchronization exist; edge cases require device validation | PARTIAL |
| Supabase | No Supabase project/configuration/schema or sync implementation found | NOT FOUND |
| SQLite | No SQLite schema/repository implementation found | NOT FOUND |
| Linux desktop | No Tauri/Linux desktop application found | NOT FOUND |
| CI | One manual release workflow found; comprehensive CI/security workflows absent | PARTIAL |
| Asset rights | Source repository license does not establish per-asset rights | NOT VERIFIED |
| Runtime and security tests | Not executed as part of this static audit | NOT RUN |

## 4. Reuse versus rebuild

### Candidate references for functional behavior

- Companion catalogue and unlock behavior.
- Translation key structure and the 20 locale resource files.
- Theme definitions and visual tokens, after extracting and documenting their actual values.
- Onboarding and navigation flow patterns.
- Existing unit/integration/business-rule test cases, after assessing assertions and coverage.

These are reference candidates, not automatic approval to copy files or assets. Translation quality, accessibility, and visual behavior need separate review.

### Components to rebuild

1. Timer engine: deterministic state machine, clock abstraction, process-death/reboot recovery, explicit wall-clock policy and idempotent completion.
2. Persistence: versioned SQLite schema, transactional repositories and tested migrations.
3. Reward ledger: immutable transactions, versioned rulesets, atomic updates and duplicate-operation protection.
4. Supabase backend: optional authentication, RLS, server-validated reward operations and a durable sync protocol.
5. Linux desktop application: separate Tauri 2 + React + TypeScript runtime, sharing only platform-neutral packages.
6. CI/CD and security workflows: lint, format, typecheck, tests, platform builds, dependency auditing, secret scanning and controlled releases.

### Must be verified before reuse or release

- Provenance and license for every image, animation, sound and font.
- Timer lifecycle on real Android/iOS devices and Linux suspend/resume.
- Dependency vulnerabilities and license compatibility using current lockfiles.
- Whether existing installations contain real user data and which versions/formats are present.
- Every reward rule, threshold, cap, daily boundary, streak/shield rule and edge case.

## 5. Technical risks

### Timer correctness

The source timer uses wall-clock timestamps and interval-driven UI updates. The inspected recovery path does not demonstrate a complete, tested policy for all process termination and expiration cases. In particular, an expired timer recovered after the application was away may reach an idle/zero state without following the normal completion/reward path. Completion does not show a robust idempotency key that prevents duplicate rewards.

**Decision:** rebuild the timer engine around persisted state transitions and deterministic domain events. UI intervals must not be the source of truth.

### Data migration

The source persists several JSON namespaces, with inconsistent versioning/normalization across stores. Daily aggregated history cannot recreate session-level detail that was never stored.

**Decision:** define an opt-in, version-aware import from actual device exports/backups only after the data format and user consent are confirmed. Never infer missing session records.

### Assets and licensing

The source project declares GPL-3.0-or-later. This is relevant to source-code reuse but does not by itself establish the license or provenance of every bundled asset.

**Decision:** do not import companion artwork, animation, audio or fonts until each asset has a traceable source, creator, license and redistribution permission.

## 6. Engineering baseline and limitations

The source uses strict TypeScript, Expo/React Native and Zustand/i18next-related libraries. The inspected repository has 15 test files: 2 headless store/service journey tests labelled E2E, 4 integration tests and 9 unit tests. These are not evidence of full real-device E2E coverage.

A preliminary architecture-level dependency compatibility review was performed. **npm audit, OSV scanning, secret scanning, runtime builds and real-device tests were not run.** No vulnerability-free or production-ready claim is made.

## 7. Recommended target architecture

- Android/iOS: React Native + Expo + TypeScript.
- Linux: Tauri 2 + React + TypeScript.
- Shared: framework-independent TypeScript domain/application packages.
- Local operational store: SQLite with versioned migrations and transactional repositories.
- Cloud: optional Supabase Auth, PostgreSQL/RLS and synchronization.
- Local-first behavior: core timer and progression must not require sign-in or network.
- Repository governance: strict TypeScript, ESLint, Prettier, Conventional Commits, PR review, automated CI, dependency auditing, ADRs and security documentation.

## 8. Approval gates

MIGRATION-01 is ready for owner review when the seven documents in `docs/migration/` have been reviewed together. Implementation remains blocked until the owner explicitly approves MIGRATION-01 and the relevant toolchain/requirements gates are met.

Approval of this audit does not grant asset rights, authorize import of user data, authorize production Supabase provisioning, or authorize public release.

## 9. Audit limitations

This audit is a static inspection of the named public source repository at the pinned commit. It does not establish the state of users' installed copies, data stored on their devices, asset ownership, runtime correctness, security posture, translation quality, or current third-party vulnerability status. Those require separate evidence and, where applicable, user/device access and explicit consent.

## 10. Related documents

- [Feature inventory](SOURCE-FEATURE-INVENTORY.md)
- [Data inventory](SOURCE-DATA-INVENTORY.md)
- [Dependency compatibility](DEPENDENCY-COMPATIBILITY.md)
- [Asset license inventory](ASSET-LICENSE-INVENTORY.md)
- [Data migration strategy](DATA-MIGRATION-STRATEGY.md)
- [Migration decisions](MIGRATION-DECISIONS.md)


## 11. Corrections completed in this audit revision

The source evidence pass now includes:
- Exact source paths and line ranges for reward constants/formulas, progression, purchases, streaks, timer lifecycle, theme definitions, onboarding and navigation.
- A complete source-observed reward-rule inventory, including limits and explicitly unknown behavior.
- A mapped test inventory linking the 15 source test files to their actual assertions and coverage gaps.
- A concrete theme-token schema and representative values for all eight source theme IDs, plus shared spacing/radius scales.
- A step-by-step onboarding and navigation inventory.
- A proposed offline reward/Supabase reconciliation policy in `MIGRATION-DECISIONS.md`.

The detailed evidence is in [SOURCE-FEATURE-INVENTORY.md](SOURCE-FEATURE-INVENTORY.md), especially sections 8–12. The offline policy is MD-11 in [MIGRATION-DECISIONS.md](MIGRATION-DECISIONS.md).

## 12. Review state and remaining limitations

**Pre-approval state:** `AUDIT → CORRECTIONS REQUIRED → OWNER REVIEW → APPROVAL`.

The owner has now explicitly approved MIGRATION-01 and MD-11; see section 13. The audit remains static and pinned to the source commit above. No source tests were executed during the documentation update. Existing test assertions are mapped, not independently rerun. Real-device timer behavior, process-death recovery, iOS/Linux lifecycle, current dependency vulnerabilities, asset rights, translation quality, and installed-user data remain unverified. The source test suite does not establish exactly-once rewards under repeated completion or a complete offline/cloud reconciliation protocol.


## 13. Owner approval record

**Status:** APPROVED BY PROJECT OWNER  
**Approval scope:** MIGRATION-01 source audit and MD-11 offline rewards/Supabase reconciliation policy.  
**Decision:** The owner explicitly approved and authorized proceeding on 2026-12-27.

The owner accepts the audit baseline, its documented limitations, and the MD-11 policy: local-first immediate personal rewards, append-only uniquely identified reward events, transactional local processing, optional outbox-based Supabase sync, server-side idempotency and deterministic ruleset reconciliation, no last-write-wins balance merge, and no claim of offline anti-cheat guarantees.

**Gate transition:** `AUDIT → CORRECTIONS REQUIRED → OWNER REVIEW → APPROVAL` — APPROVAL granted.

**Next phase:** M01 — Toolchain Validation. Application implementation remains gated until the actual development-machine toolchain and the remaining implementation-readiness requirements in `docs/MIGRATION_PLAN.md` are verified. This owner approval does not grant asset rights, authorize user-data import, production Supabase provisioning, merge, or public release.
