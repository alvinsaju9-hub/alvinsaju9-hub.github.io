# Alvin Saju

[Visit the portfolio](https://alvinsaju9-hub.github.io/) · [GitHub profile](https://github.com/alvinsaju9-hub)

A lightweight personal site built with HTML, CSS, inline SVG and vanilla JavaScript. Open index.html in a browser to preview locally. No dependencies or build step required.

## Try the interactive examples

### [AutoRefactor AI demo](https://alvinsaju9-hub.github.io/#autorefactor-demo)

Choose **Age lookup**, **Average score** or **First and last items**. Read the signed lines and the review question, then select **Download example diff** for a plain-text copy with file headers. The score example shows three additions and four removals. These are fixed examples from [AutoRefactor AI](https://github.com/alvinsaju9-hub/AutoRefactor-AI#local-comparison). Run the Streamlit app locally to compare your own code. It can compare two texts without a Groq key.

### [FileWatch Lite demo](https://alvinsaju9-hub.github.io/#filewatch-demo)

Choose a preset or toggle any of four edits to build a second sample inventory. Read across each row to compare the original path and its content hash with the new snapshot. The totals update immediately. Letters represent synthetic hashes and a dash means a path is absent.

- **Mixed changes** shows one new, one changed, one missing and one unchanged path.
- Choose **No edits**, then **Copy plan.md**. The new copy shares the original hash but has a different path. The three original files remain unchanged.
- Select a preset again to reset the edits. The demo never reads your folders.

The browser demo starts with one entry per path. To see how the Python app handles a snapshot that lists the same path twice, follow the [PowerShell example](https://github.com/alvinsaju9-hub/FileWatch-Lite#duplicate-paths). It uses sample hashes and exits with code 2 before comparing any files.

### [Python review quiz](https://alvinsaju9-hub.github.io/#python-quiz)

Predict the outcome of six examples covering empty inputs, default arguments, zero values, missing keys, list aliases and filename filters. Choose one answer per question, read the explanation and select **Next question**. Each correct answer earns one point. After the final score, expand **Review missed answers** if you made mistakes. **Retry quiz** clears the score and review.

All three examples run locally without tracking, uploads or external libraries. Python snippets are displayed as text and never executed. Enable JavaScript, use Tab to move between controls, use the arrow keys for presets and press Space to toggle an edit or activate a button.

## AS Game Guard Lite

[Download the signed APK](https://alvinsaju9-hub.github.io/downloads/ASGameGuardLite-v1.0.0.apk) · [Setup guide](https://alvinsaju9-hub.github.io/#gameguard)

Version 1.0.0, 20.5 KB, Android 8.0+ (min API 26). A free-to-use, closed-source Android companion. Not affiliated with Garena or OPPO.

1. Install the APK from this site. If Android requests permission to install from this source, grant it only to a trusted installer; turn it off afterward.
2. On compatible OPPO devices, use **Smart & Convenient → Navigation Keys → Swipe-up Gesture Navigation → Mistouch Prevention**; alternatively use Android screen pinning if available. Practice unpinning before playing.
3. Optionally create a local 4–8 digit PIN. Edit Quick Settings tiles and add **Game Guard panel** if supported. The PIN protects only the helper's controls; clearing app storage resets it.
4. Launch installed Free Fire or Free Fire MAX, or open Do Not Disturb settings. Set exceptions for important calls.

No internet permission, overlays, accessibility service, root, game modifications, telemetry, or persistent background service. This settings and launcher helper cannot block another app's navigation outright. Android may hide the notification panel during screen pinning, and in-game Back can still work. No anti-cheat or device compatibility guarantee.

Build verification: Android SDK 35, target API 34; seven JVM checks for PIN validation, random salt, correct/wrong PIN, salt isolation and malformed hashes; APK signature v2/v3, manifest and ZIP verified. Physical Android device and Free Fire gameplay testing are pending.

SHA-256: `781a2bb529ed9ada5134198cc8517ea72584fe3832a9c8618a753bb4d56742a7`

## AS Workshop project shelf

[Open the project showcase](https://alvinsaju9-hub.github.io/#showcase) · [Customization guide](https://alvinsaju9-hub.github.io/#customize)

The portfolio now introduces four projects using an original AS workshop monogram, a typed name mark, and lightweight CSS perspective illustrations. The cards link to the real project guides and distinguish installable APKs from source archives.

| Project | Purpose | Download / availability |
| --- | --- | --- |
| AutoRefactor AI | Review and compare proposed Python changes without automatic execution | [Source ZIP](https://github.com/alvinsaju9-hub/AutoRefactor-AI/archive/refs/heads/main.zip) · [demo](https://alvinsaju9-hub.github.io/#autorefactor-demo) |
| FileWatch Lite | Detect changes between folder snapshots | [Source ZIP](https://github.com/alvinsaju9-hub/FileWatch-Lite/archive/refs/heads/main.zip) · [demo](https://alvinsaju9-hub.github.io/#filewatch-demo) |
| AS Game Guard Lite | Android navigation-settings helper and game launcher | [Signed APK](https://alvinsaju9-hub.github.io/downloads/ASGameGuardLite-v1.0.0.apk); closed source |
| AS Utility Lite | Android power-menu, lock, volume, flashlight and device controls | [Source ZIP](https://github.com/alvinsaju9-hub/AS-Utility-Lite/archive/refs/heads/main.zip); public release APK pending |

## Customize the portfolio

1. Edit `index.html` and open it in your browser. The site needs no npm, build step or external runtime.
2. Search for **AS workshop identity** inside the style block. Change the tokens `--ink` (background), `--steel` (metal plate), `--brass` (name mark), `--mint` (actions) and `--paper` (headings). Keep text contrast readable.
3. Edit the original vector in `assets/as-workshop-mark.svg`. The hero and footer use a typed italic name mark; replace the name if desired. The new mark is also used on the GitHub profile README.
4. Search for `id="showcase"` and edit the product cards, one per project. Retain distinct labels for an actual APK and a source ZIP. Keep the existing demo IDs and JavaScript unchanged.
5. Update the project-specific setup sections (`#work`, `#files`, `#gameguard`, `#utility`) and this README to match verified releases. The Utility Lite APK must not be labeled available until a public release is verified. Never upload private code or signing materials here.
6. CSS keyframes `align-dial` and `settle-mark` animate the hero once; plate and download button transitions respond to hover or keyboard focus. Reduced-motion mode disables animations. Change durations in the CSS rather than introducing heavy animation libraries.
7. Test mobile and desktop, Tab keyboard navigation, all three old demos, actual download URLs, and then commit to main. GitHub Pages publishes the static site after the workflow passes.
