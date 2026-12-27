# Data Migration Strategy — FocusBuddy to FocusPaw

**Status:** Proposed; no user data has been accessed or migrated  
**Source baseline:** `toprakpt1/Focusbuddy@3d6cc6202f755c453aa1facd72d6d374717ab425`

## 1. Objectives and constraints

- Preserve user-owned progression and preferences where they can be validated.
- Do not fabricate detailed sessions from daily aggregate totals.
- Do not trust persisted balances or active timer state without validation.
- Make import explicit, previewable, repeatable and recoverable.
- Keep FocusPaw usable locally without Supabase.
- Do not access another user's installation or data without explicit consent and a lawful, documented process.

## 2. Proposed import flow

1. **Source acquisition:** user selects a supported export/backup file. Do not silently scrape another app's private storage.
2. **Read-only parse:** identify source format/version and parse without modifying the source.
3. **Validation:** validate types, ranges, IDs, dates, totals and invariants.
4. **Preview:** show importable, rejected, transformed and unavailable fields.
5. **Backup:** create a recoverable backup of the FocusPaw local database.
6. **Transactional import:** import accepted data atomically using a versioned importer.
7. **Reconciliation:** compare pre/post counts and totals; report skipped or normalized records.
8. **Completion:** preserve an import receipt with source version, timestamp, importer version and summary, without retaining unnecessary raw personal data.

## 3. Field mapping proposal

| FocusBuddy data | FocusPaw target | Policy |
|---|---|---|
| XP / level | Progress snapshot + reward ledger reconciliation | Validate level against approved rules; legacy balance may need an opening-balance entry |
| Coins | Reward ledger opening balance | Never pretend a historical transaction ledger exists if only balance is available |
| Companion unlocks | User companion state | Accept only known IDs; validate unlock invariants |
| Active companion | User preference/state | Must be a valid unlocked companion |
| Companion name/color | User customization | Sanitize and validate |
| Achievements | User achievement state | Map stable IDs; preserve source provenance |
| Streak | Streak snapshot/import record | Do not recalculate until timezone/day-boundary policy is approved |
| Daily history | Imported daily aggregate | Preserve date and totals as aggregate-only historical data |
| Individual sessions | Session table | Not importable unless an actual source record is provided |
| Settings | Settings table | Validate each value and use documented defaults for invalid values |
| Theme | Theme preference | Map known values; fallback for unknown values |
| Active timer | Timer recovery state | Prefer interrupted/cancelled status unless timestamp and recovery policy can be proven safe |
| Custom sound URI | User-selected local asset reference | URI alone is insufficient; require file selection and consent |

## 4. Schema and transaction requirements

The eventual importer must target versioned SQLite migrations and repositories. It must not write directly to application tables outside the repository/transaction boundary.

- Use an import batch ID and deterministic source record IDs where available.
- Make import idempotent; repeated import must not duplicate rewards or records.
- Keep imported historical aggregates distinguishable from native FocusPaw sessions.
- Validate constraints before commit.
- Abort the whole transaction on critical invariant failure.
- Record a minimal import receipt and rejected-record summary.
- Provide a tested rollback/restore procedure.

## 5. Legacy reward balances

The source may provide current XP/coin balances without a complete immutable transaction history. Do not invent old ledger events.

If the owner approves importing balances, represent them as clearly labelled opening-balance adjustments with source provenance, timestamp and ruleset context. This preserves current state while making the absence of historical transaction detail explicit.

## 6. Active timer policy

An active timer may be stale or have been persisted across process death, reboot or wall-clock changes. It must not automatically generate rewards during import.

Default safe policy: import as an interrupted session or discard the in-progress timer with a clear user-facing explanation. A different policy requires evidence and explicit approval.

## 7. Privacy and consent

- Import is opt-in.
- Explain exactly which fields will be read and written.
- Parse locally where possible.
- Do not upload imported records to Supabase until the user separately enables cloud sync.
- Never request passwords, private app credentials or unrestricted device backups.
- Provide a way to cancel before commit.
- Define data deletion/export behavior before cloud sync is enabled.

## 8. Validation test matrix

- Supported and unsupported source versions.
- Missing, malformed and oversized fields.
- Unknown companion/achievement IDs.
- Negative or implausible balances/durations.
- Date/time and timezone boundary cases.
- Duplicate import of the same file.
- Interrupted import and process termination.
- Disk full / SQLite transaction failure.
- Invalid active timer timestamps.
- Custom sound URI with missing file.
- Imported daily aggregates remain aggregate-only.
- Post-import totals reconcile with the preview.

## 9. Current status

**NOT RUN:** No real installation data, device backup or export file was inspected. The actual distribution and versions of installed source apps are unknown. Implementation of an importer is out of scope until the audit and data policy are approved.

