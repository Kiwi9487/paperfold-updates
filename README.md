# Paperfold · update channel

Public **early access** builds and update manifests for Paperfold / 纸间.

- Showcase: https://github.com/Kiwi9487/paperfold
- Website: https://kiwi9487.github.io/paperfold/
- Download page: https://kiwi9487.github.io/paperfold/download/
- Issues: https://github.com/Kiwi9487/paperfold/issues

This repository carries the files the apps read for their own update checks:

- `update.json` — Android update manifest (checked from Settings → Update Paperfold)
- `pc-update.json` — Paperfold PC update manifest (checked by the Windows tray app)
- `Paperfold-v*.apk` — signed Android builds
- `Paperfold-PC-Setup-*.exe` — Windows installers (unsigned early access builds)

Use the [download page](https://kiwi9487.github.io/paperfold/download/) for the current versions, file sizes and SHA-256 checksums. Older builds stay here so older clients can still update and verify their downloads.

> Early access test builds. The Windows installer is not code-signed yet; SmartScreen may warn on first launch. Get installers only from the official website or this repository.
