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



## 8. Source-code evidence map (pinned commit)

All paths below refer to `toprakpt1/Focusbuddy@3d6cc6202f755c453aa1facd72d6d374717ab425`. Line ranges are source locations, not claims that every behavior has adequate tests.

| Concern | Exact source location | Evidence |
|---|---|---|
| Reward constants and date-key helpers | `src/stores/useUserStore.ts:53-75` | XP/coin baseline, shop costs, boost/shield duration, local calendar date key |
| Level progression and unlocks | `src/stores/useUserStore.ts:159-229` | Current-level × 100 XP threshold, multi-level loop, level companions, milestone coins, level/all-companions achievements |
| Session rewards and streak multiplier | `src/stores/useUserStore.ts:256-316` | Minimum duration, XP/coin formulas, history update, streak, achievement triggers |
| Streak calculation and shield gap | `src/stores/useUserStore.ts:77-111`; `338-378` | Local-date consecutive history; one missing-day shield path; reset/sync behavior |
| Companion catalogue | `src/constants/companions.ts:1-32` | Stable IDs, level gates, coin prices, GitHub-star gate |
| Purchases, achievements, boosts, shield, colors | `src/stores/useUserStore.ts:383-480` | Balance/ownership guards, costs, idempotent achievement flag, 24-hour expiries, daily-claim date gate |
| Timer transitions and reward dispatch | `src/stores/useTimerStore.ts:38-196` | 25m default, 5m/15m breaks, 4-work-session cycle, work completion dispatch, sync/recovery path |
| Theme tokens and palettes | `src/constants/theme.ts:1-510` | Shared spacing/radius/shadows, 8 complete palettes and semantic color groups |
| Onboarding screen flow | `app/index.tsx:1-472`; `app/onboarding-demo.tsx:1-230` | Hook → goal → companion/name → demo → reward/continue; completion persisted by user store |
| Root routes and app lifecycle | `app/_layout.tsx:1-78` | Root Stack, timer/streak sync on mount, focus/completion/demo presentations |
| Main navigation | `app/(tabs)/_layout.tsx:1-188` | Home/Profile/Shop tabs, custom animated dock, reselect replay and long-press events |

## 9. Reward rules — observed source behavior

The following describes the pinned implementation as-is. It is a migration reference, not a recommendation to preserve every rule unchanged.

### 9.1 Focus-session award formula

In `useUserStore.ts:53-61,256-305`:

- Base award: **25 XP** and **10 coins** per accepted work session.
- Durations **under 60 seconds** are ignored by `incrementSessionsToday`.
- Streak multiplier: `1 + min(current streak, 30) × 0.03` (maximum 1.90×).
- Duration multiplier: `max(1, durationSeconds / 1500)`; longer sessions scale linearly from the 25-minute baseline.
- Active XP boost multiplies the combined award by **2×**.
- XP and base coins are rounded independently with `Math.round` after multiplying.
- A session of **50 minutes or longer** receives an additional **20 coins** after the multiplier calculation.
- History count/duration, sessions-today and visible streak are updated before XP/coin calls; the resulting multiplier/earnings are copied into `lastSessionRewards`.
- Timer completion calls the user reward path only for the work phase; break completion is not rewarded (`useTimerStore.ts:115-137`).

### 9.2 Level progression and level rewards

In `useUserStore.ts:159-229`:

- Starting level is 1. To advance from level N, the store consumes **N × 100 XP** and increments the level; remainder is retained. The loop permits multiple levels in one award.
- Reaching levels **2, 5, 10 and 15** unlocks Fox, Rabbit, Panda and Owl respectively (catalogue at `companions.ts:11-29`). Cat and Dog are initial free companions.
- On reaching a level greater than 15 that is divisible by 5, milestone coins are added using **100 × (new level / 5)**. Examples from the formula: L20 = 400 coins; L25 = 500 coins. This is a level-up milestone, not a recurring daily reward.
- `level_25` grants **100 coins** once when level is at least 25.

### 9.3 Companion catalogue and shop

In `src/constants/companions.ts:11-31` and `useUserStore.ts:383-410`:

| Companion | Unlock rule |
|---|---|
| Cat, Dog | Initial/free; unlockLevel 0 |
| Fox | Level 2 |
| Rabbit | Level 5 |
| Panda | Level 10 |
| Owl | Level 15 |
| Bear | 150 coins |
| Penguin | 300 coins |
| Otter | 400 coins |
| Capybara | 500 coins |
| Quokka | GitHub-star-gated; separate network/API path |

