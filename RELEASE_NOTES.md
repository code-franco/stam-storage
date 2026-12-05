# Release notes

## STAM 0.10.3a1 — first public alpha (candidate, not yet published)

> **Not published.** These are the notes for the release candidate 0.10.3a1 and the checksums of its two files
> as built. Nothing can be downloaded, and whether this exact build is released has not been decided. Release
> status: [docs/STATUS.md](docs/STATUS.md).

An alpha for 64-bit Windows 11. Not code-signed. Tested on one PC.

### What you get
- **Organize my PC.** STAM looks at the folders you choose and proposes a structure. You see the plan and approve it
  once; files are moved with verification, and the run can be undone. No custom rules are needed. See
  [docs/FEATURES.md](docs/FEATURES.md).
- **Cleanup** sends duplicates, old installers, leftover archives and temporary files that you approve to the Windows
  Recycle Bin, and nowhere else.
- **Recovery Center**, **Analyzer**, **What Changed** (between scans), **Drive Health**, and optional **Rules** and
  **Automation** that collect new files for your review while STAM is open.

### Changes in the 0.10 series
- Loose pictures now have useful places to go. Photos go by the date stored inside them (including HEIC), or to
  `Photos\Undated`; other pictures go to *Saved Pictures*. No date is ever invented.
- New screenshots go into year and month folders beside your existing year folders. A file that was written a moment
  ago waits, and the plan shows when the wait ends (pictures wait 2 minutes, other files 10).
- Clearer outcomes. Every file is *ready*, *needs your review*, *waiting* or *stays*, always with the reason.
- Coming back to Organize my PC looks at your folders again, and a plan never repeats moves that already happened.
- Confirmation dialogs (for example *Add month folders?*) show their full explanation again.
- **Cleanup accounting (0.10.2):** space now counts as *reclaimed* only when a recycled file no longer exists on the
  drive. A file that someone drags out of the Recycle Bin, or restores under another name, is shown as *taken out of
  the Recycle Bin*, not as freed space.
- **Scans (0.10.3):** a scan reports *done* only once everything about it is saved, so *Scan again* works right away.
  Before, a scan started in the first moment after another one finished could be refused with "A scan is already
  running".

### Known limitations
- Tested only on the developer's Windows 11 PC. Windows 10, other hardware, a clean installation and a standard user
  account are untested, and the automated installer tests were not run for this version.
- Unsigned, so Windows SmartScreen warns. There are no automatic updates.
- Internal NTFS drives only. Links, encrypted or compressed files, cloud placeholders, files without an extension and
  other listed cases stay where they are, each with its reason.
- Recovery is conditional and is not a backup.

The full list is in [docs/FEATURES.md](docs/FEATURES.md#known-limitations).

### Files

| File | Size | SHA-256 |
|---|---|---|
| `STAM-0.10.3a1-win64-setup-unsigned.exe` | 13,931,486 bytes | `991e9cea0d38fcfdf4f1f58473087db35d5054f41b5cb25515b16ae4215c6ae6` |
| `STAM-0.10.3a1-win64-portable-unsigned.zip` | 14,028,875 bytes | `159f3d7d956358e8b93efa2e8898add6315f3fd78caff2b0864c1d17c24a3b76` |
