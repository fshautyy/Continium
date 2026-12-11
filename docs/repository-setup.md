# Repository setup (maintainer)

Target: `https://github.com/fshautyy/Continium` — public distribution repository. Keep the development repository private and separate.

## Settings

- Name: `Continium`
- Description: `A reliability-first Windows download manager. Built for performance, integrity, and continuity.`
- Visibility: Public; default branch: `main`
- Topics: `download-manager`, `windows`, `wpf`, `csharp`, `dotnet`, `parallel-download`, `file-integrity`, `desktop-app`, `portable`, `freeware`
- Issues: enabled; Wiki: optional/off; Discussions: optional/off initially.
- Enable private vulnerability reporting in repository security settings. Verify the reporting link before announcing it.
- Set the social preview image to `assets/banner.png` in repository settings.
- Create issue labels `bug`, `enhancement`, `documentation`, `security` if missing.
- No Actions or automatic publishing required. Consider immutable releases if available after confirming the release workflow.

## Initial upload

Create an empty public repository (no generated README, gitignore or license), then extract the supplied archive into a separate folder. Review the proposed license and all public materials before pushing. From that folder, using Git with your own authenticated GitHub account:

```bash
git init -b main
git add .
git commit -m "Initialize Continium public distribution repository"
git remote add origin https://github.com/fshautyy/Continium.git
git push -u origin main
```

If a repository already exists, clone it and merge the files instead; do not force-push. If using the GitHub website, ensure hidden `.github/` files and `.gitignore` are included. Do not upload the ZIP itself as the repository contents.

## Before release

See [Manual release runbook](release-process.md). Keep status as in development until a genuine build is available. Do not publish an empty release to simulate an available download.