Coin purchase rejects unknown, non-priced, already-owned or unaffordable companions. The GitHub-gated unlock rejects other IDs and already-owned Quokka; it does not charge coins. `all_animals` is unlocked when the full 11-companion catalogue is owned; it grants no XP or coins.

### 9.4 Consumable/perk purchases and customization

In `useUserStore.ts:57-61,444-480`:

| Operation | Cost | Effect / guard |
|---|---:|---|
| XP boost | 100 coins | Sets expiry to now + 24 hours; doubles session reward multiplier while active |
| Streak shield | 50 coins | Sets expiry to now + 24 hours; can preserve a streak across one missing-day gap, then is consumed in the reset/sync path |
| Companion color | 80 coins | Requires companion already unlocked; stores supplied color value |
| Rename companion | No coin cost | Requires unlocked companion; trimmed name must be non-empty and at most 20 characters; default name removes override |

The implementation checks affordability and ownership, but color-format validation and transaction atomicity are not demonstrated by these store methods.

### 9.5 Streaks, daily state and achievements

In `useUserStore.ts:63-111,231-254,256-316,330-378,444-480`:

- Date keys use the device's **local calendar date** via `getFullYear/getMonth/getDate` and local midnight, not UTC.
- Visible streak is derived from consecutive dates in daily aggregate history. If there is no session today, yesterday can anchor the displayed streak (grace-day behavior).
- An active 24-hour shield can preserve one missing-day gap; the reset/sync path clears the shield when it is used to preserve the streak.
- `streak_7` grants **50 coins** at streak ≥7; `streak_30` grants **200 coins** at streak ≥30.
- `first_session` grants **10 coins**.
- `total_10h` grants **100 coins** at 36,000 accumulated focus seconds; `total_100h` grants **500 coins** at 360,000 seconds.
- `level_25` grants 100 coins; `all_animals` grants zero.
- Achievement IDs are stored as booleans; `unlockAchievement` returns early when already true, so its reward is granted once in this store path.
- Daily bonus eligibility is one claim per local date (`dailyBonusDateKey`). The store method `recordDailyBonus` only writes the date key; the bonus amount and any ad-provider fulfillment are **not defined by this method** and must not be inferred from this audit.

### 9.6 Timer cycle and completion caveat

In `src/stores/useTimerStore.ts:38-196`:

- Default work duration is 25 minutes; configurable work duration comes from settings.
- Short break is 5 minutes; long break is 15 minutes; every fourth completed work session selects the long break.
- Work completion increments completed-session count and calls `incrementSessionsToday(workDuration)` and `addFocusTime(workDuration)`; break completion returns to work without XP/session reward.
- `tick` at zero invokes `complete`, but `syncTimer` calculates remaining time and writes `idle` when it reaches zero instead of invoking the same completion path. This is a concrete recovery/reward parity gap; the existing tests do not close it.
- There is no durable event ID/idempotency key in this store. A comment describes the intended single reward source, but this is not proof of exactly-once behavior under repeated completion, process death or concurrent writes.

## 10. Business-rule test mapping

All tests below are source tests, not proof of device behavior or comprehensive coverage.

