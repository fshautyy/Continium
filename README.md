<p align="center">
  <img src="assets/banner.png" alt="Continium — Download with confidence" width="100%">
</p>

<p align="center">
  <a href="https://github.com/fshautyy/Continium/releases"><img alt="Releases" src="https://img.shields.io/github/v/release/fshautyy/Continium?label=release&amp;color=0B7A75"></a>
  <img alt="Windows x64" src="https://img.shields.io/badge/platform-Windows%20x64-0078D4">
  <img alt="Freeware" src="https://img.shields.io/badge/license-Freeware-555555">
  <img alt="In development" src="https://img.shields.io/badge/status-in%20development-D97706">
</p>

<p align="center">
  <a href="https://github.com/fshautyy/Continium/releases"><strong>Releases</strong></a> ·
  <a href="docs/getting-started.md">Getting started</a> ·
  <a href="docs/faq.md">FAQ</a> ·
  <a href="https://github.com/fshautyy/Continium/issues">Support</a>
</p>

## A download manager built around reliability

Continium is a native Windows download manager designed to preserve progress, recover from interruptions, and validate downloaded data. It uses a custom download engine rather than a browser-based desktop shell.

> **Release status:** In development. No public application binary is included in this repository yet. The first release will be published only after release validation. Images below are approved design prototypes, not captures of a running release build.

## Design preview

<img src="assets/design-preview/main-dark.png" alt="Approved dark-mode download dashboard prototype" width="100%">

<sub>Approved dark-mode design prototype with illustrative download data. It is not a live application screenshot or a performance measurement.</sub>

<details>
<summary>Light theme and download details</summary>

<img src="assets/design-preview/main-light.png" alt="Light-mode dashboard prototype" width="100%">
<img src="assets/design-preview/download-details-dark.png" alt="Download details and segment visualization prototype" width="100%">

All images in this section are design references; the final application may differ in implementation details.
</details>

## Capabilities

The core engine and management services have passed internal milestone tests. The desktop and browser integration are still under development; no public build has been validated yet.

| Area | Development status |
| --- | --- |
| HTTP/HTTPS, parallel connections and dynamic segmentation | Core implemented |
| Pause, resume, crash recovery and persistent checkpoints | Core implemented |
| SHA-256, trusted checksum comparison and safe finalization | Core implemented |
| Adaptive connections, rate limiting, speed and ETA | Core implemented |
| Queues, priorities, scheduling and download history | Headless services implemented |
| Native desktop UI, themes and browser integration | In development |
| Advanced network compatibility and HLS/DASH media | Planned |
| Final packaging, compatibility and release validation | Pending |

Resume depends on server support and evidence of resource continuity. A locally calculated hash does not prove that a file matches its original source. Continium cannot guarantee recovery or integrity for every server or hardware failure.

## Download

The official distribution channel will be [GitHub Releases](https://github.com/fshautyy/Continium/releases). There is no downloadable release at the time this repository is prepared.

When a release is available, select the Windows x64 distribution ZIP from its **Assets** section, verify its SHA-256, extract it, and run `Continium.exe`. Browser extensions, if provided, are separate optional components. See the [installation guide](docs/getting-started.md).

### Target platform

Windows 11 x64 is the primary target. Windows 10 support is conditional on the supported OS build, runtime, and release testing. The intended distribution is self-contained; exact prerequisites and supported configurations will be stated in each release.

## Privacy and security

The application is designed for local-first operation, with no mandatory account, advertising or telemetry. See [Privacy](PRIVACY.md), [Security](SECURITY.md), and [integrity guidance](docs/file-integrity.md).

## Feedback

Use [Issues](https://github.com/fshautyy/Continium/issues) for reproducible bugs and feature requests. Do not post passwords, cookies, signed URLs, or private files. Security vulnerabilities should be reported privately as described in [SECURITY.md](SECURITY.md).

## License

Continium is intended for closed-source freeware distribution under the [project license](LICENSE). This public repository contains product documentation and design previews, not the application source code. Third-party components retain their own licenses; see [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

---

<p align="center">Performance · Integrity · Continuity<br>Maintained by <a href="https://github.com/fshautyy">fshautyy</a></p>
