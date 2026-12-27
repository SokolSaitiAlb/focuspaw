# Source Data Inventory — FocusBuddy

**Status:** Static inventory; no real user device data accessed  
**Source baseline:** `toprakpt1/Focusbuddy@3d6cc6202f755c453aa1facd72d6d374717ab425`

## 1. Persistence mechanism

The inspected application uses Zustand stores with AsyncStorage JSON persistence. Four namespaces were identified:

| Namespace | Stored data (observed at a high level) | Migration notes |
|---|---|---|
| `timer-storage` | Timer/session state and timing metadata | Treat as recoverable state only after validating timestamps and state version |
| `user-storage` | XP, coins, streak, companion unlocks/names/colors, achievements and daily history | User progression candidate; validate invariants and legacy versions |
| `settings-storage` | Locale, focus duration/custom duration, haptics, keep-awake, sounds/messages | Validate and normalize each field |
| `theme-storage` | Selected theme | Map known theme IDs; fallback for unknown values |

The user store has persisted version 15 and migration logic for older persisted keys. Settings have rehydration normalization but do not show an equivalent consistent versioned migration strategy. Timer and theme stores also do not show a consistent versioned migration strategy.

## 2. Data categories and candidate disposition

| Data category | Candidate for import? | Conditions |
|---|---|---|
| XP/level | Yes | Validate source version and recompute/check level against approved rules |
| Earned coin balance | Conditional | Reconcile against available evidence; balance alone is not an auditable ledger |
| Companion unlocks | Yes | Validate IDs and unlock conditions; preserve only known catalogue IDs |
| Active companion | Yes | Must reference a valid unlocked ID |
| Companion names/colors | Yes | Sanitize lengths/values; preserve user customization |
| Achievements | Conditional | Map stable IDs and validate unlock state |
| Streak state | Conditional | Needs timezone/day-boundary policy; do not silently recalculate |
| Daily aggregate history | Yes, with limitations | Preserve source dates/totals; mark as imported aggregate history |
| Individual focus sessions | No reconstruction | Not found as durable individual records in the inspected model |
| Settings/locale/theme | Yes | Validate against target supported values and defaults |
| Active timer | Conditional | Require valid timestamps, state and recovery policy; safest option may be to cancel/mark interrupted |
| Custom sound URI | Conditional | URI is not the binary file; user must explicitly select/export the actual file |

## 3. Important data integrity limits

- Daily aggregates cannot be expanded into truthful individual session records.
- A coin balance does not reveal the complete transaction history that produced it.
- A current streak value does not prove the historical sequence of eligible sessions.
- A persisted active timer can be stale, malformed or inconsistent with the device clock.
- A local sound URI may point to a file that is inaccessible after reinstall or migration.
- Store versions may differ between installed releases.

Do not fabricate missing records or claim imported history has the same provenance as newly recorded FocusPaw sessions.

## 4. Real user data status

**NOT RUN / NOT ACCESSIBLE:** This audit did not inspect user phones, app sandboxes, AsyncStorage databases, backups or exported files. No claim is made about how many people have installed the source app, whether their records still exist, or what versions they use.

Any migration from real installations requires:
1. An explicit user-initiated export/import flow or another documented lawful mechanism.
2. Clear consent and a description of fields being imported.
3. A read-only inspection/validation step before writing.
4. A versioned mapping report and import preview.
5. A backup of the target database before import.
6. An atomic import with rollback on failure.
7. A post-import reconciliation summary.

## 5. Target data ownership

SQLite is the local operational source of truth. Supabase is an optional remote synchronization/backup service after the user opts in. Local use must remain functional without account creation or network access.

Proposed data classes for later schema design:

- User preferences and theme.
- Companion catalogue reference and user-owned companion state.
- Focus sessions and lifecycle events.
- Reward transactions and progression snapshots.
- Daily reward claims, streak outcomes and shield events.
- Achievement definitions and user achievement state.
- Sync outbox, acknowledgements, cursors and tombstones.

Exact columns, constraints, indexes and retention rules belong in reviewed schema ADRs and versioned SQL migrations, not in this source inventory.