| Rule / behavior | Test evidence | What is actually asserted / gap |
|---|---|---|
| Level threshold, remainder, multi-level award | `src/stores/__tests__/userStore.test.ts:8-42` | 100 XP threshold, remainder, L1→L3 on 350 XP, Fox unlock, milestone coins >0 at L20; no exact milestone amount assertion |
| Session minimum, XP/coins, history, boost, long-session bonus | `userStore.test.ts:44-88` | Under-60s rejected; 25m award/history; boost active; long session coins greater than baseline; exact multiplier arithmetic not asserted |
| Purchases and unlock guards | `userStore.test.ts:90-126`; `src/__integration__/economy.integration.test.ts:9-41` | Insufficient funds, successful Bear purchase, free/already-owned rejection, Quokka gate and no coin charge, boost/shield/color guards; economy test seeds coins when natural earnings are insufficient, so it is not a natural earning-rate proof |
| Daily bonus once per day | `userStore.test.ts:128-136`; `economy.integration.test.ts:43-47` | Date gate flips after recording; amount/ad delivery not tested |
| Companion rename | `userStore.test.ts:138-158` | Trimming, blank/overlong/locked rejection, default-name reset |
| Achievements and focus-time thresholds | `userStore.test.ts:160-181` | 10h threshold and duplicate achievement reward prevention; 100h/level25/streak30/all_animals exact reward amounts not all individually tested |
| Streak calculation, grace day, two-day break, shield consumption, streak7 | `src/__integration__/dailyStreak.integration.test.ts:9-75`; `e2e/streakShieldJourney.e2e.test.ts:14-47` | Three-day streak, yesterday anchor, two-day reset, shield gap/consumption, streak7; timezone/DST/travel behavior not covered |
| Timer transitions and work-vs-break awards | `src/stores/__tests__/timer.test.ts:8-108`; `src/__integration__/focusSession.integration.test.ts:12-77` | Start/pause/resume/reset, custom duration, 4th long break, work reward and break no reward, abandoned session; no repeated-completion idempotency assertion |
| Tick and background sync | `timer.test.ts:110-180` | Elapsed-time tick, tick-at-zero completion, paused no-op, sync-to-paused, idle duration refresh; **no expired-running syncTimer test** and no process-kill/device lifecycle test |
| Full store journeys | `e2e/newUserJourney.e2e.test.ts:17-41`; `e2e/streakShieldJourney.e2e.test.ts:14-47` | Headless Zustand/store journeys, not UI/device E2E |
| Onboarding store integration | `src/__integration__/onboarding.integration.test.ts:12-29` | Sets language/duration through stores, completes onboarding and completes first session; not an automated UI walkthrough of every screen |
| Theme selection/system-follow | `src/stores/__tests__/theme.test.ts:8-44` | Manual theme disables follow-system; OS light/dark synchronization and manual-mode no-op |

The repository inventory remains **15 test files: 9 unit, 4 integration and 2 headless store/service journey tests**. Test names and assertions above are mapped to the pinned commit; no tests were executed during this documentation update.

## 11. Concrete theme-token inventory

Source: `src/constants/theme.ts:1-510`. All eight theme IDs use the same semantic schema: `colors.primary` (11 companion colors), `colors.backgrounds` (main/card/cardSolid/subtle/overlay/focus), `colors.text` (primary/secondary/inverse/muted), `colors.accents` (success/warning/streak/xp), `colors.ui` (border/borderStrong/shadow/disabled), `colors.glow` (primary/streak/xp), plus shared spacing, radius and shadows.

Shared spacing scale: xs=4, sm=8, md=16, lg=24, xl=32, xxl=48, xxxl=64. Shared radius scale: xs=8, sm=12, md=16, lg=20, xl=24, full=9999. Shadow presets are soft/medium/strong for light and dark surfaces; glow is generated per theme with a colored shadow.

| Theme ID | Main background | Solid card | Subtle surface | Primary text | XP/accent |
|---|---|---|---|---|---|
| `default` | `#F6EEE2` | `#EBDFD0` | `#E2D5C4` | `#241B15` | `#C86B3C` |
| `dark` | `#171614` | `#1F1D1A` | `#292621` | `#F4F1EA` | `#C9A36D` |
| `white` | `#FCFBF8` | `#F4F0E8` | `#ECE7DD` | `#201A17` | `#A55A2A` |
| `ocean` | `#0E1A1F` | `#1A2D35` | `#233E4A` | `#E6F2F0` | `#3EB488` |
| `rose` | `#1C1A1F` | `#2A2730` | `#3A3542` | `#F8F2F4` | `#D47A9E` |
| `forest` | `#F4F0E9` | `#E9E2D2` | `#D9D0BD` | `#2A2218` | `#4A7C59` |
| `lavender` | `#15131E` | `#262336` | `#3A354A` | `#EDEBF5` | `#7C5BA6` |
| `graphite` | `#000000` | `#141414` | `#242424` | `#FFFFFF` | `#6C6C6C` |

The table is a compact representative subset, not a replacement for the full palette object. Companion-specific primary colors, remaining semantic colors and exact shadow values remain in the pinned source file. The source comments describe some palettes as subscription/premium themes; this is only source behavior context, not a FocusPaw product decision. Contrast, accessibility, dynamic type, reduced motion and desktop token adaptation have not been measured.

