# FocusPaw — Product Feature Specification

**Status:** Proposed baseline for owner review  
**Product stage:** Planning / pre-alpha  
**Scope:** Android, iOS and Linux desktop  
**Principles:** Offline-first, privacy-preserving, free/open-source, no ads or trackers.

This document defines intended behavior. A feature is not implemented until code, tests and acceptance evidence exist.

## 1. Timer and focus sessions

Session types: focus, short break, long break and configurable custom session.

Initial presets: 25, 45 and 60 minutes, plus custom duration. Presets are defaults, not restrictions. Durations, break lengths, long-break interval and automatic transitions must be configurable.

Controls: start, pause, resume, complete, skip and cancel.

Required behavior:
- Explicit states: IDLE, RUNNING, PAUSED, COMPLETED and CANCELLED.
- Session completion is a domain event, never inferred from animation completion.
- Persist state before acknowledging important transitions.
- Recover safely after process termination, device restart and desktop suspend.
- Define behavior for wall-clock changes and timezone changes.
- Prevent duplicate completion and duplicate rewards using stable session/event IDs.
- Support platform notifications and keep-screen-awake where available.
- Sound, haptics and notification preferences are independently configurable.

Reliability:
Use an injectable clock abstraction. Use a monotonic clock for elapsed-time calculations while a process is alive; persist UTC timestamps and recovery metadata for process-death/reboot recovery. UI intervals are display refresh only and must not be the source of truth.

## 2. Companion collection

- Planned collection: 11 original animal companions.
- Companion catalogue with stable IDs and metadata.
- Select an active companion.
- Unlock conditions and progression.
- Optional companion cosmetics only if separately specified.
- Animation states must not control domain progression.
- Reduced-motion mode and static fallback artwork.
- Artwork, animation, sound and font provenance/licenses must be documented.

Do not copy Focusbuddy assets or code unless explicit license and provenance permit reuse.

## 3. Gamification

### XP and levels
- Award XP only for eligible completed focus sessions.
- Level thresholds are defined in a versioned reward ruleset.
- Partial, cancelled or duplicate sessions do not grant completion rewards unless an explicit rule says otherwise.

### Coins and shop
- Coins are earned in-app rewards, not purchased currency.
- Every balance change has an immutable transaction record.
- Shop purchases/unlocks are transactional and idempotent.
- No paid tiers, subscriptions, paywalls or real-money purchases.

### Streaks and shields
- Daily streak calculation uses a documented user-local day boundary and timezone policy.
- Travel/timezone changes must not create accidental duplicate days.
- Shield rules, inventory, consumption and restoration must be explicit and tested.
- Streak state is derived/reconciled from eligible completed sessions and shield events.

### Daily rewards and achievements
- One claim per configured reward period.
- Claim operation is idempotent.
- Achievement definitions are versioned; user progress is persisted.
- Reward rules are shared between local and server validation.

## 4. Statistics and history

- Session history with type, planned duration, actual duration, status and timestamps.
- Daily, weekly and monthly focus summaries.
- Completed-session counts and total focus time.
- Activity heatmap derived from session records.
- Streak history and companion progression.
- Statistics reconcile with source session records; cached aggregates are rebuildable.
- User timezone and day-boundary rules are documented.

## 5. Themes and presentation

Initial themes: Warm Pastel, Dark and Paper.

Requirements:
- Shared semantic design tokens.
- System theme preference where supported.
- Contrast and text scaling.
- Reduced motion.
- Responsive layouts for mobile and desktop.
- No platform-specific business rules in UI components.

## 6. Localization and accessibility

- Target: 20 languages.
- English may be the initial development locale; the target is not a claim that translations already exist.
- Translation keys only; avoid hard-coded user-facing strings.
- Locale-aware dates, numbers and pluralization.
- Right-to-left readiness where applicable.
- Keyboard navigation and focus visibility on desktop.
- Screen-reader labels and semantic controls.
- Reduced-motion and high-contrast considerations.

## 7. Accounts, privacy and sync

- Local use is available without creating an account.
- Supabase Auth is optional for cloud backup and cross-device sync.
- Explain what data syncs before sign-in/consent.
- No advertising SDKs, tracking SDKs or behavioral analytics.
- User can export their data and request account/data deletion.
- Never store secrets or Supabase service-role credentials in client apps.

## 8. Platform capability matrix

| Capability | Android | iOS | Linux |
|---|---|---|---|
| Focus timer | Required | Required | Required |
| Local persistence | SQLite | SQLite | SQLite |
| Notifications | Native/local | Native/local | Desktop notification |
| Keep awake | Platform API | Platform API | Desktop inhibition API where available |
| Background reliability | OS-limited | OS-limited | Desktop process lifecycle |
| Cloud sync | Supabase | Supabase | Supabase |
| Companion animation | Supported | Supported | Supported, with fallback |
| Keyboard support | Optional | Optional | Required |

Platform APIs are isolated behind adapters. Do not promise identical background execution across operating systems.

## 9. Acceptance baseline

A release candidate must demonstrate:
- Timer recovery and deterministic transition tests.
- No duplicate session completion or reward grants.
- Local operation with network disabled.
- Durable session history and progression.
- Sync conflict and retry tests.
- Supabase RLS isolation tests.
- Accessibility and reduced-motion checks.
- Feature parity tests across Android, iOS and Linux.
- Asset and dependency license inventory.
