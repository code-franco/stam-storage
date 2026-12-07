# What is real in these pictures

Every screenshot shows the real interface of **STAM 0.10.3a1, an earlier version** than the current release
(0.10.6a6; what changed since is in the [release notes](../RELEASE_NOTES.md)), made by that version's own `STAM.exe`
(SHA-256 `5ad278327e844b921516d61587c758cefc665af061bf1d90b0f26c7a84d6ca6b`). None of them shows a person's files: the
data is either generated for the capture or the app's built-in fictional demo.

## The demonstration

[`demo/stam-demo.mp4`](demo/stam-demo.mp4) is 36 seconds long and has no sound. [`demo/stam-demo.gif`](demo/stam-demo.gif)
is a shorter preview loop made from it. It shows STAM looking at a sample PC, proposing a plan, organizing, showing
the results and the folders on disk, opening the Recovery Center, and undoing the run.

- **The files.** A sample profile of 26 small files (18 KB) was generated for the capture. It stands in for a
  person's Desktop, Downloads, Pictures, Screenshots and Videos, and it holds:
  - screenshots and photos, one of them with its date stored inside a HEIC file;
  - other pictures, a screen recording and a game clip;
  - a folder the person made themselves;
  - a few files that must be left alone (hidden, read-only, no extension, a text file).
- **What happened.** The look, the plan, the approval and the moves really happened. Afterwards, every moved file was
  checked by SHA-256 at its new place. Then the undo really ran, and every file was checked to be back at its
  original path, byte-identical. The sample folder was removed afterwards.
- **The folders on disk.** [`demo/resulting-folders.txt`](demo/resulting-folders.txt) and
  [`screenshots/05-resulting-folders.png`](screenshots/05-resulting-folders.png) show the directory listing read from
  the sample folder right after organizing. That is a listing, not an app screen.

## How the pictures differ from using the app yourself

- **No window frame.** They show the app's page without its frame. The capture drew STAM's own page (the same HTML,
  styles, fonts and code that the app's WebView2 window shows) in a headless Chrome browser connected to the
  packaged app, because that can be scripted reliably.
- **Automated clicks.** Each step is held for a few seconds so it can be read. Organizing 12 small files took less
  than a second.
- **Generated paths.** The paths shown (`E:\stam-test-…`, `C:\…\w\…`) are generated sample folders, not a person's
  profile.
- **One real game title.** One sample clip is named after a real game, as a recorder would name it, to show how game
  clips are filed. No game artwork is shown.

## Screenshots

| File | What it shows | Data |
|---|---|---|
| [`01-look.png`](screenshots/01-look.png) | Organize my PC: the folders STAM may look at, before anything is read | Generated sample profile |
| [`02-plan.png`](screenshots/02-plan.png), [`02-plan-light.png`](screenshots/02-plan-light.png) | The proposed result: ready, needs your review, waiting, stays, already organized | Generated sample profile |
| [`03-results.png`](screenshots/03-results.png) | After approval: what actually happened | Generated sample profile |
| [`04-recovery.png`](screenshots/04-recovery.png), [`04-recovery-light.png`](screenshots/04-recovery-light.png) | Recovery Center: the run, where its files went, "Space freed: None — same drive" | Generated sample profile |
| [`05-resulting-folders.png`](screenshots/05-resulting-folders.png) | The sample folder on disk after the run (a directory listing) | Generated sample profile |
| [`06-undo-confirm.png`](screenshots/06-undo-confirm.png) | Undo, with its confirmation | Generated sample profile |
| [`07-undone.png`](screenshots/07-undone.png) | Every file moved back | Generated sample profile |
| [`cleanup-dark.png`](screenshots/cleanup-dark.png), [`cleanup-light.png`](screenshots/cleanup-light.png) | Cleanup: what was found, before anything is approved | A generated untidy PC |
| [`automation-dark.png`](screenshots/automation-dark.png), [`automation-light.png`](screenshots/automation-light.png) | Automation: rules on watched folders, after generated activity. Automatic mode is experimental and works only in generated folders | Generated folders |
| [`analyzer-dark.png`](screenshots/analyzer-dark.png), [`analyzer-light.png`](screenshots/analyzer-light.png) | Analyzer treemap | The app's fictional demo PC |
| [`what-changed-dark.png`](screenshots/what-changed-dark.png), [`what-changed-light.png`](screenshots/what-changed-light.png) | What changed between two scans | The app's fictional demo PC |
| [`health-dark.png`](screenshots/health-dark.png), [`health-light.png`](screenshots/health-light.png) | Drive Health; the page itself says "Demo data: these drives are invented" | The app's fictional demo PC |

## README graphics

The pictures in [`readme/`](readme/) are the header picture and diagrams of how STAM works, each in a dark and a
light version. They were drawn for this repository in STAM's colours, fonts and icons, and what they say is also
written in text beside them. The only screenshot in them is `02-plan.png` (or its light version), in the header
picture, unaltered.

## Brand

<p>
<img src="brand/stam-lockup-carbon.png" width="420" alt="The STAM lockup on carbon: the Companion mascot, the STAM wordmark and Intelligent Storage Management.">
<img src="brand/stam-lockup-light.png" width="420" alt="The STAM lockup on a light background.">
</p>
<p>
<img src="brand/stam-companion-512.png" width="160" alt="The Companion, STAM's mascot: a robot head on two stacked lime storage slabs, on a transparent background.">
<img src="brand/stam-icon-256.png" width="96" alt="The STAM app icon.">
</p>

| File | What it is |
|---|---|
| [`brand/stam-lockup-carbon.png`](brand/stam-lockup-carbon.png) | The lockup on carbon, 1400 × 580 |
| [`brand/stam-lockup-light.png`](brand/stam-lockup-light.png) | The lockup for light backgrounds, transparent, 1400 × 580 |
| [`brand/stam-companion-512.png`](brand/stam-companion-512.png) | The Companion mascot, transparent, 512 × 512 |
| [`brand/stam-icon-256.png`](brand/stam-icon-256.png) | The app icon, 256 × 256 |

These are exports only; the editable sources are not published. This repository grants no license to use them.
