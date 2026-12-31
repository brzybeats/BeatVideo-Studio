# BeatVideo Studio

[![Latest release](https://img.shields.io/github/v/release/brzybeats/BeatVideo-Studio?display_name=tag&sort=semver&label=download)](https://github.com/brzybeats/BeatVideo-Studio/releases/latest)
[![Windows](https://img.shields.io/badge/platform-Windows%20x64-111210?logo=windows&logoColor=d4ff00)](https://github.com/brzybeats/BeatVideo-Studio/releases/latest)
[![License](https://img.shields.io/badge/license-proprietary-red)](LICENSE)

**BeatVideo Studio** is a Windows desktop app for turning a music track and cover art into a finished beat video and publishing it to YouTube.

> Built for beatmakers who want to create, schedule and publish without jumping between several tools.

## Download

**[Download the latest Windows x64 release](https://github.com/brzybeats/BeatVideo-Studio/releases/latest)**

The public release contains a self-contained installer. It installs BeatVideo Studio and its FFmpeg components into the folder you choose. FFmpeg is not added to the system `PATH` and is not installed as a separate system application.

## Features

- Export a still-image music video to MP4.
- Resolution presets from 720p to 4K.
- 24, 30 and 60 FPS output.
- Local audio and cover-art drag-and-drop.
- YouTube OAuth sign-in and multi-channel support.
- Named metadata templates with the `{beat}` variable.
- Queue publishing for different channels.
- Scheduled YouTube publication.
- Upload history and channel statistics.
- Automatic draft recovery after restart.
- Signed update verification through GitHub Releases.
- Light and dark themes with the BeatVideo visual style.

## Installation

1. Download `BeatVideo-Setup-*.exe` from the latest release.
2. Run the installer and choose an installation folder.
3. Choose whether to create a desktop shortcut.
4. Start BeatVideo Studio from the installed folder or shortcut.

Windows SmartScreen may show a warning for a new unsigned build. The SHA-256 checksum and release assets are available on the GitHub release page. Do not download binaries from unofficial mirrors.

## YouTube setup

The first YouTube connection uses a Google OAuth Desktop client configured by the publisher. The JSON file is used only while preparing a distributable build; end users sign in through Google in the app and do not need that JSON.

For extended Analytics mode, enable **YouTube Analytics API** in the Google Cloud project and grant:

```text
https://www.googleapis.com/auth/yt-analytics.readonly
```

## Data and privacy

- YouTube tokens and local account data stay on the user's Windows machine.
- Projects, templates, queue data and history are stored locally.
- BeatVideo does not upload media anywhere except the services the user explicitly selects.
- Never commit OAuth JSON files, signing keys, tokens or `.sig` files from private test builds.

## Support

- [Report a bug](https://github.com/brzybeats/BeatVideo-Studio/issues/new?template=bug_report.md)
- [Request a feature](https://github.com/brzybeats/BeatVideo-Studio/issues/new?template=feature_request.md)
- Read [SUPPORT.md](SUPPORT.md) before opening an issue.
- For security issues, follow [SECURITY.md](SECURITY.md) and do not open a public issue.

## License

BeatVideo Studio is proprietary software. The source code and binaries are not licensed for redistribution, modification or reverse engineering unless the copyright holder gives written permission. See [LICENSE](LICENSE).

FFmpeg components bundled with the installer are distributed under their applicable FFmpeg build licenses. See the `licenses` directory installed with the application and the release notes.
