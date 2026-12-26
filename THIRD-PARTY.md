# Third-party notices

WoW 3.3.5a Widescreen includes or builds on the work below. Each part stays under its
own licence.

## Wow.exe patch: "Allow custom GlueXML"

- Taken from: St0ny's AIO WoW EXE Patcher, patch 19
- Source: https://github.com/Raz0r1337/St0nys-AIO-WoW-EXE-Patcher
- Patch authors, as credited there: Alastor StrixEfuartus / Kebabstorm (fixed by St0ny)
- Used in: `wow-ultrawide.py` and `patch-wow-exe.py`, as the byte changes at file
  offsets 0x1F41BF, 0x415A27, 0x415A3F, 0x415A95, 0x415B46 and 0x415B5F
- Licence: MIT

```
MIT License

Copyright (c) 2026 St0ny (Raz0r1337)

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## Included in the Windows and Linux downloads

These are not part of `patch-wow-exe.py`. Their full licence texts, including those of
the libraries they contain, are in the folders named here, inside `wow-widescreen`.

| Software | Licence | Licence text |
|---|---|---|
| Python 3.12.16, built by python-build-standalone | PSF License | `python/LICENSE.txt` (Windows) or `python/lib/python3.12/LICENSE.txt` (Linux) |
| NumPy 2.5.5 | BSD 3-Clause, plus others for bundled parts | `numpy-2.5.5.dist-info/licenses` |
| Pillow 13.0.0 | MIT-CMU, plus others for bundled parts | `pillow-13.0.0.dist-info/licenses` |

The NumPy and Pillow folders are in `python/Lib/site-packages` on Windows and
`python/lib/python3.12/site-packages` on Linux.

- https://www.python.org
- https://github.com/astral-sh/python-build-standalone
- https://numpy.org
- https://python-pillow.github.io

## Game artwork

World of Warcraft, its artwork and its trademarks belong to Blizzard Entertainment,
Inc. `login.png` is based on Blizzard's key art for Wrath of the Lich King Classic.
The licences above do not cover game artwork. This is an unofficial fan project, not
affiliated with or endorsed by Blizzard Entertainment.
