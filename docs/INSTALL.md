# Install, upgrade and uninstall

## System requirements

| Requirement | |
|---|---|
| **Windows** | 64-bit Windows 11 (x64). Windows 10 version 1809 or later is the intended minimum but **has not been tested**. There is no ARM64 or 32-bit version |
| **WebView2** | The [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/). It is part of Windows 11. If it is missing, Setup explains what it would download: **Next** downloads Microsoft's installer for it (this needs internet), **Cancel** stops Setup without downloading anything |
| **Disk space** | About 30 MB for the program. Scan results, settings and the recovery history are kept separately (see below) |
| **Rights** | No administrator rights. STAM installs for your user account only |
| **Drives it organizes** | Internal NTFS drives. Removable, network, FAT/exFAT and ReFS drives are not organized |

## Download and check

Download `STAM-0.10.6a6-win64-setup.exe` from the
[0.10.6a6 release page](https://github.com/code-franco/stam-storage/releases/tag/v0.10.6a6). Before you run it:

1. **Check the SHA-256.** In PowerShell:

   ```powershell
   Get-FileHash .\STAM-0.10.6a6-win64-setup.exe -Algorithm SHA256
   ```

   The result must be `4eba5c7f8be71f9234fb2b266e05806c8031740061dad50e7232bd09882e6b97`, as in the release's
   `SHA256SUMS.txt` and in the [release notes](../RELEASE_NOTES.md). If it isn't, don't run the file.
2. **Check the signature.** Right-click the file → *Properties* → *Digital Signatures*. The signer must be
   **Franco De Leon**, and *Details* must say *This digital signature is OK*. The certificate was issued through
   Microsoft's code-signing service (issuer: *Microsoft ID Verified CS EOC CA 03*). It is valid for only a few days,
   as all certificates from that service are; the signature is timestamped, so it stays valid after that.

## Install

1. Open `STAM-0.10.6a6-win64-setup.exe`.
2. Windows SmartScreen may show *Windows protected your PC*. The file is signed, but the publisher is new, and
   Windows builds trust over weeks of downloads. Choose *More info*, check that the publisher is **Franco De Leon**,
   then *Run anyway*. If a different publisher or *Unknown publisher* is shown, don't run it. STAM never asks you to
   switch off Windows protections.
3. Setup installs to `%LOCALAPPDATA%\Programs\STAM`. It adds a Start menu entry, an optional desktop shortcut, and an
   entry in *Settings → Apps → Installed apps*, which names Franco De Leon as the publisher.
4. Start STAM from the Start menu. It shows a start-up screen, then opens in its own window. You don't need Python, a
   browser or a terminal.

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

What was checked, on the developer's PC: the automated installer tests installed 0.10.6a6 over an earlier signed
test version (0.10.6a5) and over 0.4.0a1, uninstalled it, and checked that the data was kept. The developer's own
installation was then upgraded in place from 0.10.6a5, and the version, the publisher, the settings and the recovery
history were checked by hand.

STAM does not update itself. A new version appears only when you download and run its Setup.

## Uninstall

Use *Settings → Apps → Installed apps → STAM → Uninstall*. This removes the program files, the shortcuts and the Apps
entry. **Your data folder is kept**, and the uninstaller tells you where it is. Delete it yourself if you no longer
need the history. Files that STAM organized stay where they are now.

## Where STAM keeps its data

`%LOCALAPPDATA%\STAM` holds scan results, settings, logs and the recovery journal. All of it stays on your PC and
nothing is uploaded. See [Privacy](PRIVACY.md) and the [privacy policy](../PRIVACY_POLICY.md).
