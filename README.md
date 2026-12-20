# Lyrii · Taskbar Lyrics

### Small on purpose. Synced lyrics for your Windows 11 taskbar — without the weight.

**English** · [简体中文](README.zh-CN.md)

> [!IMPORTANT]
> The current public release is **v0.17.2**, for Windows 11 x64. It is a small, unsigned, portable binary preview: the source code is not public. The earlier `v0.13.0-demo.1` prerelease remains available for reference.

![Lyrii's light settings window in English](demo-settings.png)

<sub>An actual Lyrii settings window in English. The screenshot is cropped to the app and contains no tray icons, clock, other apps, or personal information.</sub>

## Lightweight by design

No dashboard. No account wall. No kitchen-sink interface. Lyrii is a focused Win32 app written in Rust: a lyric line, an optional spark of motion, and the few system readings you actually ask for.

| Footprint | What that means |
|---:|---|
| **~7.3 MB** | One native portable executable — `7,344,128` bytes on disk in v0.17.2 |
| **No Electron** | No bundled browser engine, Node.js, or Python runtime |
| **No clutter** | Lyrics are the core feature. Spectrum and hardware readouts are opt-in and off by default |
| **No bloatware behavior** | No installer, background service, auto-updater, ads, account login, or telemetry |

The interface is intentionally limited to what belongs in a taskbar: a clearly readable lyric viewport, compact placement, and settings that stay out of the way until you need them.

## What's new in v0.17.2

This update keeps lyrics aligned with QQ Music when Lyrii is in the background, chooses the right media session more reliably, and makes the optional spectrum recover from interrupted audio capture.

- **QQ Music background sync (0.17.2)** — QQ Music can report *Playing* through Windows media controls while leaving its media timeline at zero. Lyrii now uses QQ Music's own displayed playback time as a bounded correction reference only when that happens and only while playing. The normal monotonic clock still advances between readings; Lyrii corrects it only when the drift is significant, rather than resetting every second. Real background playback was checked against the player, with lyrics following the track while the settings window was closed.
- **QQ Music takes priority when playing (0.17.2)** — when another app, such as a browser with audio, is the current Windows media session, Lyrii checks for an explicitly playing QQ Music session and uses it. When QQ Music pauses or closes, selection falls back to Windows' current session. This applies only to QQ Music sessions exposed through Windows media controls.
- **Spectrum recovery (0.17.2)** — a single interrupted WASAPI capture or a stalled audio feed no longer leaves the optional spectrum permanently empty. Lyrii rebuilds the shared audio stream for active listeners, restarts an exited visualizer with a bounded delay, and replaces a subscription if no audio packets arrive for four seconds. This is defensive hardening: the intermittent original trigger was not independently reproduced during testing.
- **Still included from v0.17** — clean shutdown when a media session ends, the lighter four-page settings window, five right-side spectrum styles, automatic interface language, a discreet Support link, and the tray-menu hardening for cloud Windows.
- **Playback sessions end cleanly** — when the media session disappears, Lyrii now clears the old track and also stops its playback clock and lyric-scrolling timer. The watchdog remembers that a session existed even when it had no title, resets its deduplication state for a new session, and uses bounded waits for Windows media-property reads. Say goodbye to a stale title or placeholder rolling on after the music has gone.
- **Lighter settings** — the four-page settings window now uses a calm light-grey surface, white cards, fine separators, compact custom switches, and one restrained blue accent. It stays a native Win32 app; there is no new UI framework or runtime.
- **Spectrum, refreshed** — the spectrum is always beside the lyrics on the right. Choose from five compact styles: fine line wave (default), capsule bars, pulse dots, segmented steps, or diamond pulse.
- **Automatic interface language** — choose **Auto (follow Windows)** or pin **English** / **简体中文**. Auto uses Simplified Chinese on Simplified Chinese Windows and English for every other interface language. Existing settings migrate to schema version 3; a prior language choice different from the system default is preserved.
- **Support, without a sales pitch** — a small neutral-grey **Support** text entry sits discreetly in the settings footer. It has no accent colour or underline at rest and opens `https://gengleida.cn/support/` in your default browser only when you click it. It never opens automatically.
- **More polished quiet states** — a long no-lyrics placeholder (track and artist, for example) now bounces inside its viewport while a song is playing; real synced lyrics still scroll once and settle at the end. Pausing, stopping, hiding lyrics, or ending the session clears it.

## Download

Get **v0.17.2** from **[GitHub Releases](https://github.com/yayan-web/taskbar-lyrics/releases/tag/v0.17.2)**:

`Lyrii-taskbar-lyrics-v0.17.2-win64.zip`

The release notes list the ZIP's SHA-256, and the same checksum is published as a separate `.sha256` file. Verify your download in PowerShell:

```powershell
Get-FileHash .\Lyrii-taskbar-lyrics-v0.17.2-win64.zip -Algorithm SHA256
```

> [!NOTE]
> This executable is unsigned and has no file-version metadata yet. Windows may call the publisher “Unknown” or show a SmartScreen warning. Download only from this repository's Releases and verify the checksum. **Do not disable Windows security features to run it.** If your environment blocks unsigned programs, please wait for a signed build.

## Quick start

1. On **Windows 11 x64**, extract the whole ZIP and run the EXE from the extracted folder. Do not launch it straight from the archive preview.
2. Start playing a track in an app that supports Windows media controls (SMTC) — for example NetEase Cloud Music, QQ Music, Spotify, Apple Music, or a music tab in your browser.
3. The lyric line appears in your taskbar. Open the tray menu or **Settings** to enable the optional spectrum or hardware monitor, choose the interface language, or change the appearance.
4. Need a quieter taskbar? Turn **Show lyrics** off in Settings. Pausing, stopping playback, or closing the media session hides the lyric; spectrum and hardware readouts each have their own switch.

There is no installer. To quit, choose **Exit** from the tray menu. To remove local data, exit first, then delete the EXE and `%APPDATA%\taskbar-lyrics` (back up any lyric offsets you want to keep first).

## What Lyrii can do

- **Synced line-by-line lyrics** — reads the current Windows media session, searches NetEase Cloud Music, QQ Music, Kugou, and LRCLIB, and caches results. Manual timing adjustment and local audio auto-alignment are available.
- **Readable lyrics, even when they are long** — the lyric column keeps its budget. Lines that fit keep their left/right/centre anchor; overflow lines pause at the start, scroll in one direction without shrinking the font, and settle at the end. A long track/artist placeholder for a playing song with no lyric bounces back and forth until the next line, pause, hide, or session end.
- **Optional spectrum** — shares the local WASAPI loopback path used for alignment and draws from a compact right-side widget beside the lyrics. Five selectable styles are included. No microphone access is requested.
- **Optional hardware readouts** — CPU, GPU, RAM, and VRAM usage in up to two compact columns. Unavailable metrics display `--`. Both hardware monitoring and the spectrum are off by default.
- **Focused appearance controls** — font size, bold, italic, an independent **text shadow** switch (on by default), automatic or fixed lyric colour, transparency, and window placement. Ink adapts to the taskbar's light/dark surface.
- **Quiet when idle** — old lyrics are hidden when you pause or stop playback, hiding lyrics or disabling the optional modules stops their work, and the playback-session end path now also stops a placeholder that was still moving.

## Interface languages

- The default is **Auto (follow Windows)**. Simplified Chinese Windows gets **简体中文**; every other interface language gets **English**. You can also pin English or Simplified Chinese in **Settings → Language**.
- The setting applies to application-controlled text, including tray actions, settings labels, tooltips, and CPU/GPU/RAM/VRAM labels.
- Song titles, artist names, and lyrics stay in the language provided by the player or lyric source. Lyrii does not translate songs.

## Known limitations

- **Limited hardware validation** — v0.17.2 was exercised on one Windows 11 x64 host at 1.5× display scaling with a top taskbar, including real QQ Music playback in the background with a second browser media session present. The tray-menu hotfix still needs a physical right-click retest on the affected cloud desktop. Other taskbar positions, scaling levels, multi-monitor layouts, GPUs, themes, and players may expose issues. When reporting a problem, include your Windows version, scaling, taskbar position, theme, and player.
- **Unsigned portable preview** — no installer, no auto-update, no digital signature, and no long-term config-format guarantee. The app is a binary preview; source code and an open-source licence are not provided.
- **Online lyrics are best-effort** — third-party catalogues and access rules change. Obscure, live, instrumental, or region-restricted tracks may lack a suitable match; translation or romanisation formats may not be preserved.
- **Auto-alignment needs lyrics and capturable audio** — intros, silence, or devices without loopback support can prevent a useful result. It only suggests a timing offset; it never edits your player or lyric source.
- **GPU/VRAM depends on Windows performance counters and drivers** — readings may show `--`; they are not a benchmark or a frame-rate measurement.

## Privacy and network

Read the full **[Privacy Notice](PRIVACY.md)** (also available in **[简体中文](PRIVACY.zh-CN.md)**).

- Spectrum and auto-alignment analyse **your own playback audio locally**. No recording is uploaded and no microphone is requested.
- The app goes online **to search for lyrics**. It sends track title, artist, album, duration, and related query terms to the relevant NetEase Cloud Music, QQ Music, Kugou, or LRCLIB endpoints. Like any HTTPS service, those third parties can also see your IP address and ordinary connection metadata. No account or token is needed.
- The footer **Support** entry is an ordinary clickable link. The app makes no request to that site in the background. If you choose to click, your default browser opens the site, where that site's own privacy policy applies.
- There is **no telemetry, advertising, auto-update, or account login** in this version. Settings, lyric cache, and per-track offsets live in `%APPDATA%\taskbar-lyrics`. Exit the app and delete that folder whenever you like.
- Lyric text and platform marks belong to their respective rights holders. Third-party lyric services can change or become unavailable.

## Copyright and components

This repository is a **binary preview release page**. Lyrii's own code and documentation are not licensed as open source, and source is not included in the download. See **[Copyright](COPYRIGHT.md)** (also **[简体中文](COPYRIGHT.zh-CN.md)**).

The app uses Rust open-source components including `windows`, `lyrics-helper` / `lyrics-search`, `tokio`, and `rustfft`. See **[Third-party notices](THIRD_PARTY_NOTICES.md)** and the bundled `THIRD_PARTY_LICENSES.txt` for attributions and full licence texts. Each component remains the property of its respective authors.

## Feedback

Please report reproducible issues through **[GitHub Issues](https://github.com/yayan-web/taskbar-lyrics/issues)**. It helps to include:

- Windows version, display scaling, taskbar position (top / bottom / left / right), theme, and whether you use multiple monitors;
- player name and track type (streamed / local, original / live, instrumental);
- steps to reproduce, expected result, and actual result;
- if possible, a screenshot containing **only the product area**, or one with personal information masked.

Please do not paste private paths, account details, cookies, tokens, or unreleased lyric files into a public issue.
