# Swarr

<div align="center">
  <img src="assets/swarr-logo.svg" alt="Swarr logo" width="120" />

  <h3>Your music. Your space. Your sound.</h3>
  <p>An Android music experience built around discovery, playback, lyrics, personalisation, and listening together.</p>

  <p>
    <a href="https://github.com/prxshxnt-dev/Swarr/releases"><img src="https://img.shields.io/github/v/release/prxshxnt-dev/Swarr?display_name=tag&color=7c3aed" alt="Latest release" /></a>
    <a href="https://github.com/prxshxnt-dev/Swarr/blob/main/LICENSE"><img src="https://img.shields.io/github/license/prxshxnt-dev/Swarr" alt="GPL-3.0 license" /></a>
    <a href="https://github.com/prxshxnt-dev/Swarr/actions/workflows/android-build.yml"><img src="https://img.shields.io/github/actions/workflow/status/prxshxnt-dev/Swarr/android-build.yml?branch=main&label=Android%20CI" alt="Android CI" /></a>
    <a href="https://github.com/prxshxnt-dev/Swarr/stargazers"><img src="https://img.shields.io/github/stars/prxshxnt-dev/Swarr?style=flat" alt="GitHub stars" /></a>
  </p>

  <p>
    <a href="https://github.com/prxshxnt-dev/Swarr/releases">Download Swarr</a> ·
    <a href="#features">Explore features</a> ·
    <a href="#build-from-source">Build from source</a> ·
    <a href="https://github.com/prxshxnt-dev/Swarr/issues">Report an issue</a>
  </p>
</div>

---

Swarr is an independently branded Android music client focused on making everyday listening feel personal. Explore music and related content, manage your playback, follow synchronized lyrics, customise the player, and connect compatible devices.

This repository contains the Android application, shared modules, playback and lyrics components, provider integrations, build configuration, and the Cloudflare backend used by **Listen Together**.

> **App identity:** `com.swarr.com` · **Source version:** `1.5` (`versionCode 172`)  
> Debug builds use the separate application ID `com.swarr.com.debug`.

## Contents

