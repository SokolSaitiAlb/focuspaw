# FocusPaw 🐾

**Focus with your little companion.**

FocusPaw is a planned, free and open-source Pomodoro application built around calm focus sessions, small animal companions, and lightweight gamification.

> **Project status: Planning / pre-alpha.** This repository currently contains project documentation. The application implementation has not started, and roadmap items are not claims of existing functionality.

## Vision

Make focused work feel approachable and rewarding without ads, tracking, accounts, or a required internet connection.

## Planned platforms

- **Android** — initial platform.
- **Linux desktop** — initial platform.
- **iOS** — deferred; architecture should remain compatible with a future target.

## Product principles

- Offline-first: core functionality must work without a network connection.
- Privacy by design: no advertising SDKs, trackers, analytics, or mandatory accounts.
- Free and open source: no subscriptions, paywalls, or paid feature tiers are planned.
- Reliable timing: session state must survive process death and device restarts without granting duplicate rewards.
- Accessible focus: configurable durations, reduced-motion support, and readable themes.
- Original creative assets: companion artwork, animations, sounds, and fonts must have documented provenance and compatible licenses.

## Planned features

- Focus sessions with 25, 45, 60-minute presets and custom durations.
- Short and long breaks, with pause, resume, and cancel controls.
- Animal companions, progression, XP, coins, and unlockable companions.
- Daily rewards, streaks, and a configurable streak-shield mechanic.
- Session history and a focus heatmap.
- Warm Pastel, Dark, and Paper themes.
- Keep-screen-awake support and platform-appropriate notifications.
- Localization target: 20 languages.

See [ROADMAP.md](ROADMAP.md) for milestones and [docs/](docs/) for the technical direction as it is documented.

## Planned technology

- Kotlin Multiplatform (KMP)
- Compose Multiplatform shared UI
- Android and JVM desktop targets
- SQLDelight / SQLite is the current database proposal, subject to implementation-time validation
- Kotlin Coroutines and Flow

Technology versions and final dependency choices will be validated before implementation; no unverified version pins are promised here.

## Repository status

This is an early project repository. There is no production build, release, or downloadable application yet. The roadmap is a plan, not a delivery guarantee.

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request. Please do not submit copied Focusbuddy code, artwork, or other assets unless their licenses and provenance explicitly permit reuse.

## License

The project is intended to be distributed under **GNU GPL v3.0 only**. See [LICENSE](LICENSE). Third-party dependencies and assets may have their own licenses; those notices must be preserved.

## Roadmap

See [ROADMAP.md](ROADMAP.md).
