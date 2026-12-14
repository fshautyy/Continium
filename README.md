<p align="center"><img src="assets/banner.png" alt="Continium" width="100%"></p>

# Continium

**A local-first download manager for Windows that only calls a download complete when the file is provably whole.**

Continium resumes interrupted downloads from the last byte that was safely written to disk, checks every finished file
with SHA-256, refuses to mix bytes from a file that changed on the server, and never overwrites your files silently. It
has no telemetry, opens no network ports and never contacts the internet on its own.

Continium is **closed-source freeware** for Windows x64. This repository hosts the releases, documentation and issue
tracker.

**[Download the latest release](https://github.com/fshautyy/Continium/releases/latest)**

<p align="center"><img src="assets/screenshots/screenshot-main-light.png" alt="Continium main window" width="90%"></p>

## Features

- **Resumable, segmented downloads** — parallel connections with dynamic splitting, per-host limits, bandwidth limits,
  and crash-safe checkpoints (resume after a crash or power loss from the last durable byte).
- **Integrity** — SHA-256 for every file; expected SHA-256/SHA-512 checks (typed in or read from a `SHA256SUMS` file)
  before the file is published; server content changes are detected and never combined silently.
- **Queues and schedules** — multiple queues, priorities, start/stop times and an optional power action when done.
- **Browser integration** — Chrome, Edge and Firefox extensions send downloads to Continium, including Google Drive
  links, over the browser's native-messaging channel.
- **Sign-in and networks** — Basic/Bearer authentication stored with Windows DPAPI, HTTP/SOCKS proxies, network
  profiles, metered-connection rules, mirror failover and expiring-link refresh.
- **Media** — direct media files, HLS (including AES-128 for content you are entitled to) and MPEG-DASH with quality
  selection, segment-level resume and live recording; FFmpeg merging with FFprobe validation. No DRM circumvention.
- **Interface** — light and dark themes, English and Indonesian, keyboard accessible, tray icon.

<p align="center">
  <img src="assets/screenshots/screenshot-add.png" alt="Add a download" width="48%">
  <img src="assets/screenshots/screenshot-main-dark.png" alt="Dark theme" width="48%">
</p>

## Install

1. Download `Continium-1.0.0-win-x64.zip` and verify it with `SHA256SUMS.txt`
   (`Get-FileHash .\Continium-1.0.0-win-x64.zip -Algorithm SHA256`).
2. Unblock and extract the ZIP to a folder you own, e.g. `%LOCALAPPDATA%\Programs\Continium`.
3. Run `Continium.exe`. No installer, administrator rights or .NET installation are needed.

Browser extensions and FFmpeg setup: see [INSTALL.md](INSTALL.md).

## Requirements

- Windows 11 x64 (verified). Windows 10 22H2 x64 is a supported target, not yet verified.
- Optional: Chrome, Edge or Firefox for browser integration; FFmpeg + FFprobe for merging media streams.

## Limitations

Version 1.0 does not support Digest/NTLM/Kerberos sign-in, POST-only downloads, FTP, HTTP/3, parallel multi-mirror
downloads or media subtitles. DRM-protected streams are refused. The executable and the Firefox extension are not yet
signed. Details: [KNOWN-LIMITATIONS.md](KNOWN-LIMITATIONS.md).

## Privacy

Continium stores its settings, history and logs in `%LOCALAPPDATA%\Continium` on your computer. Passwords and tokens
are encrypted with Windows DPAPI; URLs with query strings, cookies and authorization headers are redacted from logs.
Nothing is uploaded.

## License

Freeware — see [LICENSE.txt](LICENSE). Third-party components: [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.md).
