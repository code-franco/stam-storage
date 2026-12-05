# How STAM works

STAM does one thing at a time, and it tells you each time. It looks, then it proposes, and it changes files only
after you approve. This page explains what happens at each step, in plain words.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../media/readme/flow-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="../media/readme/flow-light.png">
  <img src="../media/readme/flow-dark.png" width="100%" alt="Six steps: look, plan, approve, checkpoint, move and verify, undo.">
</picture>

## 1. Look

You start with **Organize my PC** and tick the folders STAM may read. STAM finds them through Windows, so
redirected folders are found too. It also finds the folders that screen recorders save to, from the recorders'
own settings.

Looking reads names, sizes, dates and, for some files, a few bytes of their content: a photo's capture date, or what
kind of file it really is. It never changes, opens or runs anything. Shortcuts are read as data.

## 2. Plan

STAM proposes a place for every file it can organize, and gives each file one of these outcomes:

| Outcome | Meaning |
|---|---|
| **Ready to organize** | STAM knows where it goes, and why |
| **Needs your review** | The evidence is not strong enough to decide alone. Your answer is respected; doing nothing is fine too |
| **Waiting for a moment** | It changed in the last minutes, so it may still be in use. The plan shows when the wait ends |
| **Stays where it is** | Kept on purpose, with the reason. For example, it belongs to a program or a game, it is a cloud placeholder or in use, or this version doesn't organize that kind of file |
| **Already organized** | It is already in a structure STAM recognizes, and it is kept as it is |

Some examples of where files go:

| Kind of file | Goes to |
|---|---|
| Game clip | `Gaming Clips\<Game>\<Year>\<MM - Month>`, only when the evidence is strong (the name a recorder wrote, or an exact game folder) |
| Screenshot, screen recording | `<Year>\<MM - Month>`, next to the year folders already there |
| Photo | By the date stored inside it, or `Photos\Undated`. A file's modified date is never taken for a capture date |
| Other picture | Windows' *Saved Pictures* |
| Desktop shortcut | Grouped by the program it opens |

File names never change. A library you already organized is recognized and left as it is, and new files follow its
layout.

## 3. Approve

One approval covers the whole plan. At that moment STAM checks every part again: the files, their sizes and
identities, the destinations, free space and your guardrails. A plan that is too old, or no longer matches the
files, can't be approved. Look again, and you get a fresh one.

## 4. Checkpoint

Before the first file moves, STAM saves a **checkpoint**, a record of the whole run: every file, where it is, where
it goes, its size and its identity. If the checkpoint can't be saved, nothing moves.

## 5. Move and verify

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../media/readme/transfer-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="../media/readme/transfer-light.png">
  <img src="../media/readme/transfer-dark.png" width="100%" alt="Across drives: copy, read back and compare SHA-256, check the rest, give the copy its name, remove the original. On the same drive: check again, hold the file, rename into place, only when the file ends up exactly as a verified copy would; otherwise the verified copy, on the same drive.">
</picture>

- **On the same drive**, STAM can rename the file into its new folder instead of copying it. It does that only
  when it has confirmed two things: both places are on the same drive, and after the rename the file will have
  exactly the permissions a verified copy would get. The file is checked again, other programs are kept from
  writing to it, and the open file is renamed, never replacing anything. It stays the same file: same content,
  times and permissions, nothing copied.
- **In every other case it takes the verified copy**, the same as across drives but on the same drive. That
  happens when the permissions would differ, when either condition can't be confirmed, and for an undo that must
  prove a copied file's content.
- **The verified copy:** the file is copied into a staging folder on the destination drive. The copy is read back
  and compared with the original by SHA-256. Its times, attributes and extra data streams are checked, and so are
  any permissions the file has of its own. Only then does the copy get its final name, and only then is the
  original removed. If anything doesn't match, the copy is thrown away and the original stays.
- **A file that is in use stays.** If another program has it open, or its name is taken at the last moment, the
  file is left where it is and reported.
- **Nothing is overwritten.** If a name is taken at the last moment, that file is left alone and reported.
- **Each step is written down before it happens.** After a crash or a power cut, the next start compares the record
  with the real files and shows what finished.

## 6. Results and undo

The results page shows what really happened: what moved, what waited, what stayed, and why. Organizing within one
drive frees no space, and the results say so.

The **Recovery Center** lists every run. It can put back single files or a whole run, and resume a run that was
interrupted. An undo is itself a verified move, with its own checkpoint. It works only while the files are still
where STAM put them; see [How recovery works](RECOVERY.md).

## Also in STAM

- **Cleanup** finds exact duplicates, old installers, unpacked archives and old temporary files. Approved files go
  to the Windows Recycle Bin only.
- **Analyzer**, **What changed** and **Drive Health** only read.
- **Rules and Automation** can watch a folder while STAM is open and collect new files for your review.

All of it is listed, with its limits, in [Features](FEATURES.md).
