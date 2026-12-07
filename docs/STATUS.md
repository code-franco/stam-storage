# Release status

**STAM is an alpha.** The current release is the first public alpha.

| What | Now |
|---|---|
| **Version** | 0.10.6a6 (Alpha), published as a GitHub pre-release |
| **Publisher** | Franco De Leon. The installer and the program are signed and timestamped |
| **Download** | `STAM-0.10.6a6-win64-setup.exe` and `SHA256SUMS.txt`, on the [release page](https://github.com/code-franco/stam-storage/releases/tag/v0.10.6a6). How to check them: [Install](INSTALL.md#download-and-check) |
| **Platform** | 64-bit Windows 11. Windows 10 (1809 or later) is the intended minimum but is untested |
| **Updates** | STAM does not update itself |

## What was tested, and where

STAM is made and tested by one developer. Everything below ran on the developer's PC (Windows 11 Pro 23H2, x64),
except the cloud run, and was done on the signed 0.10.6a6 files or on the source they were built from.

| Kind of testing | Result |
|---|---|
| **Automated suites** on the signed program: the core suites, the interface in a headless browser, the native window and folder dialog, start-up and relaunch cases, recovery after the program is killed mid-move, a read-only scan of real folders, and the packaged program | All passed |
| **Installer:** install, upgrade from the earlier signed test version 0.10.6a5 and from 0.4.0a1, uninstall, and rollback to the earlier version | All passed. Each time, the data folder was kept unchanged |
| **Cleanup against Windows' real Recycle Bin**, on a separate virtual test drive, with generated files only | 24 passed, 0 failed. 5 further cases model Windows answers that can't be produced on demand; they run on a simulated Recycle Bin, where they passed |
| **Verification kit** against the signed program: it moves sample files, recycles and restores some, and moves everything back byte for byte | 38 of 38 checks passed |
| **Hands-on acceptance** of the installed signed program by the developer: start-up, version, publisher signature, the Apps entry, settings and recovery history kept after the upgrade, an immediate reopen, a clean close | Passed |
| **Cloud run** (GitHub Actions, a GitHub-hosted Windows Server 2022 machine) on the exact source of this release: core tests with the mutation check (each safety mechanism removed in turn; the tests must fail each time), build, packaging, the packaged program's API, recovery after a kill, and the verification kit | Passed |

A passing run on one PC and one cloud machine is not a compatibility claim.

## Not done

- No testing on another PC, on Windows 10, on a clean Windows installation, or under a standard user account
- No independent security audit, and no testing with screen readers
- The SmartScreen reputation of the new publisher builds only over time, so Windows may still warn
- No Microsoft Store listing

See also the [known limitations](FEATURES.md#known-limitations).
