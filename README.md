# Lyrii · Taskbar Lyrics

### Small on purpose. Synced lyrics for your Windows 11 taskbar — without the weight.

**English** · [简体中文](README.zh-CN.md)

> [!IMPORTANT]
> This is a **Demo prerelease**, version `v0.13.0-demo.1`, for Windows 11 x64. It is an early binary-only preview, not an installer or a long-term-supported release. Source code is not public at this time.

![Lyrii in English: Small on purpose. 7.3 MB single native executable](demo-banner.png)

<sub>Actual pixels from the running English-UI app. The screenshot is cropped to the product area and enlarged; no tray icons, clock, or other apps are included. Song lyrics and their language come from the playing track.</sub>

## Lightweight by design

No dashboard. No account wall. No kitchen-sink interface. Lyrii is a focused Win32 app written in Rust: a lyric line, an optional spark of motion, and the few system readings you actually ask for.

| Footprint | What that means |
|---:|---|
| **~7.3 MB** | One native portable executable — `7,324,672` bytes on disk in this demo |
| **No Electron** | No bundled browser engine, Node.js, or Python runtime |
| **No clutter** | Lyrics are the core feature. Spectrum and hardware readouts are opt-in and off by default |
| **No bloatware behavior** | No installer, background service, auto-updater, ads, account login, or telemetry |

The interface is intentionally limited to what belongs in a taskbar: a clearly readable lyric viewport, compact placement, and settings that stay out of the way until you need them.

## What's new in v0.13.0

- **Switchable interface language** — choose **English** or **简体中文** under **Settings → Language**. The setting is saved, and the tray menu, settings window, tooltips, and hardware labels follow it.
- **English launch** — this release adds an English-first repository page and bilingual downloads. Lyrics themselves are not machine-translated: they come from the playing track and its lyric source.
- **Same lightweight core** — the native single-exe design remains intact. Localization adds interface strings, not another runtime or another download.

## Download

