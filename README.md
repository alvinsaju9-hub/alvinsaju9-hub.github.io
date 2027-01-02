# Alvin Saju — projects

[Open the website](https://alvinsaju9-hub.github.io/) · [GitHub profile](https://github.com/alvinsaju9-hub)

A lightweight, dark-theme portfolio built with HTML, CSS and JavaScript. Project preview images are rendered from the public code review and quiz examples and actual FileWatch and EnvCheck CLI output on synthetic files; they are not screenshots of private apps. The public website contains illustrative examples and usage guides, not the implementation of AutoRefactor AI or the Android applications.

| Project | What it does | Where to learn |
| --- | --- | --- |
| AutoRefactor AI | Compare code changes without executing them automatically. Private application source. | [Example and usage](https://alvinsaju9-hub.github.io/#work) |
| FileWatch Lite | Compare folder snapshots through content hashes, with optional unchanged-path and JSON reports. Open source. | [Demo](https://alvinsaju9-hub.github.io/#filewatch-demo) · [Repository](https://github.com/alvinsaju9-hub/FileWatch-Lite) |
| EnvCheck Lite | Compare dotenv key declarations, with missing, empty, extra and duplicate checks; values are not printed. Open source. | [Example](https://alvinsaju9-hub.github.io/#envcheck) · [Repository](https://github.com/alvinsaju9-hub/EnvCheck-Lite) |
| AS Game Guard Lite | Help find built-in navigation settings and open installed games. Closed source. | [Setup](https://alvinsaju9-hub.github.io/#gameguard) · [Signed APK](https://alvinsaju9-hub.github.io/downloads/ASGameGuardLite-v1.0.0.apk) |
| AS Utility Lite | Bring supported Android device controls into a small offline dashboard. Private source. | [Features and setup](https://alvinsaju9-hub.github.io/#utility); verified signed build, public distribution pending approval. |

## Try the examples

- AutoRefactor: select a sample, read additions and removals, then decide if the change is correct. The toy diff is not app source.
- FileWatch: choose a folder scenario, then toggle edits. Sample hashes and paths are synthetic. The browser never reads your folders.
- FileWatch CLI: use `check ... --show-unchanged` to list matching paths while keeping the normal exit-code behavior.
- FileWatch CLI: add `--json` when another script needs a stable machine-readable report; exit codes stay the same.
- FileWatch CLI: snapshots are limited to 8 MiB, validated before comparison, and rejected if oversized or malformed. [Reproduce the limit check](https://github.com/alvinsaju9-hub/FileWatch-Lite#snapshot-size-and-format-checks). This is an input bound, not a total RAM limit.
- EnvCheck: run the included synthetic configuration example to see missing, empty and extra keys. Keep real .env files local. [Windows and Linux tests](https://github.com/alvinsaju9-hub/EnvCheck-Lite/actions/runs/53149944015) passed.
- Python quiz: answer six short questions and review the explanations. All snippets are displayed as text; no Python is executed.

## AS Game Guard Lite

Version 1.0.0 · 20.5 KB · Android 8.0+. Install only from the trusted download. On compatible ColorOS devices use Mistouch Prevention, or practice Android screen pinning and unpinning. Set a local PIN to protect the helper's panel and optionally add the panel in Quick Settings. The app has no internet permission, overlays, accessibility service, game modifications, root or persistent background service. It cannot guarantee full navigation blocking or game compatibility. Seven PIN logic checks and APK signature v2/v3, manifest and archive checks passed; physical device and gameplay testing are pending.

SHA-256: `781a2bb529ed9ada5134198cc8517ea72584fe3832a9c8618a753bb4d56742a7`

## AS Utility Lite

Version 1.1.1 · Android 6+. A normal Android app cannot switch on a fully powered-off phone; test supported wake gestures before using the lock. Emulator installation, launch and dashboard smoke checks on Android API 27 and 35 passed. Physical-device control testing is pending. Public APK distribution is pending approval.

## Customize the portfolio

1. Open `index.html` in a browser. No build steps or external dependencies.
2. Edit the CSS under **AS visual identity** to customize paper, ink, muted text, blue, border and surface colors. Keep contrast and mobile readability.
3. Edit the project cards under `#showcase` and their corresponding guides. Only publish authorized binary downloads or open-source materials; never add private source, keys or secrets.
4. Keep preview images truthful: use sample data, real output, or actual screenshots, keep file sizes small, and include descriptive alt text.
5. Preserve demo IDs and JavaScript behavior. Check links, keyboard controls, reduced motion and mobile layouts after changes.

The AS logo is presented as a small identification mark, not offered for download or reuse. The public website code is separate from private application code.
