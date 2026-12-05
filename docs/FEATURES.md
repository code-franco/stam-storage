# What STAM 0.10.3a1 does, and what it does not

STAM is an **alpha**. Everything below is covered by automated tests on one Windows 11 Pro PC (x64), and was used
by hand there in the previous candidate, 0.10.1a1. The hands-on recheck of 0.10.3a1 is still to be done. Nothing has
been tested on another PC, on Windows 10, on a clean Windows installation, or under a standard user account. The
releases are not code-signed. Details: [Release status](STATUS.md).

## Capabilities

| Area | What it does | Boundaries |
|---|---|---|
| **Organize my PC** | Finds Desktop, Downloads, Pictures, Screenshots and Videos through Windows (redirected folders included) and recorder folders through the recorders' own settings, then proposes where each file belongs. No custom rules are needed. | Looks only at the folders you approve. Each file gets one outcome with its reason: *Ready to organize*, *Needs your review*, *Waiting for a moment*, or *Stays where it is* (kept on purpose, not available, not organized by this version, or already organized). |
| Game clips | `Gaming Clips\<Game>\<Year>\<MM - Month>\<original name>` | Filed under a game only on strong evidence: the name a recorder wrote, or an exact game folder. A game that is merely installed on the PC doesn't count. Ambiguous names (a game called after an ordinary word) wait for your review. |
| Screenshots, screen recordings | `<Year>\<MM - Month>`, next to existing year folders | Pictures changed in the last 2 minutes, and other files changed in the last 10, wait. The plan shows when the wait ends. |
| Photos and other pictures | Photos go by the date stored inside the file (EXIF, including HEIC/HEIF) or to `Photos\Undated`. Other pictures go to Windows' *Saved Pictures*. | Modified or created dates are never used as a capture date. |
| Documents, downloads, desktop | Documents are sorted by kind, and downloads are filed by the date they arrived (the plan names that date as such). Desktop shortcuts are sorted by the program they open. | Downloads and documents from the last 30 days stay, because they may still be in use. Shortcuts are read, never run. |
| Existing libraries | A library you already organized (for example one folder per game with year folders) is recognized and left alone, and new files follow its layout. | Month folders are added to a year-only library only if you choose that in the plan. |
| **Approval and moving** | One approval covers the whole plan. Every part is checked again and gets a recovery checkpoint before the first file moves. Across drives, files are copied, verified by SHA-256 and only then removed from their old place. On the same drive they are renamed into place when that leaves them exactly as a verified copy would; otherwise they are copied and verified too. | Nothing is overwritten. A file that changed after the preview is left alone and reported. Year and month folders are created only when a file needs them. |
| **Results** | Lists what moved, waited, stayed and failed, with the reasons. | Organizing within one drive frees no space, and the results say so ("None — same drive"). |
| **Recovery Center** | Shows every run with its checkpoint. Restores single files or whole runs, and resumes after an interruption. | Recovery works only while the files are still where STAM put them and their original places are free. A checkpoint is a record, not a backup. See [RECOVERY.md](RECOVERY.md). |
| **Cleanup** | Looks for verified exact duplicates (byte for byte, SHA-256), old installers, archives already unpacked, temporary files older than a week, broken shortcuts, and large files that could live on another drive. | Approved files go only to the Windows Recycle Bin. One copy of a duplicate always stays, and you choose which. STAM never empties the Recycle Bin and never deletes permanently. Files still in the Recycle Bin are not counted as free space. Space is counted as reclaimed only when the file no longer exists on the drive. |
| **Rules and Automation** | Optional rules. While STAM is open, a rule can watch its folder: *Observe* shows what it would do, and *Review* collects new files for your approval. | Nothing watches while STAM is closed, and nothing starts with Windows. Automatic organizing of your own folders is locked; an experimental automatic mode works only on generated sample folders. |
| **Analyzer** | Treemap, sunburst chart and an explorer of a read-only scan, plus a "what if this folder moved?" estimate. | Scanning never changes anything. |
| **What Changed** | Compares two scans by drive, category and folder, including new, changed and moved large files. | A place that couldn't be read is never counted as deleted. A file counts as moved only when its Windows file ID shows it. Changes are not yet attributed to individual runs. |
| **Drive Health** | Shows what drives report about themselves (temperature against their own limits; NVMe wear, spare capacity, data written, power-on time, errors), with a local history and °C/°F. | Documented Windows queries, no administrator rights. No overall health score and no failure prediction. SATA/USB details are limited to what Windows provides without elevation. |
| **Interface** | Light and dark themes, collapsible navigation, an optional companion panel, focus mode, density settings, and reduced or no motion. | |

## Known limitations

- **Tested on one PC** (Windows 11 Pro 23H2, x64). The core automated tests also passed on a cloud Windows Server
  2022 machine, for a later source commit than the release candidate; that is not a compatibility claim. Windows 10, other hardware, a clean installation and a standard
  user account are untested. The automated tests of the 0.10.3a1 installer were not run. See
  [Release status](STATUS.md) and the [install guide](INSTALL.md).
- **Unsigned.** Windows SmartScreen shows a warning, and some antivirus programs are more suspicious of unsigned apps.
- **Windows x64 only.** There is no ARM64, 32-bit or macOS version.
- **Internal NTFS drives only.** Removable, network, FAT/exFAT and ReFS drives are not organized.
- **What is left alone:** links, hard-linked files, encrypted, compressed or sparse files, cloud placeholders
  (online-only files), files open for writing, and hidden, system or read-only files. Files with special
  permissions that STAM cannot reproduce exactly also stay. Each one is listed with its reason.
- **Files without an extension** and file kinds without a built-in template are listed as *not organized by this
  version*. STAM never renames files.
- **Recovery is conditional.** STAM can't bring back files deleted or changed outside STAM, or files on a drive that
  failed.
- **No automatic updates.** To upgrade, download and run the newer installer.
- Changes per individual run (rather than between scans) are not shown yet.
