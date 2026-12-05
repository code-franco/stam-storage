# Engineering notes

How STAM moves people's files without gambling on them, and how that is checked. These are notes from the
implementation; the source code itself is private.

## The problem

Game captures, screenshots and downloads pile up in a few folders, often on the system drive. Moving them by hand
gives no preview, no verification and no record, and an interrupted move leaves no way back. Most "cleaner" tools
take the opposite approach and delete things based on guesses. STAM's rule is that **a file is touched only through
a plan the person approved, and only in a way that can be checked**.

## Architecture

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../media/readme/architecture-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="../media/readme/architecture-light.png">
  <img src="../media/readme/architecture-dark.png" width="100%" alt="One STAM.exe process: a WebView2 window, a local API on 127.0.0.1, a read-only side for looking, an organizer whose only path is support check, planner, approved plan, checkpoint, transfer engine and SQLite journal, and Windows called directly through ctypes.">
</picture>

```
STAM.exe (one process)
├─ native window: pywebview → Microsoft WebView2
├─ local API on 127.0.0.1 (per-launch token, Host/Origin checks, strict CSP, fixed file list)
├─ read-only side: scanner, categorizer, known-folder and recorder discovery, knowledge catalog, analysis
└─ organizer: support contract → planner → approved plan (id + hash) → checkpoint → transfer engine → journal
```

- **Python 3.13, standard library only** for the app's logic. Windows is called directly through `ctypes`: file
  identity, handles, streams, permissions, volumes, the Recycle Bin and known folders.
- **Plain HTML/CSS/JavaScript** for the interface, with no framework and no build step. All text that comes from the
  PC is escaped before it is shown.
- **PyInstaller** packs it into one folder; **Inno Setup** builds a per-user installer without administrator rights.

## Decisions that mattered

**Plans are exact and are checked twice.** A plan lists every file with its size, its NTFS identity and its
destination. Approval names the plan by id and hash. The backend rejects a plan that is too old, changed, or made
under different guardrails, and checks each file again on the open handle immediately before it moves.

**A checkpoint before the first file.** The SQLite journal records the whole operation before anything changes, and
then each step before it happens. After a crash or power loss, the next start reconciles the journal with the real
files and offers to resume. If the checkpoint can't be written, nothing moves.

**Verify, then commit; never overwrite.** Across drives:

1. copy into a staging folder on the destination drive;
2. read the copy back with caching disabled and compare SHA-256 with the source (read through a handle that blocks
   writers);
3. compare named streams, times and attributes;
4. give the copy its final name with a no-replace rename;
5. only then remove the original.

On the same drive, a guarded no-replace rename can replace the copy. The open file is renamed through a handle
that is checked to be the same file as the one being held, so nothing can swap or change it in between. A rename
is used only when the file's permissions would come out exactly as a copy's. That condition is computed, not
assumed: STAM asks Windows what the destination folder passes on and compares it with what the file has. If the
volumes or the permissions can't be confirmed, or if Windows reports a different drive after all, the file takes
the verified copy on the same drive. An undo that must prove a copied file's content always copies.
A file in use, or a name taken at the last moment, is left where it is.

**Leave it alone rather than approximate.** Links, hard links, encrypted, compressed and sparse files, cloud
placeholders, files open for writing, and files with permissions STAM can't reproduce exactly all stay where they
are, each with its reason. There is no "best effort" fallback.

**Evidence, not confidence scores.** Classification has evidence states (strong or candidate) instead of
percentages. A clip is filed under a game only on strong evidence, such as the recorder's own naming or an exact game
folder. A game being installed is context, not proof. Shortcuts are parsed as data and never run.

**Honest accounting.** Organizing within a drive frees no space, and the results say so. In Cleanup, files in the
Recycle Bin still count as used space. A file counts as reclaimed only when no file with its NTFS identity exists on
the drive any more. A file dragged out of the Recycle Bin is still on the drive, and is reported that way.

**No unattended changes to a person's files.** Rules can watch folders while STAM is open and collect new files for
review. The automatic mode is experimental and gated to generated sample folders. STAM installs no services,
startup entries or scheduled tasks.

## How it is tested

- **Real files, generated for each test**, in uniquely named folders that the tests own and remove. Personal files
  are never part of a test.
- **Fault injection:** interruptions at each step of a move, a missing drive, a full destination, a file changed
  between preview and move, and a name taken at the last moment.
- **Mutation check:** each safety mechanism (38 at the time of writing) is removed in turn, and the test suite
  must fail every time. A mechanism whose removal goes unnoticed counts as untested.
- **The packaged program is tested too.** The whole Organize my PC sequence runs against the built `STAM.exe`:
  look, plan, approve, real files checked by SHA-256, a second batch, a repeat run, optional month folders, restart
  and undo. The page is driven in headless Chrome against the packaged app's local server. Separate tests drive the
  native WebView2 window and the Windows folder dialog.
- **A content audit of every release artifact** searches the installer, the ZIP and every module inside the
  executable for personal paths, machine names, keys and unintended files.
- **A second machine.** The core suites and the packaged program also run on a GitHub-hosted Windows Server 2022
  machine. The first runs there found real differences, all in the tests:
  - The runner's C: drive is labelled "Windows". A privacy test checks that no drive label appears in the
    diagnostic report, and it matched the report's own `windows` section. The test now reads the report by its
    schema.
  - The temp folder appears in its short 8.3 form (`RUNNER~1`). Shortcuts are now compared by file identity, not by
    path strings.
  - New files did not take their folder's permissions. STAM refused to rename those files and used the verified
    copy, exactly as designed. The tests had assumed renames; now each test asks Windows which method applies, and
    checks both.

  The product change that came out of it: a copy of a file that only inherits its permissions now gets exactly what
  its new folder passes on, checked before the original is removed. That change is in the later source that passed
  CI (`1df4a91`), not in the 0.10.3a1 release candidate (`c27512f`). [Release status](STATUS.md) has the details.

## Honest limits

Hands-on testing happened on **one Windows 11 PC**, and the automated tests ran there and on one cloud Windows
Server machine. Other PCs, Windows 10, a clean installation, a standard user account, hard disks and screen readers
are untested. The releases are unsigned, and there has been no independent
security audit. These limits are listed rather than hidden: see [FEATURES.md](FEATURES.md#known-limitations).
