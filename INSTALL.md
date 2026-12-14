# Installing Continium 1.0.0

Continium is a portable Windows download manager. It needs no installer, no administrator rights and no separate .NET
installation.

## System requirements

| | Requirement |
|---|---|
| Operating system | Windows 11 x64 (verified on Windows 11 Pro, build 26200). Windows 10 22H2 x64 is a supported target but was **not** verified for this release. |
| Architecture | x64 only (no ARM64 or 32-bit build). |
| .NET | Not required — the runtime is included in `Continium.exe`. |
| Disk | See the release notes for the application size, plus free space for your downloads. |
| Memory | See the release validation report for the idle working set measured on the test machine. |
| Browser integration (optional) | Google Chrome or Microsoft Edge (Chromium, Manifest V3), or Mozilla Firefox. |
| Media downloads (optional) | FFmpeg and FFprobe (not included — see below). |

## Install

1. Download `Continium-1.0.0-win-x64.zip` from the GitHub release and check it against `SHA256SUMS.txt`:
   ```powershell
   Get-FileHash .\Continium-1.0.0-win-x64.zip -Algorithm SHA256
   ```
2. Right-click the ZIP → **Properties** → tick **Unblock** if shown → **OK**. Extract it to a folder you own, for example
   `%LOCALAPPDATA%\Programs\Continium` (avoid `C:\Program Files`, which needs administrator rights to write to).
3. Run `Continium.exe`. Windows SmartScreen may warn because the file is not code-signed: choose **More info → Run anyway**
   only if the checksum matched.
4. Settings, the download database and logs are stored in `%LOCALAPPDATA%\Continium`. Nothing is sent anywhere — Continium
   has no telemetry and never contacts the internet on its own.

To uninstall: exit Continium (tray icon → Exit), delete the application folder and, if you also want to remove your
download history and settings, `%LOCALAPPDATA%\Continium`. Your downloaded files are never touched.

## Browser integration

The extension hands downloads from the browser to Continium through the browser's native-messaging channel (no network
port is opened).

**Chrome / Edge**
1. In Continium: **Settings → Browser** → turn on browser integration (registers the native host for your user only).
2. Open `chrome://extensions` (or `edge://extensions`) → enable **Developer mode** → **Load unpacked** → choose the
   `extensions\chromium` folder next to `Continium.exe`. (Alternatively unpack `continium-chromium-1.0.0.zip` to a folder
   you keep and load that folder.)
3. The Continium icon appears in the toolbar; its popup should show **Connected**.

**Firefox**
- Firefox installs only signed add-ons permanently. The release contains `continium-firefox-1.0.0.xpi` **unsigned**
  unless the release notes say otherwise. Until a Mozilla-signed build is published you can load it for the current
  session: `about:debugging#/runtime/this-firefox` → **Load Temporary Add-on…** → choose `extensions\firefox\manifest.json`
  (it is removed when Firefox closes). Firefox Developer Edition/Nightly can install the unsigned XPI permanently after
  setting `xpinstall.signatures.required` to `false`.

If you move the Continium folder, open **Settings → Browser** once so the native-host registration points to the new
location.

## FFmpeg (media downloads)

Direct media files (for example `.mp4`) download like any other file. HLS (`.m3u8`) and MPEG-DASH (`.mpd`) streams are
assembled from segments:

- **Without FFmpeg:** a single-track HLS stream is saved as `.ts`. Streams with separate video and audio, and DASH, need
  FFmpeg.
- **With FFmpeg:** Continium merges the tracks into `.mp4`/`.mkv` (stream copy, no re-encoding) and validates the result
  with FFprobe.

Get a Windows x64 build of FFmpeg (it must include `ffmpeg.exe` and `ffprobe.exe`) from a source linked at
https://ffmpeg.org/download.html, then either place both files in `tools\ffmpeg` next to `Continium.exe`, add their
folder to `PATH`, or choose the folder in **Settings → Media**. The Media page shows whether FFmpeg was found.

Continium never downloads DRM-protected streams (Widevine/PlayReady/FairPlay, SAMPLE-AES); such streams fail with a clear
message.
