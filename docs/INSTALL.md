# Install, upgrade and uninstall

## System requirements

| Requirement | |
|---|---|
| **Windows** | 64-bit Windows 11 (x64). Windows 10 version 1809 or later is the intended minimum but **has not been tested**. There is no ARM64 or 32-bit version |
| **WebView2** | The [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/). It is part of Windows 11. If it is missing, Setup explains this and offers to download Microsoft's installer for it, which needs internet. Nothing is downloaded unless you agree |
| **Disk space** | About 30 MB for the program. Scan results, settings and the recovery history are kept separately (see below) |
| **Rights** | No administrator rights. STAM installs for your user account only |
| **Drives it organizes** | Internal NTFS drives. Removable, network, FAT/exFAT and ReFS drives are not organized |

## Download and check

Nothing has been released yet. The release candidate consists of two files with the same app inside:

| File | Use it when |
|---|---|
| `STAM-<version>-win64-setup-unsigned.exe` | You want STAM installed with a Start menu entry and an uninstaller (recommended). |
| `STAM-<version>-win64-portable-unsigned.zip` | You want to run STAM from a folder without installing it. |

Check that the download is the published file. In PowerShell:

```powershell
Get-FileHash .\STAM-<version>-win64-setup-unsigned.exe -Algorithm SHA256
```

The result must match the SHA-256 listed in the release notes. If it doesn't, don't run the file.

## Install

1. Open the downloaded `STAM-<version>-win64-setup-unsigned.exe`.
2. The release is **not code-signed**, so Windows SmartScreen may show *Windows protected your PC*. That warning is
   expected for an unsigned alpha. Choose *More info*, then *Run anyway*, only if the checksum above matched. If you'd
   rather not run unsigned software, wait for a signed release. STAM never asks you to switch off Windows
   protections.
3. Setup installs to `%LOCALAPPDATA%\Programs\STAM`. It adds a Start menu entry, an optional desktop shortcut, and an
   entry in *Settings → Apps → Installed apps*.
4. Start STAM from the Start menu. It opens in its own window. You don't need Python, a browser or a terminal.

**Portable ZIP:** unzip it anywhere and run `STAM.exe`. Nothing is installed. Settings and history go to the same
data folder as an installed copy.

## First use

1. Choose **Organize my PC**, tick the folders STAM may look at, and select **Look at my folders**. Looking changes
   nothing.
2. Read the proposed result. Open any group to see the files and the reasons. Mark anything uncertain the way you
   want it, or leave it for later.
3. Select **Organize my PC** to approve. Watch the progress, then read the results.
4. The **Recovery Center** lists the run and can undo it.

## Upgrade

Download the newer Setup and run it while STAM is closed. Setup asks you to close STAM if it is running. It replaces
the program files and **keeps your data**: settings, scan history and the recovery history. Runs made with the
earlier version can still be reviewed and undone.

What was checked: on the developer's PC, the upgrade from 0.10.0a1 to 0.10.1a1 was done by hand. The version, the
settings and the history were kept, and the dialogs worked. The automated installer and Setup tests last ran on
0.10.0a1 (installing it over 0.9.0a1). They were not run for 0.10.1a1, 0.10.2a1 or 0.10.3a1, because they refuse to run
while STAM is installed on the test PC.

STAM does not update itself. A new version appears only when you download and run its Setup.

## Uninstall

Use *Settings → Apps → Installed apps → STAM → Uninstall*. This removes the program files, the shortcuts and the Apps
entry. **Your data folder is kept**, and the uninstaller tells you where it is. Delete it yourself if you no longer
need the history. Files that STAM organized stay where they are now.

## Where STAM keeps its data

`%LOCALAPPDATA%\STAM` holds scan results, settings, logs and the recovery journal. All of it stays on your PC and
nothing is uploaded. See [Privacy](PRIVACY.md).
