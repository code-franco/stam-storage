# Release notes

## STAM 0.10.6a6 (Alpha)

**The first public alpha. For 64-bit Windows 11. Signed by Franco De Leon. Tested on one PC by its developer.**

STAM looks at the folders you choose, proposes where your files should go, and moves them only after you approve
the exact plan. Every move is verified, and a run can be undone while the files are unchanged.

STAM is free for personal, non-commercial use. By downloading, installing or using it you accept the [alpha terms](TERMS.md).
How STAM handles information: [privacy policy](PRIVACY_POLICY.md).

### Before you install

- **Back up anything you can't replace.** STAM checks every copy and never overwrites a file, but this is an alpha,
  and its recovery history is not a backup.
- **Check the download.** In PowerShell:
  `Get-FileHash .\STAM-0.10.6a6-win64-setup.exe -Algorithm SHA256`. The result must be
  `4eba5c7f8be71f9234fb2b266e05806c8031740061dad50e7232bd09882e6b97`, the same as in `SHA256SUMS.txt` and the
  SHA-256 GitHub shows next to the file. If it isn't, don't run it.
- **Check the signature.** Right-click the file → Properties → Digital Signatures: the signer is **Franco De Leon**.
- **SmartScreen may still warn.** The file is signed, but the publisher is new, and Windows builds trust over weeks
  of downloads. If *Windows protected your PC* appears, choose *More info* and check that the publisher shown is
  **Franco De Leon** before you choose *Run anyway*. STAM never asks you to switch off Windows protections.

### System requirements

- 64-bit Windows 11 (x64). Windows 10 version 1809 or later should work but **has not been tested**. No ARM64 or
  32-bit version.
- Microsoft Edge WebView2 Runtime, which is part of Windows 11. If it is missing, Setup explains what it would
  download: **Next** downloads Microsoft's installer for it, **Cancel** stops Setup without downloading anything.
- No administrator rights: STAM installs for your user account only. About 30 MB.

### What you get

- **Organize my PC.** STAM looks at the folders you choose and proposes a structure for game clips, screenshots,
  photos and downloads. You see every file's outcome (ready, needs your review, waiting or stays) with its reason,
  approve once, and the files are moved with verification. The **Recovery Center** can undo a run.
- **Cleanup** sends duplicates, old installers, leftover archives and temporary files that you approve to the Windows
  Recycle Bin, and nowhere else. STAM never deletes permanently and never empties the Recycle Bin.
- **Analyzer**, **Changes** between kept scans, **Drive Health**, and optional **Rules** and **Automation** that
  collect new files for your review while STAM is open. Nothing runs while STAM is closed.

### Changes since the last showcase candidate (0.10.3a1, never released)

- **Signed** by its publisher, Franco De Leon, with a timestamp; the installer and the Apps entry name the publisher.
- **A start-up screen** while STAM opens, and the window appears only once it is ready.
- **Restoring from the Recycle Bin** uses Windows' own Restore when Windows' record matches and the name is free,
  confirmed by the file's identity. Otherwise STAM moves the file back itself; if another file has taken its name,
  it is placed beside that file and nothing is replaced. STAM says which way it took.
- **Closing and immediately reopening** STAM now opens a new window instead of reporting that STAM is still running.
- **Copied files** whose permissions only come from their folder get exactly what the new folder passes on, checked
  before the original is removed.
- Smaller corrections from a pre-release review, including the first-run screen.

### Known limitations

- **Tested on one PC only** (Windows 11 Pro 23H2, x64), by the developer: automated tests, installer and upgrade
  tests, Cleanup against Windows' real Recycle Bin on a separate test drive, and hands-on use. Windows 10, other
  hardware, a clean Windows installation and a standard user account are untested. No independent testing or audit.
- No automatic updates. To upgrade, run a newer Setup; your settings and history are kept.
- Internal NTFS drives only. Links, encrypted or compressed files, cloud placeholders, files without an extension
  and other listed cases stay where they are, each with its reason.
- Recovery is conditional and is not a backup. Emptying the Recycle Bin yourself makes those files unrecoverable.
- If you start STAM again while it is still finishing a large move after a close, it may say it is "already running
  but is not responding". Wait until it has closed, then start it again.

The full list: [known limitations](docs/FEATURES.md#known-limitations).

### Files

| File | Size | SHA-256 |
|---|---|---|
| `STAM-0.10.6a6-win64-setup.exe` | 14,985,544 bytes | `4eba5c7f8be71f9234fb2b266e05806c8031740061dad50e7232bd09882e6b97` |
| `SHA256SUMS.txt` | 96 bytes | the line above |

Third-party components and their licenses: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md), also in the program's
`licenses` folder.

### Help and security

- Problems and questions: [GitHub Issues](https://github.com/code-franco/stam-storage/issues). Issues are public:
  don't post file names, folder paths or screenshots of your own folders. See [SUPPORT.md](SUPPORT.md).
- Questions that don't belong in public: [support@stamstorage.com](mailto:support@stamstorage.com).
- Security problems: report them privately, never in an issue. See [SECURITY.md](SECURITY.md).

STAM is made by Franco De Leon, an independent developer. Support is best effort.
