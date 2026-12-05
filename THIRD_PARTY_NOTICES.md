# Third-party notices

STAM includes the open-source components and assets listed below. Each one stays under its own license. The full
license texts are shipped with the program, in its `licenses` folder (`licenses\THIRD-PARTY-NOTICES.txt` and one
file per component), in both the installer and the portable ZIP. This list matches STAM 0.10.3a1.

## Included in the program

| Component | Version | License |
|---|---|---|
| CPython runtime, including OpenSSL, SQLite, libffi, bzip2, liblzma, expat and mpdecimal | 3.13.6 | PSF-2.0 and the licenses listed in Python's `LICENSE.txt` |
| Microsoft Visual C++ runtime (included with Python) | — | Microsoft redistributable terms, as covered by Python's license file |
| pywebview | 6.2.1 | BSD-3-Clause |
| pythonnet | 3.2.1 | MIT |
| clr_loader | 0.3.1 | MIT |
| cffi | 2.1.1 | MIT-0 |
| pycparser | 3.12 | BSD-3-Clause |
| bottle | 0.13.5 | MIT |
| proxy_tools | 0.1.0 | Declared MIT in its package metadata; the project's own license file is a 2-clause BSD text (both are shipped) |
| typing_extensions | 4.16.0 | PSF-2.0 |
| setuptools (support files) | 84.2.1 | MIT, plus the licenses of its vendored packages |
| Microsoft WebView2 SDK libraries (included with pywebview) | 1.0.3856.49 | BSD-3-Clause-style license, Copyright (C) Microsoft Corporation |
| PyInstaller bootloader | 6.22.3 | GPL-2.0-or-later with the bootloader exception, which allows any license for the built program |

## Fonts and icons

| Asset | Version | License |
|---|---|---|
| Mona Sans | 5.3.0 (Fontsource) | SIL Open Font License 1.1, Copyright 2022 The Mona Sans Project Authors |
| Hubot Sans | 5.3.0 (Fontsource) | SIL Open Font License 1.1, Copyright 2021 The Hubot Sans Project Authors |
| JetBrains Mono | 5.3.0 (Fontsource) | SIL Open Font License 1.1, Copyright 2020 The JetBrains Mono Project Authors |
| Lucide icons (only the icons the app uses) | 1.87.0 | ISC, Copyright (c) Lucide Icons and Contributors |

The fonts are included unchanged.

## The installer

Setup is built with **Inno Setup**, Copyright (C) Jordan Russell and Martijn Laan. Its own copyright notices are kept
in the installer, as its license requires.

## Used, but not included

- **Microsoft Edge WebView2 Runtime.** It is part of Windows 11. If it is missing, Setup offers to download Microsoft's
  installer for it. It is not redistributed with STAM.

## In this repository's pictures

The screenshots show STAM's interface, which uses the fonts and icons above. The README graphics are drawn with the
same fonts (Mona Sans, Hubot Sans and JetBrains Mono, SIL Open Font License 1.1) and Lucide icons (ISC License,
Copyright (c) Lucide Icons and Contributors). No font or icon file is included in this repository.

Project pages: [Mona Sans and Hubot Sans](https://github.com/github/mona-sans),
[JetBrains Mono](https://github.com/JetBrains/JetBrainsMono), [Lucide](https://lucide.dev),
[pywebview](https://github.com/r0x0r/pywebview), [Python](https://www.python.org),
[PyInstaller](https://pyinstaller.org), [Inno Setup](https://jrsoftware.org/isinfo.php).

## STAM's own artwork

STAM's name, wordmark, Companion mascot and app icon are not third-party assets. They were made for STAM, without
third-party models, textures, stock images or fonts. This repository grants no license to use them.