- [Features](#features)
- [Screenshots](#screenshots)
- [Swarr experiences](#swarr-experiences)
- [Roadmap and Swarr Plus vision](#roadmap-and-swarr-plus-vision)
- [Download and install](#download-and-install)
- [Build from source](#build-from-source)
- [Build variants](#build-variants)
- [Listen Together backend](#listen-together-backend)
- [Project structure](#project-structure)
- [Configuration and security](#configuration-and-security)
- [Updates and package compatibility](#updates-and-package-compatibility)
- [Contributing](#contributing)
- [Credits and acknowledgements](#credits-and-acknowledgements)
- [License](#license)

## Features

Swarr brings multiple parts of the listening experience into one Android app.

| Experience | What it offers |
| --- | --- |
| **Discover** | Search and browse music, charts, moods, genres, podcasts, and related content from supported providers. |
| **Listen** | Background playback, queue management, crossfade, audio/video switching, and offline downloads where supported by the source. |
| **Sing along** | Synchronized and word-timed lyrics, multiple lyric display styles, and optional translation providers. |
| **Make it yours** | Material You styling, player layouts, interface density, artwork options, and playback preferences. |
| **Understand your taste** | Listening history, recommendations, listening summaries, and Swarr Brain insights where configured services are available. |
| **Connect devices** | Swarr Connect supports local-network pairing and playback handoff with a compatible Swarr Desktop client. |
| **Listen together** | A room-based, real-time listening experience with room codes, join requests, host controls, playback events, and chat. |

Additional integrations include music recognition, animated artwork and canvas providers, USB audio support, system media controls, Bluetooth playback handling, and Google Cast in the GMS build.

**Availability note:** Features can vary by build variant, device, provider configuration, and third-party service availability. Streaming, downloads, lyrics, and other provider-based features are subject to the relevant providers' terms, regional availability, and content rights.

## Screenshots

<div align="center">
  <img src="Screenshots/Home.png" alt="Swarr home and discovery screen" width="245" />
  <img src="Screenshots/Material%20you%20music%20page.png" alt="Swarr now playing screen" width="245" />
  <img src="Screenshots/lyrics.png" alt="Swarr synchronized lyrics screen" width="245" />
</div>

## Swarr experiences

### Listen Together

Listen Together is designed for shared listening sessions. A host creates a room and shares its room code; guests request to join, and the host can approve or reject those requests. The backend coordinates room state and relays supported playback and room events.

The Cloudflare Worker staging environment is deployed and its health endpoint responds successfully. Automated Worker type-checking and integration tests have passed. **Real-world multi-device playback validation is still in progress**, so the staging service should not be treated as a production service.

- Backend implementation: [cloudflare/listen-together](cloudflare/listen-together/)
- Staging health check: [Open health endpoint](https://swarr-listen-together-staging.meinkxun.workers.dev/health)
- WebSocket staging endpoint: `wss://swarr-listen-together-staging.meinkxun.workers.dev/ws`
- Android server selection: **Settings → Listen Together → Choose Server**

The staging URL is for testing only. The app's existing production/default Listen Together endpoint has not been replaced.

### Swarr Connect

Swarr Connect pairs Swarr on Android with a compatible Swarr Desktop client over a local network. Its documented capabilities include device pairing, playback handoff, remote playback control, and supported library/account progress synchronisation.

Read the [Swarr Connect guide](docs/SWARR_CONNECT.md) for setup and usage details.

## Roadmap and Swarr Plus vision

Swarr's longer-term direction is to make the listening experience more personal while keeping the core experience accessible.

Ideas being explored include:

- **Clean Audio modes:** additional listening and audio-processing profiles.
- **Deeper customisation:** more ways to personalise the player, appearance, and listening environment.
- **Swarr Marketplace:** a place to discover compatible themes, visual experiences, and community-created customisations.
- **Expanded listening intelligence:** richer listening insights and recommendation controls.

These are roadmap ideas, not a promise that every item is available in the current APK.

A possible Swarr Plus pricing model discussed for a future launch is:

| Plan concept | Indicative price |
| --- | ---: |
| Monthly | ₹49 |
| Yearly | ₹399 |
| Lifetime | ₹999 |

**The plans and prices above are proposed, not currently advertised as purchasable subscriptions.** Final availability, benefits, and pricing may change before launch.

## Download and install

Get published builds from **[GitHub Releases](https://github.com/prxshxnt-dev/Swarr/releases)**.

Before installing:

1. Read the release notes for the version and build variant.
2. Check whether the release is a production or debug build.
3. Back up important local data before changing from an older package identity.
4. Install production updates using an APK signed with the same trusted certificate as the installed production app.

| Build | Application ID | Intended use |
| --- | --- | --- |
| Production release | `com.swarr.com` | Normal installation and supported in-place updates |
| Debug | `com.swarr.com.debug` | Development and testing; installs as a separate app |

## Build from source

### Requirements

- Android Studio with a compatible Android SDK
- JDK 21
- Android SDK platform and build-tools required by the project
- Android NDK version configured in `app/build.gradle.kts`
- Git

### 1. Clone the repository

```bash
git clone https://github.com/prxshxnt-dev/Swarr.git
cd Swarr
```

### 2. Configure the Android SDK

Create `local.properties` in the project root and set the SDK path:

```properties
sdk.dir=/absolute/path/to/Android/Sdk
```

On Windows, the SDK is commonly located at:

```text
%LOCALAPPDATA%\\Android\\Sdk
```

Keep `local.properties` on your machine; do not commit it.

### 3. Build the universal FOSS debug APK

**macOS / Linux**

```bash
./gradlew :app:assembleUniversalFossDebug
```

**Windows PowerShell**

```powershell
.\\gradlew.bat :app:assembleUniversalFossDebug
```

The APK is generated at:

```text
app/build/outputs/apk/universalFoss/debug/app-universal-foss-debug.apk
```

### 4. Run unit tests

**macOS / Linux**

```bash
./gradlew :app:testUniversalFossDebugUnitTest
```

**Windows PowerShell**

```powershell
.\\gradlew.bat :app:testUniversalFossDebugUnitTest
```

For additional setup, optional integrations, and troubleshooting, see [SETUP.md](SETUP.md).

## Build variants

Swarr has ABI and service-integration build dimensions. The universal variants are a convenient starting point for development.

| Variant | Purpose | Notes |
| --- | --- | --- |
| `UniversalFossDebug` | Local development and testing | FOSS build; does not require Google Play Services |
| `UniversalFossRelease` | FOSS distribution | Requires release signing configuration for a distributable production APK |
| `UniversalGmsDebug` | Development with Google services | Uses Google Play Services integrations; matching Firebase configuration is needed when Firebase is enabled |
| `UniversalGmsRelease` | GMS distribution | Uses Google services integrations and requires appropriate release signing credentials |

Debug variants append `.debug` to the application ID. Release variants use `com.swarr.com`.

## Listen Together backend

The Cloudflare backend lives in `cloudflare/listen-together/`.

**Architecture at a glance**

- **Cloudflare Worker:** entry point, health endpoint, and WebSocket routing.
- **ClientSession Durable Object:** manages client WebSocket sessions.
- **ListenTogetherRoom Durable Object:** coordinates room membership, permissions, and shared room state.
- **RateLimiter Durable Object:** applies application-level request throttling.

The current Android compatibility path uses JSON WebSocket messages. Protobuf frames are not supported by this Worker version.

### Validate the Worker locally

From the backend directory:

```bash
cd cloudflare/listen-together
npm install --legacy-peer-deps
npm run typecheck
npm test
npm run dev
```

### Deployment environments

The staging Worker is separate from the app's existing production/default endpoint. Do not change the Android default endpoint or deploy this Worker as production without completing multi-device validation and a separately reviewed rollout.

See the [backend README](cloudflare/listen-together/README.md) for protocol compatibility, Cloudflare bindings, tests, architecture, and rollout notes.

## Project structure

| Path | Responsibility |
| --- | --- |
| `app/` | Android application, manifest, resources, screens, and app integrations |
| `core/`, `domain/`, `playback/` | Shared application, domain, and playback layers |
| `lyrics/`, `betterlyrics/`, `lrclib/`, `paxsenixlyrics/` | Lyrics functionality and provider implementations |
| `innertube/`, `youlyplus/`, `kugou/`, `simpmusic/` | Music-service and provider integrations |
| `canvas/`, `swarrcanvas/`, `applecanvas/` | Animated artwork and canvas providers |
| `audio-dsp/`, `dsp-core/`, `usbaudio/` | Audio processing and device-audio support |
| `cloudflare/listen-together/` | Listen Together Cloudflare Worker and Durable Objects |
| `docs/` | Feature, integration, and compatibility documentation |
| `fastlane/` | Android store metadata |
| `scripts/` | Development and maintenance scripts |
| `gradle/` | Gradle wrapper and dependency/version configuration |

## Configuration and security

Some integrations are optional and require local configuration.

- **Firebase:** to enable Firebase analytics or crash reporting, register the exact Android application ID in Firebase and place the matching `google-services.json` in `app/`. The FOSS build can be built without this file.
- **Release signing:** configure a release keystore and credentials outside source control.
- **AI translation:** optional provider configuration is available in **Settings → AI Settings**. A provider may require its own API key and endpoint.
- **Other providers:** some integrations may require separate credentials or service availability; check [SETUP.md](SETUP.md).

Never commit `local.properties`, Firebase configuration containing private project details, signing keys, API secrets, access tokens, or passwords. Use GitHub Actions secrets for CI credentials. If a credential is accidentally committed, revoke or rotate it; deleting it from the latest commit alone is not sufficient.

## Updates and package compatibility

The in-app updater checks the [Swarr GitHub Releases page](https://github.com/prxshxnt-dev/Swarr/releases). Before handing an APK to Android's package installer, it validates the release asset's SHA-256 digest, expected package identity, and trusted signing certificate.

For an APK to qualify as a production OTA update, it must:

1. Use the production application ID `com.swarr.com`.
2. Be signed with the same trusted certificate as the installed production app.
3. Have a higher Android `versionCode` than the installed app.

Do not publish debug-signed APKs as production updates. Package or signing-certificate mismatches are rejected rather than treated as normal updates.

### Moving from older Swarr/Echo-based package IDs

The production application ID is `com.swarr.com`. Android treats this as a different application from older installations that used `swarr.prashant`; installing it does not automatically migrate private app data.

- Back up or export important playlists and data before switching package identities.
- Android keeps private app data scoped to each application ID.
- An APK signed with a different certificate cannot update an existing installation in place.
- The historical Kotlin namespace `echo.music.iad1tya` is retained for source and integration compatibility. It is not the installed Android application ID or the Swarr product name.

See [REBRANDING_COMPATIBILITY.md](docs/REBRANDING_COMPATIBILITY.md) before changing compatibility-sensitive identifiers.

## Contributing

Bug reports, focused fixes, documentation improvements, and feature contributions are welcome.

Before opening a pull request:

1. Read [CONTRIBUTING.md](CONTRIBUTING.md) and the [Code of Conduct](CODE_OF_CONDUCT.md).
2. Describe the affected behaviour and include reliable reproduction steps for bugs.
3. Preserve playback, stored data, package compatibility, and provider integrations unless the change explicitly addresses them.
4. Run the relevant tests and build task.
5. Include screenshots or a short recording for user-interface changes.

Report security issues privately using [SECURITY.md](SECURITY.md), not a public issue.

## Credits and acknowledgements

Swarr is maintained by:

- **Prashant** — [GitHub](https://github.com/prxshxnt-dev)
- **Sachit** — [GitHub](https://github.com/sachit1751-art)

Swarr builds on the work of the open-source Android music community, including the upstream Echo Music project and the libraries and projects referenced throughout this repository. Upstream names and identifiers are retained only where needed for provenance, compatibility, and licensing attribution. Original copyright notices and license terms remain applicable.

## License

Swarr is distributed under the **GNU General Public License v3.0**. See [LICENSE](LICENSE) for the complete license text.
