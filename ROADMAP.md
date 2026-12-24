# FocusPaw Roadmap 🐾

**Status key:** `PLANNED` · `IN PROGRESS` · `DONE` · `BLOCKED`

All milestones below are planned. None should be interpreted as implemented until code, tests, and acceptance evidence exist.

## Product baseline

- [ ] **M00 — Product and architecture baseline** (`PLANNED`)
  - Confirm app identity, package ID, platform requirements, and ownership of creative assets.
  - Finalize timer behavior, session rules, reward economy, and privacy requirements.
  - Validate KMP / Compose Multiplatform / database compatibility on supported build environments.
  - Record architecture decisions (ADRs).

## Foundation and MVP

- [ ] **M01 — KMP project foundation** (`PLANNED`)
  - Establish shared Kotlin source sets and Android + Linux/JVM targets.
  - Add reproducible Gradle build, formatting, static analysis, and CI.
  - Verify clean builds on documented toolchains.

- [ ] **M02 — Domain model and persistence** (`PLANNED`)
  - Define session, settings, profile, companion, progression, and daily activity models.
  - Implement schema migrations and transactional repository operations.
  - Define backup/export behavior before shipping user data storage.

- [ ] **M03 — Reliable timer engine** (`PLANNED`)
  - Implement focus, short-break, and long-break state transitions.
  - Support start, pause, resume, completion, and cancellation.
  - Recover safely after process death, device restart, sleep, and clock changes.
  - Make completion and reward granting idempotent.
  - Add deterministic unit tests for timing edge cases.

- [ ] **M04 — Core experience and onboarding** (`PLANNED`)
  - Build onboarding and initial companion selection.
  - Build the main focus screen and timer controls.
  - Add the first visual theme and accessible states.
  - Add English localization as the initial language.

- [ ] **M05 — First usable Android + Linux MVP** (`PLANNED`)
  - Integrate platform notifications and keep-awake behavior where supported.
  - Verify offline operation and local persistence.
  - Complete a cross-platform manual test matrix.
  - Publish no release until owner approval and release checks pass.

## Progression and polish

- [ ] **M06 — Companion collection** (`PLANNED`)
  - Add the planned collection of 11 animal companions.
  - Add companion selection, unlock rules, and original licensed artwork/animations.
  - Document asset sources and licenses.

- [ ] **M07 — Gamification and daily loop** (`PLANNED`)
  - Add XP, levels, and coins for completed focus sessions.
  - Add daily bonus rewards and streak tracking.
  - Specify anti-duplication and local-data integrity behavior.
  - Define streak-shield rules before implementation.

- [ ] **M08 — Statistics** (`PLANNED`)
  - Add session history and daily/weekly summaries.
  - Add focus heatmap based on persisted completed sessions.
  - Ensure statistics reconcile with source session records.

- [ ] **M09 — Shop and themes** (`PLANNED`)
  - Add companion unlock/shop interface using earned in-app coins only.
  - Add Warm Pastel, Dark, and Paper themes.
  - Add reduced-motion and performance options.

- [ ] **M10 — Localization and accessibility** (`PLANNED`)
  - Expand from English toward the 20-language target.
  - Review translations, layouts, text scaling, contrast, and keyboard navigation.
  - Do not mark a language complete until reviewed.

## Release preparation and future platforms

- [ ] **M11 — Android release readiness** (`PLANNED`)
  - Privacy and permission review.
  - Dependency/license inventory and security review.
  - Signed build, reproducibility checks, release notes, and owner approval.

- [ ] **M12 — Linux distribution readiness** (`PLANNED`)
  - Validate Linux desktop behavior and packaging.
  - Evaluate AppImage, Flatpak, and distribution packages.
  - Document installation, update, and uninstall behavior.

- [ ] **M13 — iOS feasibility and port** (`DEFERRED`)
  - Reassess KMP/iOS support after Android and Linux MVP stability.
  - Identify platform-specific replacements for notifications, persistence, and background behavior.
  - Start only after a separate scope and release plan are approved.

## Definition of Done

A milestone is complete only when:

1. Its acceptance criteria are documented.
2. Relevant automated tests pass.
3. Platform-specific behavior is manually verified where automation is insufficient.
4. Privacy, accessibility, and license implications are reviewed.
5. Documentation reflects actual behavior.
6. The owner explicitly accepts the milestone.

## Scope guardrails

- No ads, trackers, analytics, mandatory accounts, or backend dependency for core functionality.
- No paid tiers, subscriptions, or paywalls are planned.
- No copied source code or creative assets without verified reuse rights.
- Do not claim cross-platform parity until each target has been tested.
- Do not publish a release or change project licensing without maintainer approval.
