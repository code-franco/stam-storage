# STAM Privacy Policy

Publisher: Franco De Leon, an independent developer · Effective: December 7, 2026 · Privacy
requests: [privacy@stamstorage.com](mailto:privacy@stamstorage.com)

## In short

**The publisher collects nothing through STAM.** STAM has no account, no telemetry, no analytics, no advertising, no
uploads and no online AI. What STAM reads stays on your PC, and what it keeps is stored on your PC only. The
publisher sells no data.

## What this covers

The STAM app for Windows, its installer, and messages you send to the publisher about them. It doesn't cover Windows
or Microsoft Edge WebView2 (Microsoft's terms and your Windows settings apply), GitHub, which hosts the downloads and
the support pages under its own privacy statement, or the STAM website, which has its own privacy page.

## What STAM reads on your PC

- **Files in the folders and drives you choose:** their names, sizes and dates.
- **File contents, only to:** verify a copy; read a capture date from photo and video headers; recognise a file's
  real type from its first bytes; and, in Cleanup, compare files of equal size and read the index of ZIP archives
  (never unpacked).
- **For Organize my PC:** Windows' list of installed programs; the library lists of Steam and Epic; the
  recording-folder settings of OBS and NVIDIA; desktop shortcuts, read as files and never run.
- **For Drive Health:** what your drives report about themselves.
- **For Cleanup:** the Recycle Bin's size settings and contents.

## What STAM keeps on your PC, and for how long

Everything is kept in `%LOCALAPPDATA%\STAM`.

| What | Contains file names | How long |
|---|---|---|
| Scan results | yes | replaced by each scan |
| Scan history | yes | the newest 10 scans by default (2–50); can be switched off or cleared in Settings |
| Operation history and recovery records | yes | never cleared automatically, so that runs can be undone |
| Log | no (paths are replaced by `<path>`) | grows slowly; can be deleted while STAM is closed |
| Settings, Drive Health readings (drives identified by a one-way hash), window working files | no | until cleared or deleted |
| Diagnostic report and recovery manifest | the manifest does | only when you save one, until you delete it |
| Instance record (lets a second start bring the open window forward) | no | while STAM is open; removed when it closes |

Uninstalling keeps this folder, so that a reinstall keeps your history. Deleting the folder removes everything STAM
kept, and with it the ability to undo past runs. Settings → Privacy and data shows what is kept, with sizes.

## Network

- **STAM's own code makes no internet connection.** It talks only to itself on your PC (`127.0.0.1`), and it has no
  update check.
- **STAM's window is drawn by Microsoft Edge WebView2**, a Windows component whose processes may connect to
  Microsoft. STAM sends nothing through them.
- **The installer** connects only if WebView2 is missing. It first explains what it will download; clicking **Next**
  downloads Microsoft's WebView2 installer from go.microsoft.com, and **Cancel** stops Setup without downloading.
- **Windows** (SmartScreen and certificate checks) may contact Microsoft when you download or run STAM.
- **Downloads are served by GitHub.** The publisher sees only totals, such as how many times a file was downloaded,
  not who downloaded it.

## Messages you send to the publisher

You choose what you send. It is used only to answer you, to fix problems and to improve STAM.

- **GitHub Issues are public.** Anyone can read them. Don't post file names, folder paths, screenshots of your own
  folders, recovery manifests or other personal details. A diagnostic report saved by STAM contains only counts,
  versions and states; read it before you attach it.
- **Security reports** made through GitHub's private vulnerability reporting are not public: you and the publisher
  (and GitHub) can see them, unless the publisher later publishes an advisory about the fix.
- **E-mail** to support@stamstorage.com, privacy@stamstorage.com or legal@stamstorage.com is read only by the publisher. These addresses
  are forwarded to the publisher's mailbox by Cloudflare Email Routing; Cloudflare and the mailbox provider
  handle the message under their own terms.
- **How long:** e-mail is kept until the conversation ends, plus up to 12 months, then deleted. Issues and reports
  stay on GitHub until they are deleted. On request, the publisher deletes your e-mail and deletes or edits the
  issues you name, as far as GitHub allows.
- **Your requests:** to ask what the publisher holds about you, or to have it deleted, write to
  [privacy@stamstorage.com](mailto:privacy@stamstorage.com).

## Changes

A changed policy is published with a new effective date before it applies. If an optional update check is ever
added, it will be off until you turn it on and will send no identifying data.