Get the latest preview from **[GitHub Releases · v0.13.0-demo.1](https://github.com/yayan-web/taskbar-lyrics/releases/tag/v0.13.0-demo.1)**:

`Lyrii-taskbar-lyrics-v0.13.0-demo.1-win64.zip`

The release notes list the ZIP's SHA-256, and the same checksum is published as a separate `.sha256` file. Verify your download in PowerShell:

```powershell
Get-FileHash .\Lyrii-taskbar-lyrics-v0.13.0-demo.1-win64.zip -Algorithm SHA256
```

> [!NOTE]
> This unsigned Demo executable has no digital certificate or file-version metadata yet. Windows may call the publisher “Unknown” or show a SmartScreen warning. Download only from this repository's Releases and verify the checksum. **Do not disable Windows security features to run it.** If your environment blocks unsigned programs, please wait for a signed build.

## Quick start

1. On **Windows 11 x64**, extract the whole ZIP and run the EXE from the extracted folder. Do not launch it straight from the archive preview.
2. Start playing a track in an app that supports Windows media controls (SMTC) — for example NetEase Cloud Music, QQ Music, Spotify, Apple Music, or a music tab in your browser.
3. The lyric line appears in your taskbar. Open the tray menu or **Settings** to enable the optional spectrum or hardware monitor, or to change the interface language.
4. Need a quieter taskbar? Turn **Show lyrics** off in Settings; the lyric stays hidden when playback stops. Spectrum and hardware readouts each have their own switch.

There is no installer. To quit, choose **Exit** from the tray menu. To remove local data, exit first, then delete the EXE and `%APPDATA%\taskbar-lyrics` (back up any lyric offsets you want to keep first).

## What the Demo can do

- **Synced line-by-line lyrics** — reads the current Windows media session, searches NetEase Cloud Music, QQ Music, Kugou, and LRCLIB, and caches results. Manual timing adjustment and local audio auto-alignment are available.
- **Readable lyrics, even when they are long** — the lyric column keeps its budget. Lines that fit keep their left/right/center anchor; overflow lines pause at the start, scroll in one direction without shrinking the font, and settle at the end. **Show lyrics** can be switched off independently.
- **Optional spectrum** — shares the local WASAPI loopback path used for alignment and draws 16 slender, mirrored bars beside the lyrics. No microphone access is requested.
- **Optional hardware readouts** — CPU, GPU, RAM, and VRAM usage in up to two compact columns. Unavailable metrics display `--`.
- **Focused appearance controls** — font size, bold, italic, an independent **text shadow** switch (on by default), automatic or fixed lyric colour, transparency, and window placement. Ink adapts to the taskbar's light/dark surface.
- **Quiet when idle** — no stale lyric stays behind after playback stops, and hiding lyrics or disabling the optional modules stops their work.

## Interface languages

- **English** and **简体中文** are included and can be switched at **Settings → Language**.
- The setting applies to application-controlled text, including tray actions, settings labels, tooltips, and CPU/GPU/RAM/VRAM labels.
- Song titles, artist names, and lyrics stay in the language provided by the player or lyric source. This Demo does not translate songs, and it does not currently include other interface languages.

## Known limitations

- **Limited hardware validation** — the 0.13.0 release was exercised on one Windows 11 x64 machine at 1.5× display scaling with a top taskbar. Other taskbar positions, scaling levels, multi-monitor layouts, GPUs, and system versions may expose issues. When reporting a problem, include your Windows version, scaling, taskbar position, and player.
- **Unsigned portable preview** — no installer, no auto-update, no digital signature, and no long-term config-format guarantee during the Demo period.
- **Online lyrics are best-effort** — third-party catalogues and access rules change. Obscure, live, instrumental, or region-restricted tracks may lack a suitable match; translation or romanisation formats may not be preserved.
- **Auto-alignment needs lyrics and capturable audio** — intros, silence, or devices without loopback support can prevent a useful result. It only suggests a timing offset; it never edits your player or lyric source.
- **GPU/VRAM depends on Windows performance counters and drivers** — readings may show `--`; they are not a benchmark or a frame-rate measurement.

## Privacy and network

Read the full **[Privacy Notice](PRIVACY.md)** (also available in **[简体中文](PRIVACY.zh-CN.md)**).

- Spectrum and auto-alignment analyse **your own playback audio locally**. No recording is uploaded and no microphone is requested.
- The app goes online **to search for lyrics**. It sends track title, artist, album, duration, and related query terms to the relevant NetEase Cloud Music, QQ Music, Kugou, or LRCLIB endpoints. Like any HTTPS service, those third parties can also see your IP address and ordinary connection metadata. No account or token is needed.
- There is **no telemetry, advertising, auto-update, or account login** in this version. Settings, lyric cache, and per-track offsets live in `%APPDATA%\taskbar-lyrics`. Exit the app and delete that folder whenever you like.
- Lyric text and platform marks belong to their respective rights holders. Third-party lyric services can change or become unavailable.

## Copyright and components

This repository is a **binary Demo release page**. Lyrii's own code and documentation are not licensed as open source, and source is not included in the download. See **[Copyright](COPYRIGHT.md)** (also **[简体中文](COPYRIGHT.zh-CN.md)**).

The app uses Rust open-source components including `windows`, `lyrics-helper` / `lyrics-search`, `tokio`, and `rustfft`. See **[Third-party notices](THIRD_PARTY_NOTICES.md)** and the bundled `THIRD_PARTY_LICENSES.txt` for attributions and full licence texts. Each component remains the property of its respective authors.

## Feedback

Please report reproducible issues through **[GitHub Issues](https://github.com/yayan-web/taskbar-lyrics/issues)**. It helps to include:

- Windows version, display scaling, taskbar position (top / bottom / left / right), and whether you use multiple monitors;
- player name and track type (streamed / local, original / live, instrumental);
- steps to reproduce, expected result, and actual result;
- if possible, a screenshot containing **only the product area**, or one with personal information masked.

Please do not paste private paths, account details, cookies, tokens, or unreleased lyric files into a public issue.
