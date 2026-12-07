# Checkpoints, verified transfers and recovery

STAM changes files only after you approve a plan. Before it changes anything, it writes a record that it can use to
undo the change. This page explains what that record can do, and what it can't.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../media/readme/recovery-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="../media/readme/recovery-light.png">
  <img src="../media/readme/recovery-dark.png" width="100%" alt="What STAM records: a checkpoint of the whole run before the first file moves, a journal entry before and after each step, and an undo that is a new verified move with its own checkpoint. When a file can go back: it is still where STAM put it, unchanged; its original place is free; its drive is connected. Otherwise STAM refuses for that file and shows why.">
</picture>

## Before the first file moves

- **Every part of the plan is checked again** when you approve it: the files, their sizes and identities, the
  destinations, free space and your guardrails. A plan that is too old, or that no longer matches the files, can't
  be approved.
- **A recovery checkpoint is saved first.** It records every file the run will touch: where it is, where it will go,
  its size and identity. If the checkpoint can't be saved, nothing moves.
- **Nothing is ever overwritten.** If the destination name is taken, that file waits for your decision.

## While files move

- **Another drive: a verified copy.** The file is copied into a staging folder on the destination drive. The copy
  is read back from the drive and compared with the original by SHA-256, and its times, attributes and extra data
  streams are checked. Only then does the copy get its final name and the original is removed. If any check fails,
  the copy is discarded and the original stays.
- **Same drive: a guarded rename, when it is safe.** The file is checked again, held so no other program can write
  to it, and renamed into its new folder without replacing anything. Windows keeps it as the same file. This is
  fast, and it frees no space.
- **When a rename is not used.** A rename keeps a file's permissions, while a copy takes on what its new folder
  passes on. STAM renames only when it has confirmed the file will end up exactly as a verified copy would. If the
  two would differ, or STAM can't confirm it, the file takes the verified copy instead, on the same drive. So the
  result is the same either way.
- Each step is written to the journal before it happens. If STAM, Windows or the power stops in the middle, the next
  start compares the journal with the real files and shows what finished. Unfinished parts can be resumed.

## Undo

The **Recovery Center** lists every run with its checkpoint. You can:

- undo a whole run, or restore single files;
- search and inspect a run file by file;
- resume a run that was interrupted.

An undo is a new, verified move in the opposite direction, with its own checkpoint.

## When recovery is not possible

Recovery is **conditional**. It needs the files to still be where STAM put them, and their original places to be
free. STAM refuses, and says why, when:

- a file was changed, renamed, moved or deleted outside STAM after the run;
- something now occupies the original name, because STAM will not replace it;
- a later run moved the same file again (undo the later run first);
- the drive is missing or failed.

**A checkpoint is a record, not a backup.** It doesn't keep copies of your files. Keep your own backups of anything
you can't replace.

## Cleanup and the Recycle Bin

Cleanup hands approved files to the **Windows Recycle Bin** only. STAM never empties the Recycle Bin and never
deletes permanently. The Recovery Center can put those files back in their original folder, as long as they are
still in the Recycle Bin. If another file has taken the name meanwhile, the restored file gets a free name beside it,
such as "name (2)"; nothing is replaced.

How Cleanup counts space:

| Shown as | Meaning |
|---|---|
| Estimated | What the selected files take up now. This is a preview, and nothing has happened yet. |
| In the Recycle Bin | Files that are still in the Recycle Bin. They still use space until you empty the bin in Windows. |
| Reclaimed | Files that have left the Recycle Bin and no longer exist anywhere on that drive (for example because you emptied the bin). This is the only figure counted as space freed. |
| Taken out of the Recycle Bin | Files that left the Recycle Bin but are still on the drive (dragged out, or restored under another name). They are not counted as reclaimed. |
| Restored | Files that are back at their original place. |

Organizing within one drive frees no space, and moving to another drive frees space on one drive by using it on the
other. The results say which applies.
