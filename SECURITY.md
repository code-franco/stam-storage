# Security

## Reporting a vulnerability

**A private reporting channel has not been set up yet.** Until one is listed here, don't post the details of a
security problem anywhere public.

A good report names the STAM version, your Windows version, what an attacker could do, and the steps to reproduce
it. Don't include your own personal files or paths. STAM is maintained by one independent developer, so there is
no bounty and no guaranteed response time.

Supported versions: none yet, because nothing has been released.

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

## Known gaps

- The release candidate is **not code-signed**, so Windows SmartScreen warns about it.
- STAM has not had an independent security audit. The developer's own reviews and the automated tests ran on one PC.
