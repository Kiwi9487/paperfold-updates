# Paperfold · update channel

Public **early access** builds and update manifests for Paperfold (Android) and Paperfold PC (Windows).

- Website source: https://github.com/Kiwi9487/paperfold
- Official site: https://kiwi9487.github.io/paperfold/
- Download page: https://kiwi9487.github.io/paperfold/download/
- Issues: https://github.com/Kiwi9487/paperfold/issues

This repository carries the files the apps read for their own update checks:

- `update.json` — Paperfold for Android update manifest (read under Settings → Update Paperfold)
- `pc-update.json` — Paperfold PC update manifest (read by the tray app at launch and from the tray)
- `Paperfold-v*.apk` — signed builds of Paperfold for Android
- `Paperfold-PC-Setup-*.exe` — Paperfold PC installers (unsigned early access builds)

Use the [download page](https://kiwi9487.github.io/paperfold/download/) for the current versions, file sizes and SHA-256 checksums. Older builds stay here so older clients can still update and verify their downloads.

> Early access test builds. The Paperfold PC installer is not code-signed yet; SmartScreen may warn when you run it. Get installers only from the official website or this repository.
