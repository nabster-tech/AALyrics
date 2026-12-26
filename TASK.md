# Android Auto lyric readability — feasibility spike

## Scope and status

- Topic branch: `feature/lyrics-readability`.
- Goal: evaluate a larger, more readable lyric presentation while preserving the already working Spotify / YouTube Music synchronization, track metadata, transport controls and existing Android Auto media compatibility.
- Personal, noncommercial fork; retain upstream LICENSE and NOTICE.
- Status: source/API audit completed; runtime implementation and device validation not started.

## Findings

- `ui/automotive/.../screen/NowPlayingScreen.kt` publishes `MediaMetadataCompat` and `PlaybackStateCompat`. The actual track title/artist/album are separate from the display strings.
- `ui/automotive/.../state/AutomotiveLyricsUiState.kt` maps the shared timing projection into a current lyric line, optional translation and status text. Preserve this mapping and upstream provider/timing ownership.
- The legacy Android Auto host chooses the typography and final text bounds. A subtitle font-size change in Compose will not affect the car's media screen.
- The upstream `docs/ANDROID_AUTO_MEDIA_STRATEGY.md` proposes Car App Library templated media while retaining the legacy service. The MediaPlaybackTemplate still delegates media information and controls to the host; migration alone does not establish lyric-font control.
- Android Auto's parked application categories are limited. Do not declare an inaccurate category or remove host restrictions to obtain a custom surface.
- LongMessageTemplate has a host-enforced parked-only body and may be researched as a static, manually opened text/details prototype if the Media category and target host support it. This is not evidence of larger fonts or live karaoke support.
- The existing driving media surface must not be changed to an automatically scrolling lyrics page. A larger parked presentation must be explicitly supported by the host. Keep normal track identity intact.

## Next checkpoint — validation prerequisites

1. Establish a runnable Android SDK 36 / JDK 17 environment and Android Auto Desktop Head Unit (DHU).
2. Build and run the baseline debug APK, keeping its existing separate debug application ID; do not overwrite the user's installed release APK.
3. Compare the legacy dashboard and expanded media views on the target car. Check its native display/accessibility options and determine which dimensions the host applies.
4. In DHU, evaluate a supported parked-only details template using synthetic text, then verify the host hides its body when moving. Do not ship this experiment as a live car-screen feature until category compatibility and safety behavior have been established.
5. If a genuinely supported larger parked display is available, implement it with the shared timing and media boundaries; otherwise retain the legacy integration and document the limitation. A passenger-device display remains an optional alternative.

## Acceptance / regression checks for a supported implementation

- Baseline and modified debug APKs build and install independently of the signed upstream release.
- Spotify and YouTube Music track switches, pause/resume, seek, missing lyrics and reconnect scenarios continue to work.
- No stale lyric line or artwork during track transitions; correct title, artist and playback controls remain available.
- Supported host layout and typography verified on DHU and actual vehicle, including the transition out of parked mode.
- Focused automotive unit tests and repository architecture checks pass.
- Do not modify providers, upstream signing keys, release update endpoints, vehicle motion checks or trust restrictions.
- Do not open a PR until implementation and final validation are complete.

## Environment limitations for this checkpoint

The connected GitHub repository is writable. The current execution environment has Java but no discovered Android SDK/adb; the direct repository checkout also failed TLS certificate verification. No build, installation or head-unit test has been performed. Do not disable TLS verification to work around checkout failures.

## Official references

- https://developer.android.com/training/cars/apps/media
- https://developer.android.com/training/cars/parked
- https://developer.android.com/training/cars/platforms/android-auto
- https://developer.android.com/docs/quality-guidelines/car-app-quality
- https://developer.android.com/reference/androidx/car/app/model/LongMessageTemplate
