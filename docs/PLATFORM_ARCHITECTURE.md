# FocusPaw — Platform Architecture

**Status:** Proposed platform split.

## 1. Platform matrix

| Platform | Application runtime | UI | Native integration |
|---|---|---|---|
| Android | React Native + Expo | React Native | Expo/native modules |
| iOS | React Native + Expo | React Native | Expo/native modules |
| Linux desktop | Tauri 2 | React + TypeScript | Tauri plugins/Rust commands |

Expo does not provide an official Linux desktop target. Linux is therefore a separate Tauri application sharing TypeScript domain/application packages, not an Expo target.

## 2. Shared packages

Share:
- Domain entities and business rules.
- Timer state machine and clock contracts.
- Session use cases.
- XP, coins, levels, streak and shield rules.
- Companion catalogue and unlock rules.
- Statistics calculations.
- Validation schemas and API contracts.
- Localization resources.
- Sync protocol and repository interfaces.

Keep platform-specific:
- Navigation and window lifecycle.
- Notifications and sound/haptics.
- Keep-awake APIs.
- SQLite driver implementation.
- Filesystem and secure credential storage.
- App lifecycle/background handling.
- Desktop menus, keyboard shortcuts and window behavior.

## 3. Platform adapters

Define narrow interfaces in shared application packages, for example:
- Clock.
- LocalSessionRepository.
- NotificationScheduler.
- KeepAwakeController.
- AudioFeedback.
- SecureTokenStore.
- SyncTransport.

Mobile and desktop provide independent implementations. Shared code must not import platform APIs.

## 4. Timer lifecycle differences

Operating systems can suspend or terminate applications. Do not promise that JavaScript continues to execute in the background.

The timer is reconstructed from persisted timestamps and explicit recovery policy when the app resumes. Notifications are scheduled with platform APIs where available. Keep-awake is opt-in and must respect battery and accessibility preferences.

## 5. Linux packaging

Validate on the supported CachyOS/Linux environment:
- Tauri 2 and Rust toolchain compatibility.
- WebView/runtime dependencies.
- SQLite plugin or Rust storage adapter.
- Desktop notification support.
- AppImage and/or distribution package strategy.
- File-system permissions and sandboxing.
- Keyboard navigation and window scaling.

Do not declare a package format supported until clean CI builds and an installation test pass.
