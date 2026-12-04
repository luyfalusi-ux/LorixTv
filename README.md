# LorixTV

**Turn your Windows PC into a Smart TV entertainment hub.**

LorixTV is a Windows desktop media center built with Electron. It brings online catalogs, compatible add-ons, streaming-service shortcuts, and your own local video library into a TV-friendly interface. Connect your PC to a television or monitor over HDMI and control the experience with a keyboard, compatible remote, or your smartphone.

> **Platform:** Windows 10/11 (x64). LorixTV is installed on a Windows PC; it is not a native Samsung Tizen app. HDMI-CEC remote support depends on the PC and HDMI hardware. A USB remote or the mobile web remote can be used where CEC is unavailable.

## Features

- **TV-friendly interface** — fullscreen navigation, cinematic home screen, movie and series pages, carousels, and keyboard/remote focus support.
- **Movies and series discovery** — online catalogs and metadata from configured compatible add-ons and TMDB integration.
- **Continue Watching** — saved playback progress for supported online streams and local media.
- **Local media library** — scan multiple folders and browse supported local video files in a dedicated Downloads section.
- **Library separation** — local video files remain in Downloads and are not mixed into online Home, Movies, Series, Search, or Top 10 catalog views.
- **Smartphone remote** — pair using a QR code and PIN; use the touchpad, directional controls, playback buttons, volume, subtitles, fullscreen, search, and phone keyboard input.
- **Add-on support** — compatible Stremio HTTP Add-ons and declarative Lorica JSON manifests over HTTPS. Third-party executable JavaScript/Node code is not run.
- **Subtitles** — compatible subtitle add-ons and OpenSubtitles integration, with language preference and synchronization offset settings. External API credentials may be required.
- **Regional streaming information** — TMDB provider listings for a selected region, with links to official provider destinations. Listings do not guarantee title-level availability or subscription entitlement.
- **Automatic updates** — checks the configured public GitHub Releases feed and lets the user choose when to download and install an update.
- **Performance profiles** — High PC mode and a reduced-effects Low PC mode for older computers.
- **Profiles and parental controls** — local profiles, Kids Mode, and PIN-protected settings where supported.

## Install and run from source

### Requirements

- Windows 10 or Windows 11, 64-bit
- Node.js 22 LTS
- Internet connection for dependency installation and online integrations

### Development

```bat
npm install
npm test
npm start
```

### Build the Windows installer

Run `BUILD-WINDOWS.bat` from the project directory on a Windows PC. The script installs/checks dependencies, runs the project checks, and builds the NSIS installer.

Expected output:

```text
dist\LorixTv-Setup.exe
```

The installer is per-user by default and offers an installation-directory choice. Build output is intentionally excluded from Git by `.gitignore`; publish release artifacts through GitHub Releases instead of committing them to the source repository.

## Automatic updates

The application is preconfigured to use the public repository:

- Repository: <https://github.com/luyfalusi-ux/LorixTv>
- Releases: <https://github.com/luyfalusi-ux/LorixTv/releases>

To publish a release:

1. Commit and push the source code to the repository.
2. Ensure the GitHub Actions workflow under `.github/workflows/` is present and enabled.
3. Push a version tag matching `v*` (for example, `v3.3.2`) to trigger the Windows release workflow.
4. Confirm the GitHub Release contains `LorixTv-Setup.exe` and `latest.yml`.

The updater checks after startup and periodically thereafter. Users choose whether to download an available update and confirm installation/restart. The update feed will not deliver updates until a valid GitHub Release with the expected assets has been published.

## Add-ons, streaming services, and media compatibility

- Add-ons must use supported HTTPS manifest/protocol formats and provide media URLs and formats the installed playback engine can handle.
- Not every third-party add-on, authentication flow, codec, container, or streaming host is supported. DRM-protected sources are not decrypted or bypassed.
- Netflix, Disney+, Max, Prime Video, and similar subscription services are opened through their official destinations when available. Users need their own accounts and subscriptions.
- TMDB search and regional provider information require the relevant catalog integration and a valid API token.
- OpenSubtitles search/download requires its integration and a valid API key. Compatible community subtitle add-ons may require their own configuration.
- Playback depends on Chromium codec support, installed dependencies, source-server behavior, and the media format. Test authorized sources and local files on the target Windows device before distributing a build.

## Security and privacy notes

LorixTV uses Electron with isolated renderer processes and a controlled preload/IPC bridge. Add-on manifests and media endpoints are restricted to supported HTTPS flows; arbitrary third-party executable add-on code is not executed. Do not commit API keys, passwords, signing certificates, tokens, or personal configuration files to the repository. Review permissions and third-party integrations before use.

## Contributing and redistribution

LorixTV is proprietary software. Public visibility of this repository does **not** grant permission to copy, modify, redistribute, sublicense, sell, or create derivative works. See [`LICENSE`](LICENSE) for the applicable terms. No contribution is accepted as a grant of rights unless separately agreed in writing by the copyright owner.

## Project information

- Product: LorixTV
- Package version in this source tree: `3.3.2`
- Publisher: Lorica
- Copyright: © 2026 Lorica. All rights reserved.
- Repository: <https://github.com/luyfalusi-ux/LorixTv>

## Disclaimer

LorixTV is a media-center application. It does not provide subscriptions to third-party services and does not guarantee the availability, legality, quality, or continued operation of third-party catalogs, add-ons, streams, metadata, or subtitles. Users are responsible for ensuring that their use of media sources complies with applicable law and the terms of the relevant services.
