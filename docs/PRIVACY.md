# Privacy: what STAM reads, keeps and sends

This page describes what STAM 0.10.6a6 does with your information. The publisher's commitments are in the
[privacy policy](../PRIVACY_POLICY.md). This page covers STAM itself, not components that
Microsoft or Windows control. It describes the software; it is not a privacy policy.

## In short

- STAM works on your PC. It has **no account, no telemetry, no analytics, no advertising and no uploads**, and it
  uses no online AI. It classifies your files with rules built into the program.
- What STAM keeps stays in a folder on your PC. It is never sent anywhere.
- STAM's window is drawn by **Microsoft Edge WebView2**, a Windows component. Measured on the developer's PC,
  WebView2's own processes open encrypted connections to Microsoft servers. STAM passes nothing to them; they are
  governed by Microsoft and your Windows settings.

## What STAM reads

- **Names, sizes, dates and identities** of files in the folders you choose to scan or organize.
- **File contents, only when needed:**
  - to verify a copy (SHA-256);
  - to read a capture date (from MP4/MOV, JPEG and HEIC/HEIF files);
  - to recognize what kind of file it really is, from its first bytes;
  - in Cleanup, to compare files of equal size, and to read the list of files inside ZIP archives (they are never
    unpacked).
- **Settings of other programs, read only and never stored:**
  - game launcher manifests and the Windows list of installed programs, to recognize games;
  - screen-recorder settings, to find recording folders;
  - desktop shortcuts, read as files and never run.
- **What your drives report about themselves**, for Drive Health.

## What STAM keeps, and where

Everything is kept in `%LOCALAPPDATA%\STAM` on your PC.

| What | Includes file names? | How long |
|---|---|---|
| Latest scan results | Yes | Until the next scan replaces them |
| Scan history, for What changed | Yes | The newest 10 scans by default. You can change the number, switch it off or clear it in Settings |
| Operation history and recovery checkpoints, including Cleanup and Automation | Yes | Never cleared automatically, because undo depends on them |
| Drive Health history | No. Readings are keyed by a one-way hash, and the serial number is not stored | Until you clear it |
| Log file | No. Paths are replaced by `<path>` before a line is written | Until you delete it |
| Settings | No | Until you change them |

STAM shows this list, with sizes, under **Settings → Privacy and data → What is kept on this PC**. Uninstalling keeps
the folder, so your history survives a reinstall, and the uninstaller tells you where it is. Delete it yourself to
remove everything, including the ability to undo past operations.

A **diagnostic report** (Settings → Diagnostics) is saved only when you ask for it. It contains counts, versions
and states, with no file names or paths. It stays on your PC unless you choose to send it to someone.

## Network

| Part | Behavior |
|---|---|
| STAM's own code | Makes no internet connections: no update check and no telemetry. It listens only on `127.0.0.1`, your own PC, for its own window |
| The window (WebView2) | Shows only STAM's local page. WebView2's own processes contact Microsoft by themselves (measured), and STAM does not turn off their security features |
| Setup | Connects to the internet only if the WebView2 Runtime is missing **and** you agree. It then downloads Microsoft's installer from `go.microsoft.com` |

Whether STAM keeps working with the network switched off was not tested on the developer's PC.
