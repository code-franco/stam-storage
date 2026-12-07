<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/readme/hero-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="media/readme/hero-light.png">
  <img src="media/readme/hero-dark.png" width="100%" alt="STAM, Intelligent Storage Management. The Companion mascot and the STAM wordmark beside a real screenshot of the plan STAM 0.10.3a1 (an earlier version) proposes for a generated sample PC: 12 files ready to organize, 2 that need your review, 1 waiting, 4 that stay where they are and 5 already organized. Headline: See the result before anything moves.">
</picture>

STAM is a Windows app that sorts the files piling up on a PC, such as game clips, screenshots, photos and downloads,
into a clear structure. It shows you the result first and moves files only after you approve. Every move is
verified, and a record is kept so a run can be undone.

> [!IMPORTANT]
> **Alpha.** STAM 0.10.6a6 is the first public alpha, for 64-bit Windows 11, signed by its publisher, Franco De
> Leon. It has been tested on one PC. Before you use it on files you can't replace, read the
> [known limitations](docs/FEATURES.md#known-limitations).
>
> [Download 0.10.6a6](https://github.com/code-franco/stam-storage/releases/tag/v0.10.6a6) · [Release notes](RELEASE_NOTES.md) · [Release status](docs/STATUS.md)

## See it work

<a href="media/demo/stam-demo.mp4"><img src="media/demo/stam-demo.gif" width="100%" alt="A real run of STAM 0.10.3a1, an earlier version, on generated sample files: it looks at the folders, shows the plan, organizes, shows the results, the folders on disk and the Recovery Center, then undoes the run."></a>

Shown: STAM 0.10.3a1, an earlier version, on 26 generated sample files: look, plan, organize, the folders on disk, the Recovery Center
and undo. This preview loops; the [video](media/demo/stam-demo.mp4) is 36 seconds, with no sound.
[What is real in these pictures](media/README.md).

## How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/readme/flow-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="media/readme/flow-light.png">
  <img src="media/readme/flow-dark.png" width="100%" alt="Six steps: look, plan, approve, checkpoint, move and verify, undo. Approve is highlighted.">
</picture>

1. **Look.** You choose which folders STAM may read: Desktop, Downloads, Pictures, Screenshots, Videos and the
   folders your screen recorders save to. Looking changes nothing.
2. **Plan.** Each file gets an outcome and its reason. It can be *ready to organize*, *needs your review*,
   *waiting for a moment* or *stays where it is*. No rules to write, no folders to make first.
3. **Approve.** One approval covers the whole plan, and every part of it is checked again.
4. **Checkpoint.** A recovery record of the whole run is saved before the first file moves.
5. **Move and verify.** Across drives, a file is copied, checked by SHA-256, and only then removed from its old
   place. On the same drive it is renamed into place, but only when that leaves it exactly as a verified copy would;
   otherwise it is copied and verified too. Nothing is overwritten.
6. **Undo.** The Recovery Center puts single files or whole runs back, as long as they are still where STAM put them.

More detail, in plain words: [How STAM works](docs/HOW_IT_WORKS.md).

## What it does

<table>
<tr>
<td width="50%" valign="top">
<picture><source media="(prefers-color-scheme: light)" srcset="media/screenshots/cleanup-light.png"><img src="media/screenshots/cleanup-dark.png" alt="Cleanup on a generated untidy PC: 9 MB of duplicates, archives and temporary files selected to go to the Recycle Bin, with one copy of each duplicate kept."></picture>
<br><b>Cleanup.</b> Exact duplicates (checked by SHA-256), old installers, unpacked archives and old temporary files.
Approved files go only to the Windows Recycle Bin.
</td>
<td width="50%" valign="top">
<picture><source media="(prefers-color-scheme: light)" srcset="media/screenshots/analyzer-light.png"><img src="media/screenshots/analyzer-dark.png" alt="Analyzer treemap of a fictional demo PC: 550 GB on three drives, coloured by what each folder mostly holds."></picture>
<br><b>Analyzer.</b> A treemap, a sunburst chart and an explorer of a read-only scan.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<picture><source media="(prefers-color-scheme: light)" srcset="media/screenshots/what-changed-light.png"><img src="media/screenshots/what-changed-dark.png" alt="What changed between two scans of a fictional demo PC: drive C grew by 57.6 GB, mostly in Videos."></picture>
<br><b>What changed.</b> Two scans compared by drive, category and folder. A place that couldn't be read is never
counted as deleted.
</td>
<td width="50%" valign="top">
<picture><source media="(prefers-color-scheme: light)" srcset="media/screenshots/health-light.png"><img src="media/screenshots/health-dark.png" alt="Drive Health with invented demo drives: temperature, wear, spare blocks and data written, and a drive that reports no health data."></picture>
<br><b>Drive Health.</b> What your drives report about themselves. No made-up score, and nothing is tested or repaired.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<picture><source media="(prefers-color-scheme: light)" srcset="media/screenshots/automation-light.png"><img src="media/screenshots/automation-dark.png" alt="Automation with generated watched folders: four files wait for review, with the activity of the last 14 days."></picture>
<br><b>Automation.</b> While STAM is open, rules can watch a folder and collect new files for your review.
</td>
<td width="50%" valign="top">
<picture><source media="(prefers-color-scheme: light)" srcset="media/screenshots/04-recovery-light.png"><img src="media/screenshots/04-recovery.png" alt="Recovery Center after organizing the sample PC: the run, where its files went, and Space freed: none, same drive."></picture>
<br><b>Recovery Center.</b> Every run, its checkpoint, and what can still be put back.
</td>
</tr>
</table>

Screenshots: STAM 0.10.3a1, an earlier version, on generated files or its fictional demo data.
Everything above, with its boundaries: [Features](docs/FEATURES.md).

## Built to be trusted

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/readme/transfer-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="media/readme/transfer-light.png">
  <img src="media/readme/transfer-dark.png" width="100%" alt="How a file moves. Across drives: copy into a staging folder, read back and compare SHA-256, check times, attributes, streams and permissions, give the copy its name without replacing anything, and only then remove the original. A copy that does not match is discarded. On the same drive: check the file again, keep other programs from writing to it, and rename it into place without replacing anything, but only when the file ends up exactly as a verified copy would. Otherwise, or if that cannot be confirmed, the file takes the verified copy, on the same drive.">
</picture>

- **Nothing moves without your approval.** The app acts only on the exact plan you approved, identified by its id
  and a hash.
- **A checkpoint first, and a journal throughout.** If the power fails mid-run, the next start reconciles the record
  with the real files and offers to resume.
- **Verified, never overwritten.** Copies are read back and compared by SHA-256. A name that is already taken is
  never replaced.
- **No permanent deletion.** Cleanup uses the Windows Recycle Bin, and STAM never empties it.
- **Recovery is conditional.** Undo needs the files to still be where STAM put them. A checkpoint is a record, not a
  backup. [How recovery works](docs/RECOVERY.md).
- **Private by design.** No account, no telemetry, no uploads, and no online AI. [Privacy](docs/PRIVACY.md).

## What it will not do

- Move installed programs, games, game saves, Windows or app-data folders, cloud-synced folders, or development and
  editing projects.
- Guess. A clip is filed under a game only on strong evidence. Uncertain files wait for you.
- Run anything it finds. Shortcuts and scripts are read, never opened.
- Work behind your back. Nothing runs while STAM is closed, and nothing starts with Windows.

## Install

Download `STAM-0.10.6a6-win64-setup.exe` from the [release page](https://github.com/code-franco/stam-storage/releases/tag/v0.10.6a6), check its SHA-256 and signature,
and run it. Step by step: [Install](docs/INSTALL.md).

| Requirement | |
|---|---|
| **Windows** | 64-bit Windows 11. Windows 10 (1809 or later) is the intended minimum but is untested. |
| **Component** | Microsoft Edge WebView2 Runtime, included in Windows 11 |
| **Rights** | No administrator rights needed. STAM installs for your user account only. |
| **Space** | About 30 MB for the program |
| **Drives** | Organizes files on internal NTFS drives |

Also: [upgrade and uninstall](docs/INSTALL.md#upgrade).

## Engineering

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/readme/architecture-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="media/readme/architecture-light.png">
  <img src="media/readme/architecture-dark.png" width="100%" alt="Architecture: one STAM.exe process. A WebView2 window talks to a local API on 127.0.0.1, protected by a per-launch token, Host and Origin checks and a strict content security policy. Behind it are a read-only side for looking and an organizer whose only path is support check, planner, approved plan, checkpoint, transfer engine and SQLite journal. Windows is called directly through ctypes.">
</picture>

STAM is a native Windows app built on the Python 3.13 standard library. It calls Windows directly through `ctypes`,
and its interface is plain HTML, CSS and JavaScript in Microsoft WebView2. It is tested on real files generated for
each test, with injected faults, a mutation check of every safety mechanism, and tests of the packaged program.
[The engineering case study](docs/ENGINEERING.md).

## Documentation

| Page | What it covers |
|---|---|
| [How STAM works](docs/HOW_IT_WORKS.md) | The steps, the outcomes, and what happens to a file |
| [Features](docs/FEATURES.md) | Every capability with its boundaries, and the known limitations |
| [Checkpoints, verified transfers and recovery](docs/RECOVERY.md) | What can be undone, and what can't |
| [Privacy](docs/PRIVACY.md) | What STAM reads, keeps and sends (nothing) |
| [Install](docs/INSTALL.md) | Requirements, checksums, install, upgrade, uninstall |
| [Release status](docs/STATUS.md) | What was tested, where, and what wasn't |
| [Release notes](RELEASE_NOTES.md) | 0.10.6a6 |
| [Engineering](docs/ENGINEERING.md) | Architecture, decisions, testing |
| [Support](SUPPORT.md), [Security](SECURITY.md) | How to report a problem or, privately, a security issue |
| [Terms](TERMS.md), [Privacy policy](PRIVACY_POLICY.md) | The alpha terms of use, and how information is handled |
| [Third-party notices](THIRD_PARTY_NOTICES.md) | Open-source components, fonts and icons |

## License

STAM is proprietary software, free for personal, non-commercial use under its [alpha terms](TERMS.md).
Redistribution, modification and rebranding are not permitted without permission. Its source code is not public.
This repository holds documentation and pictures only. It grants no license to the software, its name or its
artwork. [Privacy policy](PRIVACY_POLICY.md).

Created by Franco De Leon, independent developer. All rights reserved.
