# Android Auto lyric readability — feasibility spike

## Scope and status

- Topic branch: `feature/lyrics-readability`.
- Goal: evaluate a larger, more readable lyric presentation while preserving the already working Spotify / YouTube Music synchronization, track metadata, transport controls and existing Android Auto media compatibility.
- Personal, noncommercial fork; retain upstream LICENSE and NOTICE.
- Status: local Phase 1 baseline passed. Source and API investigation found no supported larger live-lyric playback surface. The parked static-text candidate needs host validation.

## Findings

- `ui/automotive/.../screen/NowPlayingScreen.kt` publishes `MediaMetadataCompat` and `PlaybackStateCompat`. The actual track title/artist/album are separate from the display strings.
- `ui/automotive/.../state/AutomotiveLyricsUiState.kt` maps the shared timing projection into a current lyric line, optional translation and status text. Preserve this mapping and upstream provider/timing ownership.
- The legacy host controls subtitle typography, wrapping and truncation. AALyrics publishes the current line as the display subtitle and any available translation as the display description. The compact and expanded views can render those same fields differently, depending on the host.
- The [templated media guide](https://developer.android.com/training/cars/apps/media) requires a media session and retains the media browser or library service. `MediaPlaybackTemplate` requires Car App API 8. It adds a configurable header, and Car App Library 1.9 adds controls accent color and progress bar styling. The public API exposes no lyric slot or font sizing. `SectionedItemTemplate` organizes media browsing.
- The [parked app guide](https://developer.android.com/training/cars/parked) lists eligible categories for custom parked activities. A lyrics companion does not fit those categories on Android Auto.
- [LongMessageTemplate](https://developer.android.com/reference/androidx/car/app/model/LongMessageTemplate) provides wrapping text with a host-enforced parked-only body and host-controlled typography. The templated media guide does not establish support for a lyrics-details screen. A manually opened, static synthetic-text test remains conditional on media-host support. Treat successful rendering and restriction transitions as separate checks.
- The existing driving media surface must not be changed to an automatically scrolling lyrics page. A larger parked presentation must be explicitly supported by the host. Keep normal track identity intact.

## Remaining host validation

1. Connect an Android Auto phone to the DHU and establish the baseline projection experience.
2. On the target head unit, compare the compact and expanded Now Playing views while parked. Record line height, wrapping and truncation. Check the display or accessibility options offered by that head unit.
3. If the Media host supports a parked-only details prototype, test it in DHU with manually opened, static synthetic text. Verify that the host hides it as restrictions become active and that compact media and synchronization remain available.
4. Keep the legacy integration as the fallback. The existing phone lyrics view gives a larger supported display while parked or for a passenger.

## Acceptance / regression checks for a supported implementation

- Baseline and modified debug APKs build and install independently of the signed upstream release.
- Spotify and YouTube Music track switches, pause/resume, seek, missing lyrics and reconnect scenarios continue to work.
- No stale lyric line or artwork during track transitions; correct title, artist and playback controls remain available.
- Supported host layout and typography verified on DHU and actual vehicle, including the transition out of parked mode.
- Focused automotive unit tests and repository architecture checks pass.
- Do not modify providers, upstream signing keys, release update endpoints, vehicle motion checks or trust restrictions.
- Do not open a PR until implementation and final validation are complete.

## Phase 1 baseline validation, 2026-12-27

- Checkout: `feature/lyrics-readability` from `nabster-tech/AALyrics`, baseline `9ee0cd6`.
- Host: Apple Silicon (`arm64`), macOS 27.2. The initial inventory found no usable JDK, Android SDK, standalone Gradle, Android Studio or ADB.
- Workspace toolchain: Eclipse Temurin 17.0.21.1, the repository's Gradle wrapper 9.6.0, Android API 36 revision 2, Build Tools 36.0.0, command-line tools 22.0 and ADB 37.0.3. JDK and command-line tools archive checksums verified. The CLI setup lives beside the repo at `~/Projects/.aalyrics-dev`; Android Studio is optional.
- `bash scripts/verify-architecture.sh` passed all four checks.
- `./gradlew :app:assembleDebug test --stacktrace --console=plain` passed. Test XML recorded 738 tests across 18 task result directories, with zero failures, errors or skips. The baseline emitted compiler warnings and packaged three native libraries without stripping them.
- APK: `app/build/outputs/apk/debug/app-debug.apk`. Verified with `apksigner` (v2). The package is `io.github.whoxamxl.aalyrics.debug`, label `AALyrics Debug`, version `0.1.0-dev+9ee0cd6`. SHA-256: `285942fe2741f20d068b326fae7c39c833da49c259a30c282399a31df7b515b0`.
- Google DHU 2.0 installed and its native `arm64` executable reported its version and options. ADB started and detected zero devices. APK installation, DHU projection, motion transitions, live Spotify and YouTube Music behavior, and physical vehicle validation remain pending.

### Rebuild and install the baseline

From the checkout, with the workspace toolchain:

```sh
. ../.aalyrics-dev/env.sh
./gradlew :app:assembleDebug test --stacktrace
adb devices -l
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

With the car parked, open **AALyrics Debug** on the phone and grant it Notification Access. Connect Android Auto and select **AALyrics Debug** if the host lists both editions. The signed release can stay installed. Use the app's existing Android Auto compatibility instructions if the sideloaded media app does not appear. In both split view and expanded Now Playing, check Spotify and YouTube Music track changes, pause/resume, seek (when supported), a track with missing synced lyrics, and disconnect/reconnect. Check title and artist separately from lyric text, and watch for stale text after switching tracks. This APK displays the original compact lyric presentation.

## Official references

- https://developer.android.com/training/cars/apps/media
- https://developer.android.com/training/cars/parked
- https://developer.android.com/training/cars/platforms/android-auto
- https://developer.android.com/docs/quality-guidelines/car-app-quality
- https://developer.android.com/reference/androidx/car/app/model/LongMessageTemplate
- https://developer.android.com/training/cars/testing/dhu