## 12. Concrete onboarding and navigation inventory

### Onboarding route

1. Root route `app/index.tsx` checks user-store hydration; while not hydrated it renders a blank container. If `onboardingComplete` is already true, it redirects to `/(tabs)/home`.
2. Step 0: hook/introduction screen; Continue and Skip both advance to goal selection.
3. Step 1: goal selection with `exam`, `work`, `hobby`; Continue is disabled until a goal is selected, while a separate skip affordance advances with fallback goal `exam`.
4. Step 2: companion selection. Only Cat and Dog have `unlockLevel: 0` and are selectable in onboarding; other catalogue entries are displayed locked with level/price labels. User may enter a companion name (UI maxLength 20).
5. Continue stores a custom name if supplied and routes to `/onboarding-demo?companion=...&goal=...`; if no goal was selected, `exam` is passed.
6. `app/onboarding-demo.tsx` runs a 10-second demonstration, offers an exit/skip control, then shows a reward presentation and Continue. Continue calls `completeOnboarding(companion)` and replaces the route with `/(tabs)/home`.
7. The demo reward card visually displays 25/100 XP and a coin reward label; `completeOnboarding` itself only persists active companion + onboarding flag. Do not infer that this demo grants real XP/coins without tracing a separate award call.

The UI shows onboarding progress dots labelled as six steps, but the inspected route implementation uses the three conditional intro/goal/companion screens plus demo/reward states. The visual step count is not a reliable count of distinct persisted screens.

### App routes and primary navigation

- Root stack: `index`, `(tabs)`, `focus` (full-screen modal, fade), `completion` (modal, slide-from-bottom), and `onboarding-demo` (fade), declared in `app/_layout.tsx:48-73`.
- Root mount invokes `syncTimer()` and `syncDailyProgress()`; Android system navigation bar styling follows theme selection (`app/_layout.tsx:14-46`).
- Bottom dock tabs: `home`, `profile`, `shop`; labels are localized; custom animated icon/pill bar uses haptic feedback, selected-state accessibility metadata, tabPress and tabLongPress events. Re-selecting the current tab emits a replay animation event rather than navigating (`app/(tabs)/_layout.tsx:1-188`).
- Tabs are configured eager-mounted and not frozen/unmounted on blur. This is an implementation detail to verify against target memory/performance budgets, not a required desktop behavior.

### Navigation test coverage

The onboarding integration test exercises store operations and a first session, not the full screen navigation path. The headless E2E-labelled tests exercise store journeys, not taps, accessibility traversal, deep links, process recreation or platform navigation. Those remain explicit future acceptance tests.


### 10.1 Remaining unit-test files in the 15-file inventory

The following six files complete the 9-unit-test portion of the repository inventory (the other three unit files are the user-store, timer and theme tests mapped above):

| Test file | Actual coverage represented by assertions | Reward relevance / limitation |
|---|---|---|
| `src/constants/__tests__/companions.test.ts` | Initial Cat/Dog, level unlock order, increasing coin prices, Quokka GitHub gate, priced catalogue membership, unique IDs | Confirms catalogue invariants; does not test purchase transaction behavior (covered in user-store tests) |
| `src/services/__tests__/githubStar.test.ts` | Username validation, case-insensitive star lookup, pagination, invalid username, rate-limit handling, API/network errors | Confirms network dependency and error classification; does not prove offline unlock |
| `src/stores/__tests__/settings.test.ts` | Supported locale, completion-message normalization, built-in/custom sound validation, custom-duration bounds/sorting/cap/removal, keep-awake and haptics toggles | Not a reward test; custom durations affect the timer duration multiplier input |
| `src/utils/__tests__/characterMood.test.ts` | Abandoned/completed/idle/sleepy mood mapping; sleepy threshold at 8 sessions | Presentation logic only; does not award progression |
| `src/utils/__tests__/errorReport.test.ts` | Error normalization, stack/component-stack formatting and length caps | Error reporting only |
| `src/utils/__tests__/formatters.test.ts` | Time/duration formatting and XP threshold/progress helpers | Formatting and derived progress only; store remains the progression authority |

This completes the named 15-file inventory: 9 unit files, 4 integration files and 2 headless journey files. The tests are mapped from source; they were not executed during this audit revision.
