# FocusPaw — Supabase Backend Architecture

**Status:** Proposed; no Supabase project or resources have been created.  
**Product constraint:** Local-first use remains available without account or network.

## 1. Responsibilities

Supabase provides optional account identity, cloud backup and cross-device synchronization. SQLite remains the local operational store.

Use Supabase Auth only when a user chooses account-based backup/sync. Do not make sign-in a prerequisite for starting a focus session.

## 2. Proposed data model

| Table | Purpose | Ownership |
|---|---|---|
| profiles | Minimal account profile | auth.uid() |
| user_settings | Preferences and locale | auth.uid() |
| timer_sessions | Completed and recoverable session records | auth.uid() |
| session_events | Auditable lifecycle events | auth.uid() |
| user_progress | Current progression snapshot | auth.uid() |
| reward_transactions | Immutable XP/coin ledger | auth.uid() |
| streak_records | Daily streak outcomes | auth.uid() |
| streak_shields | Shield inventory and usage | auth.uid() |
| daily_reward_claims | Idempotent reward claims | auth.uid() |
| user_companions | Unlocks and selected companion | auth.uid() |
| achievements | Versioned global definitions | Public read |
| user_achievements | User achievement progress | auth.uid() |
| sync_operations | Idempotency and sync receipt metadata | auth.uid() |
| schema_metadata | Backend schema/ruleset version | Restricted |

The 11 companion definitions and reward rules should be versioned catalogue/configuration data. Avoid duplicating mutable global catalogue data per user.

## 3. Security model

- Enable Row Level Security on every user-owned table.
- Use policies tied to auth.uid() and ownership checks.
- Anonymous/local-only data remains on device until the user opts into sync.
- Never embed service_role or database credentials in mobile/desktop clients.
- Client publishable/anon key is not a security boundary; RLS is mandatory.
- Use least-privilege grants and private schemas for internal functions.
- Validate reward operations server-side.
- Add tests proving user A cannot read or mutate user B data.
- Do not log session content or personal data unnecessarily.

## 4. Reward integrity

Clients must not be allowed to set arbitrary balances.

- Store reward transactions as append-only ledger events.
- Give every operation a globally unique idempotency key.
- Enforce uniqueness on the user + operation key.
- Server validates eligibility, ruleset version and session ownership.
- Update the progression snapshot transactionally with the ledger event.
- Repeated requests return the original result rather than granting again.
- Corrections use compensating ledger entries; do not silently rewrite history.

Where multi-row atomicity is required, use a PostgreSQL transaction/function. Edge Functions may authenticate and orchestrate requests, but must not replace database constraints.

## 5. Sync protocol

1. Local repository commits a domain change and an outbox operation in one SQLite transaction.
2. Sync worker uploads pending operations with operation ID, entity ID, schema version and payload.
3. Server authenticates the user, checks ownership and idempotency, validates operation.
4. Server returns canonical result and cursor/version.
5. Client applies acknowledgement and reconciles local state transactionally.
6. Failed operations remain queued with bounded exponential backoff and visible recoverability.

Conflict policies are entity-specific:
- Immutable completed session/reward events: append + deduplicate.
- Settings: field-level or revision-based merge.
- Companion selection: last intentional user choice with server revision.
- Progress snapshots/statistics: recompute from canonical events where possible.
- Deletes: explicit tombstones until all relevant devices acknowledge.

Do not use blanket last-write-wins for every table.

## 6. Privacy and account lifecycle

- Explain synced data categories before enabling cloud sync.
- Provide export and account/data deletion workflows.
- Define retention and backup behavior before production.
- Minimize profile fields; no advertising identifiers.
- No analytics/tracking SDKs are planned.
- Use separate development/staging/production Supabase environments.
- Store project credentials in local environment/CI secret stores, never in Git.

## 7. Not yet decided

- Exact OAuth providers and email verification policy.
- Anonymous auth versus strictly local guest profile.
- Data retention and deletion schedule.
- Backup/export format and restore conflict policy.
- Whether realtime is needed; do not enable it by default without a concrete use case.
- Exact Edge Function inventory.
- Regional hosting/data residency requirements.

These decisions require owner review before provisioning a production backend.
