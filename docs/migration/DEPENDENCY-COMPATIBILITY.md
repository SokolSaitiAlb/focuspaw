# Dependency Compatibility — FocusBuddy to FocusPaw

**Status:** Preliminary architecture review; not a vulnerability audit  
**Source baseline:** `toprakpt1/Focusbuddy@3d6cc6202f755c453aa1facd72d6d374717ab425`

## 1. Target runtime boundaries

- Android/iOS: React Native + Expo + TypeScript.
- Linux desktop: Tauri 2 + React + TypeScript.
- Shared packages: framework-independent TypeScript domain and application logic.
- Local persistence: SQLite behind repository interfaces.
- Cloud: Supabase adapters isolated from core domain packages.

A dependency that works in React Native is not automatically suitable for Tauri/Linux. A shared package must not import React Native, Expo, Tauri, native modules or Supabase SDKs.

## 2. Preliminary compatibility matrix

| Source technology / package family | Current role | Migration assessment |
|---|---|---|
| TypeScript | Application language | REUSE CONCEPT; validate strict compiler settings and package boundaries |
| Expo SDK 54 / React Native 0.81.5 | Mobile runtime | Retain as source baseline only; validate supported target versions before implementation |
| Zustand 5 | State management | Candidate for UI/application state; keep domain rules outside stores |
| i18next | Localization | Candidate for shared localization layer; verify RN and web/Tauri adapters |
| AsyncStorage | JSON key/value persistence | Replace for operational data with SQLite; may remain for small noncritical preferences only if justified |
| React Native Reanimated 4 | Mobile animation | Mobile-specific; desktop requires web/CSS or Tauri-compatible presentation |
| Expo Haptics | Haptic feedback | Mobile adapter; desktop fallback/no-op |
| Expo Keep Awake | Prevent screen sleep | Mobile adapter; desktop-specific implementation required |
| Expo AV/audio APIs | Sound playback | Revalidate current Expo APIs and desktop audio strategy |
| React Native SVG | Vector UI | Mobile package; assess separate web SVG implementation |
| Lucide React Native | Icons | Mobile-specific package; choose compatible web/Tauri icon strategy |
| React Native View Shot | View capture | Platform-specific; verify actual requirement and alternatives |
| Expo Localization | Device locale | Platform adapter; browser/desktop locale adapter needed |
| SQLite library/driver | Not present in source | New dependency and architecture decision required |
| Supabase JS/client | Not present in source | New dependency; isolate behind sync/auth ports |

This is a compatibility triage, not a final dependency selection or a claim that any particular version is currently secure.

## 3. Tooling and repository gaps observed

- TypeScript is used.
- The inspected package manifest did not demonstrate a complete ESLint + Prettier setup.
- No comprehensive lint/typecheck/test CI pipeline was found.
- Only a manual GitHub release workflow was found; it builds a debug APK and creates a GitHub Release. This is not a production release pipeline.
- No Supabase migrations or RLS tests were found.
- No Tauri desktop workspace was found.

## 4. Required validation before dependency approval

1. Pin Node.js and package manager versions.
2. Select mutually compatible Expo SDK, React Native, TypeScript and native package versions.
3. Validate Android build on the supported development environment.
4. Validate iOS build using a supported macOS/Xcode environment or CI runner.
5. Validate Tauri 2, Rust and Linux WebView/system dependencies on CachyOS.
6. Confirm SQLite driver behavior, transaction support, migration support and encryption requirements.
7. Review every direct and transitive dependency license.
8. Run lockfile-based vulnerability scans (for example npm/pnpm audit plus OSV or equivalent).
9. Run secret scanning on the full repository history where appropriate.
10. Record approved versions and evidence in a dependency ADR.

## 5. Security status

**NOT RUN:** No current dependency vulnerability scan, malware analysis, secret scan or runtime security test was executed for this audit. The source lockfile and package manifest inspection is not a substitute for a fresh scan.

Do not describe the source dependency tree as vulnerability-free. Do not copy old dependency versions into FocusPaw without fresh compatibility and security review.

