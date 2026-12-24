# FocusPaw — Initial Architecture Notes

**Status:** Proposal only. Validate every technology choice and platform capability before implementation.

## Product boundaries

- Initial targets: Android and Linux desktop.
- Future target: iOS, deferred.
- Offline-first; no required backend, account, analytics, advertising, or tracking.
- Shared business logic and shared Compose UI are the intended architecture.

## Proposed stack

| Concern | Current proposal | Validation required |
|---|---|---|
| Language | Kotlin | Confirm supported toolchain |
| Multiplatform | Kotlin Multiplatform | Confirm Gradle/plugin compatibility |
| UI | Compose Multiplatform | Verify Android and Linux/JVM targets |
| Persistence | SQLDelight + SQLite | Verify driver support and migration workflow on both targets |
| Async/state | Coroutines, Flow, StateFlow | Define lifecycle ownership per platform |
| Serialization | kotlinx.serialization | Confirm schema/versioning policy |
| Tests | Kotlin test + platform test runners | Define deterministic clock and database test strategy |

Do not pin dependency versions in this document. Record tested versions in the version catalog and build documentation once the toolchain is validated.

## Suggested source-set boundaries

- `commonMain`: domain models, timer state machine, reward rules, repositories/interfaces, shared UI, localization, shared navigation.
- `commonTest`: timer transition tests, reward idempotency tests, domain and use-case tests.
- `androidMain`: Android lifecycle, notifications, keep-screen-awake integration, platform storage/permissions.
- `jvmMain`: Linux desktop entry point, desktop lifecycle, notifications, keep-awake integration, packaging hooks.
- Future `iosMain`: only after a separately approved iOS milestone.

Use the official KMP/Compose project template as the source of truth for module and source-set naming. Avoid creating overlapping Android and shared modules without a clear reason.

## Timer correctness

The timer must be a domain state machine, not merely a UI counter that decrements once per second.

Required states:
- `IDLE`
- `RUNNING`
- `PAUSED`
- `COMPLETED`
- `CANCELLED`

Requirements:
1. Persist enough session state to recover after process death.
2. Use a monotonic time source while the process is alive.
3. Define explicit recovery behavior for reboot, sleep/suspend, wall-clock changes, and timezone changes.
4. Never infer completion solely from a UI animation.
5. Grant completion rewards transactionally and idempotently; repeated completion events must not grant duplicate XP or coins.
6. Test pause/resume, cancellation, zero/negative durations, app termination, and clock discontinuities.

A candidate session model:

```kotlin
data class FocusSession(
    val id: String,
    val type: SessionType,
    val startedAtEpochMillis: Long,
    val plannedDurationSeconds: Long,
    val completedAtEpochMillis: Long?,
    val status: SessionStatus,
    val earnedXp: Int,
    val earnedCoins: Int
)

enum class SessionStatus {
    RUNNING, PAUSED, COMPLETED, CANCELLED
}
```

This is illustrative, not a finalized API or database schema.

## Candidate persistence areas

- Focus sessions and session events.
- User profile and progression.
- Companion catalogue and unlocked companions.
- Daily activity and streak state.
- Daily reward claims.
- User settings and theme.
- Achievements.
- Schema metadata / migrations.

Choose exact tables and constraints during the database design milestone. Store timestamps consistently and document timezone handling for daily streak boundaries.

## Suggested UI areas

1. Onboarding and companion selection.
2. Home / focus timer.
3. Statistics and heatmap.
4. Companions and unlock shop.
5. Profile and settings.

## Quality attributes

- Core timer and history remain usable offline.
- Timer behavior is consistent across Android and Linux.
- UI supports text scaling, contrast, and reduced motion.
- Database migrations are tested from previous schema versions.
- Third-party dependencies and all creative assets have recorded licenses.
- Platform-specific code is isolated behind narrow interfaces.

## Decisions still open

- Final application/package identifier.
- Exact SQLDelight driver and module layout.
- Minimum Android API level.
- XP and coin formulas, level thresholds, and unlock costs.
- Streak-day boundary and streak-shield rules.
- Backup/export/import policy.
- Asset sources, formats, and licenses.
- Linux packaging format and notification integration.
