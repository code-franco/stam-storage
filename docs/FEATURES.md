# What STAM 0.10.6a6 does, and what it does not

STAM is an **alpha**, signed by its publisher, Franco De Leon. Everything below is covered by automated tests on
one Windows 11 Pro PC (x64), and the installed signed program was accepted by hand there. Nothing has been tested
on another PC, on Windows 10, on a clean Windows installation, or under a standard user account. Details:
[Release status](STATUS.md).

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

STAM 0.10.6a6 is an **alpha**: an early test version, signed by its publisher, Franco De Leon.

- **Tested on one PC** (Windows 11 Pro 23H2, x64), by the developer. Windows 10 (1809 or later is the intended
  minimum), other hardware, a clean Windows installation and a standard user account are untested. There has been no
  independent testing or security audit.
- **Windows x64 only.** No ARM64, 32-bit or macOS version.
- **SmartScreen may still warn.** The installer is signed, but the publisher is new and Windows builds trust over
  weeks of downloads. Check that the warning names **Franco De Leon**.
- **No automatic updates.** To upgrade, run the newer Setup; your settings and history are kept.
- **Internal NTFS drives only.** Removable, network, FAT/exFAT and ReFS drives are not organized.
- **What is left where it is**, each with its reason: links and hard-linked files; encrypted, compressed or sparse
  files; cloud placeholders (online-only files); files open for writing; hidden, system or read-only files; files
  with special permissions STAM can't reproduce exactly.
- **Files without an extension**, and kinds without a built-in template, are listed as *not organized by this
  version*. STAM never renames files.
- **Very long paths:** a folder whose path is longer than 260 characters is reported as unreadable in a scan and not
  entered. Moves handle long paths.
- **Hard links** are skipped when organizing and cleaning, but the scan doesn't detect them, so their space can be
  counted more than once in the overview.
- **Game recordings:** a folder you named after a game counts as strong evidence; an installed game alone never does.
  Ambiguous names wait for your decision.
- **Recovery is conditional and is not a backup.** STAM can't bring back files deleted or changed outside STAM, or
  files on a drive that failed.
- **Cleanup only uses the Recycle Bin**, and STAM never empties it. Emptying the Recycle Bin yourself makes those
  files unrecoverable, also through STAM. Restoring from a very full Recycle Bin is slow. After a restore, Windows may
  keep its own small record in the Recycle Bin folder; STAM leaves Windows' records alone.
- **Reopening right after closing during a large move:** a close lets the current file finish first, which can take
  up to about a minute. Starting STAM again in that time may show "already running but is not responding". Wait until
  it has closed, then start it again.
- Changes per individual run (rather than between scans) are not shown yet.
- STAM's window is drawn by Microsoft Edge WebView2, which may connect to Microsoft; STAM's own code never connects to
  the internet ([Privacy](PRIVACY.md#network)).
