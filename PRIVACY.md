# Privacy Notice · Lyrii Taskbar Lyrics

**Applies to:** `v0.17.0` (Windows x64)
**Effective:** 2026-12-20

**English** · [简体中文](PRIVACY.zh-CN.md)

This is a plain-language explanation for the app, not legal advice. Lyrii Taskbar Lyrics is a local desktop tool: it needs no account and contains no telemetry, advertising SDKs, or auto-update service.

## 1. Data handled on your device

| Data | Purpose | Does it leave your device? |
|---|---|---|
| Current Windows media-session information such as title, artist, album, duration, playback state, and position | Decide whether music is playing, display lyrics, and time auto-alignment | Only the fields needed for an online lyric query are sent, as described below |
| System output audio captured through WASAPI loopback | Render the spectrum locally or estimate a timing offset for the current lyrics | No. It is not written to an audio file, uploaded, or obtained through a microphone request |
| CPU, memory, GPU, and VRAM readings | Show the hardware metrics you selected | No |
| Font, colour, spacing, switches, interface language, and per-track lyric offsets | Preserve your appearance and synchronisation choices | No |
| Lyric search results and manually imported LRC files | Cache lyrics, support revisiting them, and avoid duplicate requests | Stored only on this computer |

The app does not log in to any music platform and does not read your platform passwords. Hardware monitoring is off by default. The spectrum and local audio alignment run only when enabled, lyrics are visible, and playback is active as appropriate.

## 2. Network requests

**Lyric search and retrieval require the internet.** When no usable local lyric is available, the app uses the current track information to search several lyric providers for a better match. This version limits the app's own lyric-search requests to:

- NetEase Cloud Music
- QQ Music
- Kugou Music
- LRCLIB

Requests can include the song **title, artist, album, duration, search terms**, and a candidate identifier returned by the provider so that its lyric can be fetched. Upstream requests can include standard headers needed by the provider. As with any HTTPS/HTTP request, the third-party server can also observe your IP address, connection time, and ordinary request metadata.

This version contains no active search source for Spotify, Apple Music, Qishui Music, Musixmatch, or the AMLL TTML DB. A module may exist in a dependency without being selected by this app; that does not mean the app sends requests to it. If sources change in a later version, this notice will be updated.

Third-party platforms independently control their services and logs under their own terms and privacy policies. Lyrii does not control them, cannot guarantee access, and does not imply any platform endorses this third-party client.

**Optional Support link.** A low-prominence **Support / 支持开发者** entry in the settings footer is an ordinary link, not an app network call. Lyrii does not contact the support site in the background, on startup, or as part of playback. Only if you choose to click it, the app asks Windows to open `https://gengleida.cn/support/` in your default browser. That separate website is governed by its own terms and privacy policy; like any web visit, it can see your IP address, browser information, and ordinary request metadata. The app does not attach your track information, audio, settings, or local data to that browser launch. The link is optional and is not needed to use any feature.

## 3. Local storage

On Windows, app data is stored in:

`%APPDATA%\taskbar-lyrics`

It can contain preferences (including the selected interface language), lyric caches, copies of manually imported lyrics, per-track offsets, and necessary internal state. These are local files; the app does not upload them to a developer-operated server.

To remove local data, first exit the app from its tray menu, then delete that directory (and the executable you chose). If you want no network traffic, disconnect the device from the internet while using the app, or keep a local LRC at hand; without a local lyric and without internet access, the app can display only the track information that is available.

## 4. Collection, sharing, and tracking

Based on inspection of this version's source:

- Lyrii has no first-party account system, analytics backend, behavioural profiling, crash upload, or advertising component.
- There is no automatic update check. Upgrading is a manual download that you choose.
- The app does not read personal files belonging to other applications. Lyric lookup handles the current track metadata and your explicit import operations.
- Apart from the necessary queries sent to the lyric providers above, the app does not sell or share your track information, audio, or hardware readings with the developer or advertisers. The optional support link is opened only at your request and does not transmit track or hardware information.
- The interface-language choice is stored locally in your configuration; changing it does not contact a translation service.

If a later version adds telemetry, error reporting, or another networked component, the release notes should say so and this document should be updated.

## 5. Security and links

Preview downloads are distributed through GitHub Releases. Lyric endpoints and the optional support website are operated separately from the app. Protect your GitHub account, download only from the official Release, and verify the published SHA-256 hash. Visiting a third-party website is governed by that site's privacy policy.

## 6. Questions and changes

For questions about this notice or a particular data flow, contact the project through [GitHub Issues](https://github.com/yayan-web/taskbar-lyrics/issues). Do not post personal tokens, cookies, or private files in a public issue.

This notice is updated with releases. Internal configuration and cache formats may change while the app is in preview, but material changes to how data is used should be disclosed here and in the release notes.
