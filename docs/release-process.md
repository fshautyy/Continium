# Manual release runbook (maintainer)

This public repository is separate from the private development workspace. Do not copy internal source, prompts, test fixtures, credentials, build caches, or engineering documentation here.

## Before publishing

- [ ] M12/M13 release gates and owner approval recorded in the private project.
- [ ] Verify final Windows support, clean-machine startup and actual browser compatibility.
- [ ] Decide release version and whether it is a prerelease or stable release; `v1.0.0` is an example, not an existing release.
- [ ] Confirm freeware license, rights to branding/preview materials and complete dependency notices; include license and notice files in the distribution ZIP.
- [ ] Review security/privacy claims against tested behavior and record limitations. Check code-signing status and disclose unsigned builds if applicable.
- [ ] Update README status and feature table to match actual release; replace design previews with real captures or retain clearly labeled prototypes. Update guides, CHANGELOG, SECURITY and notice index.
- [ ] Scan the exact release assets and ensure no user data, DPAPI blobs, logs, private files or debug artifacts are included.

## Build assets (from private M13 output)

Recommended main asset: `Continium-<version>-win-x64.zip` containing `Continium.exe`, applicable license and third-party notices, usage guide and any required runtime sidecars. Optional separate browser packages: `continium-chromium-<version>.zip` and signed `continium-firefox-<version>.xpi` only if validated. A bare executable is optional if the same legal notices and runtime requirements are satisfied. Do not upload unsigned Firefox packages as permanently installable extensions.

Place only final downloadable assets in a clean staging directory. From that directory, generate the checksum manifest with PowerShell:

```powershell
$files = Get-ChildItem -File | Where-Object Name -ne 'SHA256SUMS.txt' | Sort-Object Name
if (-not $files) { throw 'No release assets found' }
$lines = $files | ForEach-Object {
    $hash = (Get-FileHash -Algorithm SHA256 -LiteralPath $_.FullName).Hash.ToLowerInvariant()
    "$hash  $($_.Name)"
}
$lines | Set-Content -Encoding ascii -LiteralPath SHA256SUMS.txt
```

Verify each digest independently. Do not change binaries after hashing.

## Publish in GitHub

1. Commit the updated public docs to `main`.
2. Open [New release](https://github.com/fshautyy/Continium/releases/new); choose a new version tag targeting the public documentation commit.
3. Enter title and notes using [release template](../.github/RELEASE_TEMPLATE.md).
4. Upload actual binaries/packages and `SHA256SUMS.txt` as release assets; save as draft first.
5. Check the version, notes, files, checksums and prerelease flag. Publish only after owner approval.
6. Download the published asset from a separate browser session, verify its hash and test the package. Record release evidence privately.

GitHub's automatically generated source archives contain this public documentation repository, not the closed-source app. Do not tell users to download those archives. No GitHub Actions workflow or secret is required for manual releases.

Official reference: [Managing releases](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository).
