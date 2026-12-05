# Release status

**STAM is an alpha. Nothing has been released yet.**

| What | Now |
|---|---|
| **Candidate** | 0.10.3a1, the candidate for the first public alpha. Not published, not code-signed |
| **Platform** | 64-bit Windows 11. Windows 10 (1809 or later) is the intended minimum but is untested |
| **Downloads** | None. Nothing has been released |
| **Updates** | STAM does not update itself |

## The release candidate and the source that passed CI

These are two different things. Only the first is the release candidate.

| | Release candidate 0.10.3a1 | The later source that passed GitHub Actions |
|---|---|---|
| **Source commit** | `c27512f` | `1df4a91`: the candidate's source plus one product change and test corrections (below) |
| **Built** | On the developer's PC | On a GitHub-hosted machine, during the CI run |
| **Files** | The installer and the ZIP listed in the [release notes](../RELEASE_NOTES.md), with their checksums | Build files with the same `0.10.3a1` names but different contents and checksums. They are not the release candidate and are not offered for download |
| **Tested** | 31 suites on the developer's PC; hands-on recheck not done | The core suites and the packaged program on the cloud machine |
| **Copies of files that only inherit their permissions** | Keep what Windows gave the new file (on the developer's PC, that is what the folder passes on) | Are given exactly what the new folder passes on, checked before the original is removed |

The pictures in this repository were made with the release candidate.

## What was tested, and where

STAM is made and tested by one developer.

| Kind of testing | Where | Version | Result |
|---|---|---|---|
| Automated: 31 suites, including the interface in a headless browser, the native window and folder dialog, and the packaged program | The developer's PC (Windows 11 Pro 23H2, x64) | 0.10.3a1 | All 31 passed. The automated installer tests were not run for this version, because they refuse to run while STAM is installed on that PC |
| Hands-on use by the developer | The same PC | 0.10.1a1, the previous candidate | Accepted |
| Hands-on recheck of what changed since then | The same PC | 0.10.3a1 | **Not done yet** |
| Automated on a cloud machine: the core suites and the packaged program | A GitHub-hosted Windows Server 2022 machine (GitHub Actions) | Source commit `1df4a91`, later than the candidate (see above) | Passed |

### The cloud run

On 5 December 2026, GitHub Actions run 3 of the private development repository passed, for source commit `1df4a91`,
not for the release candidate's `c27512f`. It ran on a GitHub-hosted Windows Server 2022 machine, as an administrator.

- **Core suites, 13 in all:**
  - 11 test suites with 329 tests, covering the transfer engine, same-drive moves, permissions, recovery and the
    journal, automation, Smart Organize, Cleanup and the API;
  - an end-to-end run of Organize my PC through the API (45 checks);
  - a mutation check: each of 38 safety mechanisms is removed in turn, and the tests must fail every time.
- **The packaged program, built on that machine from `1df4a91`:** it starts without Python and answers its API. It
  survives being killed in the middle of a move, then resumes and undoes (29 checks). It passes the verification
  kit, which moves sample files and moves them back (37 checks).
- **Not covered there:** the interface tests, the native window and folder dialog, the installer, and any hands-on
  use.

Why the source changed: on that machine, newly created files did not take their folder's permissions. STAM
handled this safely, using its verified copy instead of a rename, but the tests had assumed renames and failed.
The tests were corrected, and the product change in the table above was made. **That change is not in the 0.10.3a1
release candidate.** Whether the candidate is released as built, or replaced by a new version that includes the
change, has not been decided.

A passing run on one cloud machine is not a compatibility claim. It doesn't cover other PCs, Windows 10, other
hardware or a standard user account.

## Not done

- No testing on another PC, on Windows 10, on a clean Windows installation, or under a standard user account
- No code signing, so Windows SmartScreen warns
- No independent security audit, and no testing with screen readers
- No Microsoft Store listing, and no website yet

See also the [known limitations](FEATURES.md#known-limitations).
