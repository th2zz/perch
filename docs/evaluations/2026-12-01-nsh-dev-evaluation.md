# Evaluation: Replacing Perch's Kotlin Android App with `nsh.dev` (Native Shell)

- **Date**: 2026-12-01
- **Evaluated repository baseline**: `th2zz/perch` (`perch-public` @ `5ab554d`, release `v0.6.1`)
- **Evaluated framework**: [`longbridge/nsh`](https://github.com/longbridge/nsh) ([`nsh.dev`](https://nsh.dev)) at `v0.7.2` / `main` as of `2026-12-01`
- **Verdict**: **Do NOT replace Perch's Kotlin/Jetpack Compose Android client with Native Shell.**

---

## 1. Executive Summary

Replacing Perch's working Kotlin/Jetpack Compose Android app with Native Shell (`nsh.dev`) would be a high-cost, high-risk regression for Android users while delivering zero near-term feature gains.

1. **Security posture regression (Hard Blocker)**: Standalone `nsh package --target android` hardcodes `<application>` in its generated `AndroidManifest.xml` without `android:allowBackup="false"`, `android:dataExtractionRules`, or `android:networkSecurityConfig`. NSH's built-in `Storage` writes unencrypted JSON, and neither `nsh` nor `nsh-extra` provides `AndroidKeyStore` encryption for Perch's pairing token.
2. **24/7 watching service & actionable notifications (Hard Blocker)**: Perch's core value depends on `BridgeWatchService` (`foregroundServiceType="specialUse"`), `BootReceiver`, `DecisionActionReceiver`, dual-importance notification channels, `setOnlyAlertOnce(true)`, `VISIBILITY_PRIVATE`, and one-tap **Approve / Reject** `PendingIntent` notification actions. NSH has no `Application` subclass, uses a single notification channel with tap-to-open only, and has no background-service abstraction—forcing Perch to maintain custom Java/JNI code (`javac` -> `d8`), raw XML manifest injections, and duplicate or cross-language client/token state.
3. **Non-invasive terminal viewer (Major Friction)**: Perch's terminal architecture relies on a single `xterm.js` WebView (`TerminalPageView.kt` + `fit.js`) supporting two distinct modes: a fixed-geometry host pane viewer (never resizing the user's desktop pane, with 1x–4x pinch zoom, a 13 px readable font floor, and focal-point 2D panning) and a phone-owned standalone shell. NSH's built-in `<Terminal>` always resizes `(cols, rows)` to match its container box and lacks pinch-zoom and 2D panning, meaning Perch would still embed `xterm.js` inside NSH's `<WebView>`.
4. **Severe APK & installed size regression**: Perch's current universal release APK (`dist/perch-0.6.1.apk`) is **3.2 MB**. NSH's `v0.7.2` hello-world Android APK is **89 MB** (dual-ABI uncompressed) or **~22–41 MB** download / **~74 MB** installed (`arm64-v8a` with `extractNativeLibs="true"` per `longbridge/nsh` PR #3800).
5. **Rewrite cost & framework maturity**: Rewriting **11,553 LOC** of Kotlin and **7,956 LOC** of unit/Robolectric/contract/bridge-integration tests into TSX + Rust + custom Java glue adds NDK/Rust/QuickJS complexity to CI for a ~6.5-week-old pre-1.0 framework (`created_at: 2026-10-14`).

**When to revisit**: Only if Perch commits to shipping native iOS and desktop clients where UI sharing becomes the primary bottleneck—and even then, a bridge-served PWA, Kotlin Multiplatform (KMP), or **hybrid `NshView` embedding (`nsh.aar`)** inside the existing Kotlin Android shell is strictly safer than a full standalone NSH rewrite.

---

## 2. Snapshot of `nsh.dev` (`longbridge/nsh`)

Verified from GitHub API and [`nsh.dev`](https://nsh.dev) documentation on `2026-12-01`:

| Attribute | Observed State |
|---|---|
| Repository | `longbridge/nsh` (Longbridge), Apache-2.0 (`LICENSE-APACHE`) |
| Age & version | Created `2026-10-14` (~6.5 weeks old); latest stable release `v0.7.2` (`2026-11-27`), daily `nightly` (`2026-12-01`) |
| Velocity & traction | 3,725 stars, 280 forks, 54 open issues, 3,823 total issues/PRs (heavy AI-agent PR volume) |
| Architecture | Rust-first native UI engine; UI written in TSX (executed on QuickJS on native, browser JS on web) and/or pure Rust |
| Targets | iOS (UIKit 15+), Android (`android.view.View` + `StaticLayout`, API 26+), macOS (AppKit), Windows (Win32 + Direct2D), Linux (GTK 4), GPUI, Web, TUI |
| Embedding story | Can embed inside existing native apps via `nsh.aar` (`com.longbridge.nsh.NshView`) on Android and `NativeShell.xcframework` (`NshAppView`) on iOS |
| Built-in capabilities useful to Perch | `<Terminal>` (Rust `vte`), `<WebView>` (`android.webkit.WebView` / `WKWebView` with `postMessage`), `<TextView>` (native Markdown), `<Diff>`, virtualized `<List>`, `UrlScheme`, `network()`, `wakeCount()`, `keyboardFrame()`, native `fetch`/`WebSocket`, headless `nsh-testing` |

---

## 3. Snapshot of Current Perch Android Client

Verified in `perch-public` (`5ab554d`, `v0.6.1`):

- **Stack** (`app/app/build.gradle.kts`): Kotlin + Jetpack Compose + Material 3 + OkHttp + `kotlinx.serialization` + Coroutines (`minSdk = 33`, `targetSdk = 36`, `compileSdk = 37`).
- **Codebase size**:
  - **11,553 LOC** production Kotlin (`app/app/src/main/java/`)
  - **7,956 LOC** tests across 63 test files (`app/app/src/test/java/dev/perch/console/`), including Robolectric UI rendering tests, `SecurityPostureTest.kt`, `contracts/*.json` schema/vocabulary contract tests, and live Go `perch-bridge` integration tests
  - Vendored terminal asset (`app/app/src/main/assets/terminal/`): `xterm.js` (478 KB), `index.html` (24 KB), `xterm.css` (7.0 KB), `fit.js` (6.3 KB)
- **Release artifact**: `dist/perch-0.6.1.apk` is **3.2 MB** (universal across ABIs, R8 minified, resource-shrunk).
- **CI** (`.github/workflows/ci.yml`): Runs Go `bridge`/`relay` tests, Node `scripts/terminal-page/*.test.js`, and `./gradlew :app:testDebugUnitTest :app:lintRelease` on standard `ubuntu-latest` runners with no Rust or Android NDK toolchain required.

---

## 4. Head-to-Head Evaluation Against Perch Requirements

### 4.1 Security Posture & Pairing Secret Storage — **HARD BLOCKER**

Perch's core trust boundary rests on keeping the pairing token encrypted on-device and preventing cloud/device extraction:

- **Perch today**:
  - `app/app/src/main/AndroidManifest.xml`: declares `android:allowBackup="false"`, `android:dataExtractionRules="@xml/data_extraction_rules"`, and `android:networkSecurityConfig="@xml/network_security_config"`.
  - `app/app/src/main/res/xml/data_extraction_rules.xml`: explicitly excludes `sharedpref`, `file`, and `database` from both `cloud-backup` and `device-transfer`.
  - `app/app/src/main/res/xml/network_security_config.xml`: documents the private LAN / Tailscale cleartext rationale and prepares for M2 pairing-time certificate pinning.
  - `app/app/src/main/java/dev/perch/console/core/auth/SecureStore.kt`: encrypts the pairing token using 256-bit `AES/GCM/NoPadding` backed by `AndroidKeyStore`.
  - `app/app/src/test/java/dev/perch/console/SecurityPostureTest.kt`: enforces all of these properties on every CI run.
- **NSH (`longbridge/nsh`)**:
  - `crates/nsh-cli/src/android.rs` (lines 1080–1111): generates a fixed `<manifest>` / `<application>` template with **zero support** for `android:allowBackup`, `android:dataExtractionRules`, or `android:networkSecurityConfig` (only boolean `android:usesCleartextTraffic`).
  - `crates/nsh-cli/src/android/library_manifest.rs` (line 358): explicitly strips `<application>` attributes from linked AAR/library manifests (`"its manifest's <application ...> is left out: the application is the app's"`).
  - `Storage` (`https://nsh.dev/modules/nsh.md#storage`): stores plaintext JSON in `files/nsh/<app id>/storage.json`. Neither `nsh` nor `nsh-extra` (`camera`, `location`, `photos`, `push`, `share`, `speech`) provides KeyStore/Keychain encryption.

### 4.2 24/7 Local Watching Service & Actionable Notifications — **HARD BLOCKER**

Perch avoids third-party push relays by keeping a local socket open to the user's computer and letting the user unblock agents directly from the notification shade:

- **Perch today**:
  - `BridgeWatchService.kt` + `AndroidManifest.xml`: `foregroundServiceType="specialUse"` (`PROPERTY_SPECIAL_USE_FGS_SUBTYPE`), surviving Android 15+ `dataSync` 6-hour quotas and restarting via `BootReceiver` (`BOOT_COMPLETED`, `MY_PACKAGE_REPLACED`).
  - `PerchNotifications.kt`: two channels (`perch_decisions` at `IMPORTANCE_HIGH`, `perch_watching` at `IMPORTANCE_MIN`), `setOnlyAlertOnce(true)` so re-syncing does not re-buzz, `VISIBILITY_PRIVATE` on lock screen, `BigTextStyle`, and **Approve / Reject action buttons** routed to `DecisionActionReceiver` without launching the UI.
  - `PerchApp.kt` / `AppContainer.kt`: shares a single authenticated client, outbox, and token state across Activity, Service, and BroadcastReceivers.
- **NSH (`longbridge/nsh`)**:
  - `crates/nsh-platform-android/java/com/longbridge/nsh/Notifications.java`: uses a single channel (`com.longbridge.nsh.notifications`), a single notification ID (`NOTIFICATION_ID = 1`), and supports only `{ id, title, body, silent, sound }` with tap-to-open. No action buttons, no `BroadcastReceiver` dispatch, no `setOnlyAlertOnce`, no `VISIBILITY_PRIVATE`, and no multi-channel importance separation.
  - `nsh.dev/docs/packaging.md`: explicitly documents *"An NSH app has no `Application` class of its own"*.
  - Implementing Perch's service, boot receiver, and notification actions in standalone NSH requires compiling custom Java jars (`javac` -> `d8`), injecting raw `<service>`/`<receiver>` XML via `nsh.json` `android.application`, and maintaining duplicate or JNI-bridged HTTP/WebSocket client + KeyStore token code between background Java components and the Rust/TSX UI.

### 4.3 Terminal Rendering & Non-Invasive Pane Viewer — **MAJOR FRICTION**

- **Perch today**:
  - `TerminalPageView.kt` and `app/app/src/main/assets/terminal/fit.js` drive one vendored `xterm.js` WebView in two modes controlled by `ownSize`:
    1. **Host pane viewer** (`ownSize = false`): preserves the host pane's exact `(cols, rows)` without resizing the remote PTY, computes a fitted font size with a **13 px readable floor**, supports **1x–4x pinch zoom**, and calculates focal-point 2D panning (`panAfterZoom`) so zoomed lines stay under the user's fingers.
    2. **Phone-owned shell** (`ownSize = true`): measures the glass via `fitGrid` (clamped to `20x5`..`500x200`) and emits resize events.
- **NSH (`longbridge/nsh`)**:
  - `crates/nsh-base/src/term/mod.rs` (lines 542–544): `<Terminal>` computes `(cols, rows)` directly from its container bounds (`b.size.width / cw`, `b.size.height / lh`) and emits `TerminalEvent::Resize`. It has no fixed-grid non-invasive zoomable viewer, no pinch-zoom, and no horizontal 2D panning of a wider desktop grid.
  - Keeping Perch's pane-viewing ergonomics in NSH requires either writing a custom Rust/Android terminal view or running the existing `xterm.js` page inside NSH's `<WebView>` (`WebBox.java`), neutralizing the benefit of NSH's native terminal widget.

### 4.4 APK Size & Device Footprint — **SEVERE REGRESSION**

Measured against `dist/perch-0.6.1.apk` and `longbridge/nsh` PR #3800 / PR #3801 (`v0.7.2` hello-world TSX app):

| Artifact / Metric | Perch Kotlin (`v0.6.1`) | NSH `v0.7.2` (Dual ABI) | NSH `v0.7.2` (`arm64-v8a` only) |
|---|---|---|---|
| Release APK download (before PR #3800) | **3.2 MB** (universal) | 89 MB | 53 MB |
| Release APK download (after PR #3800 deflated libs) | **3.2 MB** (universal) | ~41 MB (~13x larger) | ~22 MB (~7x larger) |
| Installed on-device native footprint (`libnsh.so` + APK) | ~3.2 MB APK | ~74 MB (~21 MB APK + 52.9 MB `libnsh.so`) | ~74 MB (~21 MB APK + 52.9 MB `libnsh.so`) |

For a self-hosted developer utility distributed via GitHub Releases APK downloads (`README.md`), jumping from **3.2 MB** to **22–41 MB** download (~74 MB installed) for a baseline hello-world runtime is a substantial regression.

### 4.5 Voice Recording & Transcription — **GAP**

- **Perch today**: `Voice.kt` captures short `.m4a` audio clips via Android `MediaRecorder`, `Transcriber.kt` uploads them directly to the user's configured transcription endpoint (`OkHttp` multipart POST), and the caller deletes the temp file immediately.
- **NSH**: `Sound` is playback-only; `nsh-extra`'s `speech` wraps Android `SpeechRecognizer` (OS/cloud speech-to-text rather than user-keyed private endpoint transcription). File recording still requires custom Java/JNI code.

### 4.6 Deep Links, Network State, UI & Testing — **PARITY / SMALL WINS**

NSH does cover several parts of Perch natively (`UrlScheme` for `perch://pair` with `singleTask`, reactive `network()` state, `wakeCount()`, `keyboardFrame()`, native Markdown `<TextView>`, `fetch` + `WebSocket`, and headless `nsh-testing`). However, Perch already has tested, production-hardened Kotlin implementations for all of these, so parity yields no net gain on Android.

### 4.7 Rewrite Cost, CI Complexity & Ecosystem Risk — **HIGH RISK**

- **Zero-feature rewrite tax**: Rewriting 11,553 LOC + 7,956 LOC of tests pauses product work (such as M2 certificate pinning and multi-host UX) while recreating already-solved Android edge cases (WebView lifecycle, keyboard insets, IME behavior).
- **Toolchain & CI overhead**: Replaces a self-contained Gradle + Go CI job with Rust + Android NDK + `nsh` CLI + manual `javac`/`d8` builds for the remaining Java foreground service/keystore/recording glue.
- **Framework immaturity**: `longbridge/nsh` is ~6.5 weeks old (`v0.7.2`) with rapid daily churn, open dependency hygiene issues (unmaintained `ttf-parser` and vulnerable `rsa` in JS crypto — issue `#3646`), no CLI toolchain pinning yet (issue `#2712`), and open bundle-size work (issue `#1644`).

---

## 5. Better Strategic Options If Perch Expands Beyond Android

1. **Near term (Recommended): Stay on Kotlin + Jetpack Compose**
   - Keep the 3.2 MB APK, `SecurityPostureTest` guarantees, `BridgeWatchService`, actionable notifications, and `xterm.js` terminal fidelity.
   - Invest directly in Perch's roadmap (M2 TLS/cert pinning, multi-host management, transcript/terminal UX).

2. **If desktop or iOS quick access is needed without App Store/desktop packaging overhead: Bridge-served Web / PWA UI**
   - `perch-bridge` already speaks HTTP + WebSocket and Perch already owns battle-tested `xterm.js` + `fit.js` terminal logic. Serving a local-network/Tailscale web console from `perch-bridge` reaches macOS, Linux, Windows, and iOS browsers immediately while leaving the native Android app as the always-on notification console.

3. **If native cross-platform UI sharing becomes a hard requirement**:
   - **Kotlin Multiplatform (KMP) / Compose Multiplatform**: Reuses Perch's existing Kotlin networking, models, state, and contract tests while keeping Android fully native and lightweight, without introducing Rust + QuickJS + JNI.
   - **Hybrid `NshView` embedding (`nsh.aar`)** *(strictly better than standalone NSH if NSH is ever adopted)*: Keep the existing Kotlin app as the host shell (`PerchApp`, `AndroidManifest.xml`, `SecureStore`, `BridgeWatchService`, `BootReceiver`, `DecisionActionReceiver`, `PerchNotifications`, `VoiceRecorder`) and embed NSH screens inside `NshView`. Note that this still adds the ~22–41 MB native runtime weight and requires maintaining a Kotlin <-> NSH host channel.

---

## 6. Re-Evaluation Triggers

Re-open this evaluation only if **all** of the following become true:

1. Perch explicitly commits to shipping native iOS and desktop clients, and separate UI maintenance is a proven bottleneck.
2. `longbridge/nsh` reaches `>= v1.0.0` with toolchain pinning (`#2712`), resolved crypto/dependency advisories (`#3646`), full Android `<application>` security manifest support (`allowBackup`, `dataExtractionRules`, `networkSecurityConfig`), and first-class KeyStore/Keychain secret storage.
3. NSH's single-ABI Android release footprint is substantially reduced or Perch shifts primary Android distribution to Play Store App Bundles (`.aab`).

---

## 7. Verification & Evidence Notes

- All `perch-public` paths, line counts, APK sizes (`dist/perch-0.6.1.apk`), and CI workflows were inspected directly in `perch-public` at commit `5ab554d`.
- All `longbridge/nsh` capabilities, manifest templates, Java/Rust source inspections, open issues, and APK size measurements (PR `#3800`, PR `#3801`) were retrieved from `github.com/longbridge/nsh` and `nsh.dev` on `2026-12-01`.
- **Verification limits**: This is a pure documentation evaluation; no application code or tests were modified, and NSH Android APK sizes/behaviors were taken from `longbridge/nsh` source code and PR `#3800`/`#3801` measurements rather than compiling a standalone NSH prototype on this machine.
