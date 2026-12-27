# Source Feature Inventory — FocusBuddy

**Status:** Static inventory; not a product acceptance specification  
**Source baseline:** `toprakpt1/Focusbuddy@3d6cc6202f755c453aa1facd72d6d374717ab425`

Evidence labels are defined in [MIGRATION-01-SOURCE-AUDIT.md](MIGRATION-01-SOURCE-AUDIT.md).

## 1. Functional catalogue

| Capability | Source evidence | Assessment | FocusPaw treatment |
|---|---|---|---|
| Focus timer | Timer store and UI flow | VERIFIED STATIC; lifecycle PARTIAL | Preserve intended behavior; rebuild engine |
| Focus presets/custom duration | Settings and timer configuration | VERIFIED STATIC | Retain after rule review |
| Short/long breaks | Timer/session flow | VERIFIED STATIC | Retain; formalize transition rules |
| Pause/resume/cancel/complete | Timer actions | VERIFIED STATIC; edge cases PARTIAL | Re-specify state transitions |
| XP and levels | User progression store | VERIFIED STATIC; thresholds need rule audit | Rebuild as versioned domain rules |
| Coins and companion shop | User store/catalogue | VERIFIED STATIC; transaction integrity needs audit | Rebuild with ledger and atomic operations |
| Daily rewards | Reward logic | PARTIAL; exact rules require audit | Re-specify and test |
| Streaks and shields | User progression logic | PARTIAL; timezone/edge cases require audit | Rebuild deterministic rules |
| Achievements | Definitions and user progress | VERIFIED STATIC; coverage needs audit | Retain catalogue as reference; version rules |
| Companion selection | Catalogue and persisted selection | VERIFIED STATIC | Preserve functional catalogue |
| Companion names/colors | User store | VERIFIED STATIC | Retain with schema migration |
| Statistics/heatmap | Daily aggregate history | VERIFIED STATIC; based on aggregate data | Rebuild from canonical session records |
| Haptics | Expo integration/settings | VERIFIED STATIC | Platform adapter |
| Keep screen awake | Expo integration/settings | VERIFIED STATIC | Platform adapter |
| Custom focus sounds | Sound setting/URI handling | VERIFIED STATIC; binary portability unresolved | Rebuild adapter; migrate file only with consent |
| Onboarding | App screens/navigation | VERIFIED STATIC | Use as flow reference |
| Localization | 20 JSON resources | VERIFIED STATIC (key parity only) | Reuse only after rights/quality review |
| Themes | Theme store and definitions | VERIFIED STATIC | Extract semantic tokens; do not assume token parity |
| Offline behavior | Local timer/state paths | PARTIAL | Verify each workflow; network-dependent optional behavior exists |
| GitHub star verification reward/unlock | Network/API-related path | VERIFIED STATIC at feature level | Reassess privacy and network dependency; do not assume fully offline |

## 2. Companion catalogue

The source contains 11 companion IDs:

1. `bear`
2. `capybara`
3. `cat`
4. `dog`
5. `fox`
6. `otter`
7. `owl`
8. `panda`
9. `penguin`
10. `rabbit`
11. `quokka`

The source tree contains 44 companion image files (four per companion). This is a file-count observation only. It does not prove ownership, source, license, permission to redistribute, or that all files are used by the application.

## 3. Localization inventory

20 locale resource files were found:

`ar`, `bn`, `de`, `en`, `es`, `fa`, `fr`, `hi`, `id`, `it`, `ja`, `ko`, `nl`, `pl`, `pt`, `ru`, `tr`, `ur`, `vi`, `zh`.

A static structural comparison found 249 keys in each locale and no missing/extra keys relative to English. This does **not** validate translation accuracy, completeness of contextual meaning, pluralization, date/number formatting, RTL layout or accessibility.

## 4. Theme and design references

Theme-related source definitions and a theme persistence store exist. The exact design-token values should be extracted in a follow-up evidence pass before any tokens are copied or normalized.

FocusPaw should define semantic tokens (surface, text, accent, border, status, spacing, radius, typography, motion) independently of platform components. Verify contrast, dynamic text scaling, reduced motion and desktop responsive behavior.

## 5. Onboarding and navigation references

The source includes onboarding and navigation flows. Treat screen order, permission prompts, first-run defaults, back behavior and persisted onboarding completion as behavior to document and test. Do not assume the source navigation library or UI components are suitable for the Tauri desktop app.

## 6. Business-rule test inventory

The source repository contains 15 test files: 9 unit, 4 integration and 2 headless store/service journey tests labelled E2E. The latter are not full device-driven E2E tests.

Candidate test scenarios to extract and formalize:

- Timer start, pause, resume, cancel, skip and completion.
- Timer completion after app suspension or process termination.
- Exactly-once completion and reward grant.
- XP award and level threshold boundaries.
- Coin balance changes and shop unlock eligibility.
- Daily reward single-claim boundary.
- Streak day boundary, missed day and timezone change.
- Shield inventory, consumption and restoration.
- Achievement eligibility and duplicate unlock prevention.
- Companion unlock, selection, rename and color persistence.
- Settings defaults, invalid persisted values and migration from old store versions.
- Heatmap/statistics consistency with source records.
- Locale switching and RTL rendering.

These are test requirements to validate against source behavior; they do not imply every scenario is currently covered.

## 7. Not evidenced as implemented

- Supabase authentication, PostgreSQL schema, RLS or cloud synchronization.
- SQLite schema/repositories.
- Tauri/Linux desktop application.
- Durable per-session history sufficient to reconstruct all individual sessions.
- Comprehensive CI for lint, typecheck, tests and platform builds.
- Dependency vulnerability scanning and secret scanning.
- Wear OS/widgets: references are planned rather than verified implementation.

