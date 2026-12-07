# Security

## Reporting a vulnerability

Report it **privately** through GitHub: open the repository's **Security and quality** tab and choose **Report a
vulnerability**, then **Submit report** ([direct link](https://github.com/code-franco/stam-storage/security/advisories/new);
a GitHub account is needed). The report is not public: only you and the developer can see it.
Don't post the details of a security problem in an issue or anywhere public. Without a GitHub account, write to
[support@stamstorage.com](mailto:support@stamstorage.com) with "Security report" in the subject, and
without the details at first: the developer replies and agrees with you how to send them.

A good report names the STAM version, your Windows version, what an attacker could do, and the steps to reproduce
it. Don't include your own personal files or paths. STAM is maintained by one independent developer, so there is
no bounty and no guaranteed response time. Fixes are published as new versions.

## Supported versions

| Version | Supported |
|---|---|
| 0.10.6a6 (alpha) | yes: the only released version |

There are no automatic updates. Install a newer version by running its Setup.

## How STAM is built to be safe

- **Files change only through a plan you approved.** The app checks the exact approved plan, by its id and a hash,
  and checks every file again before touching it. The page in STAM's window can't name a file or folder to act on.
  Folders come from the Windows folder dialog or from your approved list of known folders.
- **No permanent deletion.** Cleanup can only hand files to the Windows Recycle Bin. Nothing in STAM can empty the
  Recycle Bin or change its settings.
- **Local only.** The app's interface talks to its own process through a local server on `127.0.0.1`. That server
  uses a token that changes on every launch, checks the Host and Origin of every request, applies a strict content
  security policy, and serves only a fixed list of files.
- **Nothing runs while STAM is closed.** STAM installs no services, startup entries or scheduled tasks, and it
  doesn't start with Windows.
- **While STAM is open, it works only on what you started or turned on:** scans you start, moves you approve, and
  rules you switched on. Those rules watch their folders and collect new files for your review; they don't move
  your files on their own. STAM's window runs on Microsoft Edge WebView2, whose own processes can open connections
  to Microsoft while the window is open ([Privacy](docs/PRIVACY.md#network)).
- **No administrator rights.** STAM installs for your user account and doesn't change Windows security settings.
- **Shortcuts and scripts are never run** while STAM looks at your folders.
- **Signed releases.** The installer and `STAM.exe` are signed by **Franco De Leon** and timestamped. Check the
  signature (Properties → Digital Signatures) and the SHA-256 in the release notes before you run a download.

## Known gaps

- STAM has not had an independent security audit. The developer's own reviews and the automated tests ran on one PC.
- The publisher is new, so Windows SmartScreen may still warn until the signature has built a reputation.
