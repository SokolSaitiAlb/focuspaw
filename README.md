# FocusPaw 🐾

**Focus with your little companion.**

FocusPaw is a planned, free and open-source Pomodoro application built around calm focus sessions, original animal companions and lightweight gamification.

> **Project status: Planning / pre-alpha.** This repository currently contains project documentation only. Application implementation, builds and releases have not started. Roadmap items are plans, not claims of existing functionality.

## Vision

Make focused work approachable and rewarding while protecting user privacy and keeping core focus workflows available offline.

## Planned platforms

- **Android:** React Native + Expo.
- **iOS:** React Native + Expo.
- **Linux desktop:** Tauri 2 + React + TypeScript.

Expo is the mobile runtime for Android and iOS. Linux desktop is a separate Tauri application sharing TypeScript domain and application packages; Linux is not an Expo target.

## Product principles

- Offline-first: timer, session history and local progression work without network access.
- Privacy by design: no advertising SDKs, trackers or behavioral analytics.
- Optional account: Supabase authentication is for cloud backup and cross-device sync; local use does not require sign-in.
- Free and open source: no subscriptions, paywalls, paid tiers or real-money purchases.
- Reliable timing: recover after process termination and restart without duplicate rewards.
- Accessible focus: configurable durations, reduced motion, readable themes and keyboard support on desktop.
- Original creative assets: artwork, animations, sounds and fonts require documented provenance and compatible licenses.

## Planned features

- Focus sessions: 25, 45 and 60-minute presets, custom durations, short/long breaks.
- Start, pause, resume, skip, cancel and automatic transition options.
- 11 planned animal companions with selection and unlock progression.
- XP, levels, earned coins, daily rewards, streaks and streak shields.
- Earned-coin companion unlock shop; no real-money purchases.
- Session history, daily/weekly/monthly summaries and focus heatmap.
- Warm Pastel, Dark and Paper themes.
- Platform-appropriate notifications, sound/haptics preferences and keep-awake support.
- Localization target: 20 languages.
- Accessibility, reduced-motion and data export/delete workflows.
- Optional Supabase account, backup and cross-device synchronization.

See [ROADMAP.md](ROADMAP.md) and the technical specifications under [docs/](docs/).

## Planned technology

- TypeScript strict and pnpm workspaces.
- React Native + Expo + Expo Router for Android and iOS.
- Tauri 2 + React for Linux desktop.
- Shared TypeScript domain, timer, gamification, statistics and sync packages.
- SQLite local persistence: expo-sqlite on mobile and a Tauri SQLite adapter on desktop.
- Supabase Auth and PostgreSQL for optional cloud sync.
- Zustand for application/UI state, Zod for validation, i18next for localization.
- React Native Reanimated for mobile animation.

Technology versions and exact dependencies will be validated together before implementation. No unverified version pins are promised.

## Offline and cloud behavior

SQLite is the local operational store. Supabase is not required to start or complete a focus session. Cloud sync is opt-in and uses an outbox, idempotent operations, entity-specific conflict handling and Row Level Security. Client apps must never contain a Supabase service-role key.

## Repository status

This is an early project repository. There is no production build, downloadable application, provisioned Supabase backend or release yet.

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request. Do not submit copied Focusbuddy code or assets unless their licenses and provenance explicitly permit reuse.

## License

The project is intended to be distributed under **GNU GPL v3.0 only**. See [LICENSE](LICENSE). Third-party dependencies and assets may have separate licenses; preserve all notices and compatibility requirements.
