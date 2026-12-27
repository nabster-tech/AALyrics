# Android Auto lyric readability — feasibility spike

## Scope and status

- Topic branch: `feature/lyrics-readability`.
- Goal: evaluate a larger, more readable lyric presentation while preserving the already working Spotify / YouTube Music synchronization, track metadata, transport controls and existing Android Auto media compatibility.
- Required use case: a passenger reading along while the car is moving, using the shared Android Auto screen.
- Personal, noncommercial fork; retain upstream LICENSE and NOTICE.
- Status: local Phase 1 baseline passed. The standard media subtitle is the available in-motion surface. The API investigation found no supported app-controlled way to enlarge it on the shared display.

## Findings

- `ui/automotive/.../screen/NowPlayingScreen.kt` publishes `MediaMetadataCompat` and `PlaybackStateCompat`. The actual track title/artist/album are separate from the display strings.
- `ui/automotive/.../state/AutomotiveLyricsUiState.kt` maps the shared timing projection into a current lyric line, optional translation and status text. Preserve this mapping and upstream provider/timing ownership.
- The legacy host controls subtitle typography, wrapping and truncation. AALyrics publishes the current line as the display subtitle and any available translation as the display description. The compact and expanded views can render those same fields differently, depending on the host.
- The [templated media guide](https://developer.android.com/training/cars/apps/media) requires a media session and retains the media browser or library service. `MediaPlaybackTemplate` requires Car App API 8. It adds a configurable header, and Car App Library 1.9 adds controls accent color and progress bar styling. The public API exposes no lyric slot or font sizing. `SectionedItemTemplate` organizes media browsing.
- The [parked app guide](https://developer.android.com/training/cars/parked) lists eligible categories for custom parked activities. A lyrics companion does not fit those categories on Android Auto.
- [LongMessageTemplate](https://developer.android.com/reference/androidx/car/app/model/LongMessageTemplate) provides wrapping text with a host-enforced parked-only body. It cannot satisfy the in-motion requirement.
- The shared Android Auto display uses the host's driving restrictions for everyone viewing it. Android Automotive OS can apply different restrictions to a distinct passenger display. See the [Android Automotive OS overview](https://developer.android.com/training/cars/platforms/automotive-os).
- The existing driving media surface must not be changed to an automatically scrolling lyrics page. A larger parked presentation must be explicitly supported by the host. Keep normal track identity intact.

## Honda Elevate display checks

- The target vehicle is a Honda Elevate with wireless and USB Android Auto. Honda's [connection guide](https://www.hondacarindia.com/technology/androidauto-steps) describes both transports. The documentation reviewed did not identify a Honda setting for Android Auto subtitle size.
- [Android Auto accessibility](https://support.google.com/androidauto/answer/16344664) supports the phone's Bold text and, where available, Outline text settings. Compare the lyric on the same view before and after enabling one of them. These settings change weight or contrast.
- Whole-interface display density is a candidate for a larger subtitle. [Carsifi](https://carsifi.com/) documents a DPI setting for its wired-to-wireless Android Auto adapter. Check compatibility with the Elevate's USB data port before purchasing. [AAWireless](https://www.aawireless.io/en/products) excludes cars with built-in wireless Android Auto in its current compatibility guidance.
- With a compatible adapter, compare the default density with a modest increase on the same screen and track while parked. Compare actual letter height as well as wrapping and control visibility, then have the passenger check updates during normal driving. Google documents density control in the [Desktop Head Unit](https://developer.android.com/training/cars/testing/dhu#configure-the-dhu) for an initial lab comparison. ADB detected zero phones during this follow-up, so neither effect has been tested.

## Remaining host validation

1. Connect an Android Auto phone to the DHU and establish the baseline projection experience.
2. On the target head unit, compare the compact and expanded Now Playing views while parked. Record line height, wrapping and truncation. If the head unit offers display scaling or accessibility settings for projected apps, check whether they affect the subtitle.
3. Check the same views in DHU with driving restrictions activated. On the vehicle, have the passenger check lyric continuity and readability once the car is moving. Compare behavior across track changes, pause/resume, seek, missing lyrics and reconnects.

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
- Follow-up checks for the passenger requirement passed. The existing demand-gate and phone lyrics-mapper suites reported 39 passing cases, and the automotive suite reported 20. The architecture checks also passed. These checks validate app logic. Rendering and legibility under driving restrictions require a host.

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
