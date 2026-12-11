# Getting started

> Pre-release guide. These steps describe the intended release package, not an available build. Follow the actual release notes if details change.

## Install / run

1. Open [official Releases](https://github.com/fshautyy/Continium/releases).
2. Choose a published release and download its Windows x64 distribution ZIP, not GitHub's automatic source archive.
3. Compare its SHA-256 with the published `SHA256SUMS.txt` using PowerShell:

   ```powershell
   Get-FileHash -Algorithm SHA256 -LiteralPath '.\Continium-1.0.0-win-x64.zip'
   ```

   Replace the example filename with the actual asset. Stop if the checksum differs.
4. Extract to a writable folder and run `Continium.exe`. Keep accompanying notices and required files. Normal use is intended not to require administrator privileges. Do not bypass Windows security warnings blindly; confirm provenance and signing status in the release notes.

## Download a file

Use the Add Download action, paste an authorized HTTP/HTTPS URL, choose a destination and confirm. Use Pause and Resume when supported. Review the download details for speed, connection count and integrity status. A trusted expected SHA-256 can be used when supplied by the file publisher.

If continuation cannot be safely established, choose a refreshed address, restart, or keep the download paused. Restart can discard progress; review the confirmation.

## Storage and removal

The planned default stores settings, history and recovery data in the Windows user profile. Portable data mode is planned via the `continium.portable` marker next to the executable (see release instructions before using it). Partial files may be stored separately. Back up data before moving or removing the application.

To remove it, close the application, disable/remove browser integration first, then delete the application files. If desired, remove application data using the documented path in the release guide; doing so can remove history and recovery information. Do not delete downloads or partial files unintentionally.

Next: [Browser integration](browser-integration.md) · [Integrity](file-integrity.md) · [Troubleshooting](troubleshooting.md).
