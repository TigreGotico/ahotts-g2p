# Licensing

<!-- agent-hint
covers: the licences of this package, of the AhoTTS code and of the AhoTTS data
source: LICENSE, pyproject.toml
generated: no
verify: grep -qF 'license = { text = "GPL-3.0-or-later" }' pyproject.toml && grep -q "Version 3, 29 June 2007" LICENSE
see: index.md
-->

This page states which licence applies to each part, so that you can decide whether you can redistribute it.

## This package

`LICENSE` holds the GNU General Public License version 3, and `pyproject.toml` declares `GPL-3.0-or-later`.

The package is a derivative work of AhoTTS: it ports the linguistic rules and ships the dictionaries. No C or C++ source text of AhoTTS is copied into it, and it links no compiled AhoTTS code.

## AhoTTS

AhoTTS is the work of the Aholab Signal Processing Laboratory, University of the Basque Country (UPV/EHU). The license files of [aholab/AhoTTS](https://github.com/aholab/AhoTTS) and [aholab/AhoTTS_Iparrahotsa](https://github.com/aholab/AhoTTS_Iparrahotsa) state:

| Part | Licence | File in the AhoTTS repository |
| :--- | :--- | :--- |
| Code | GPL-3.0+ (the `hts_engine` part is modified BSD) | `COPYRIGHT_and_LICENSE_code.txt` |
| Voice models and linguistic data, Basque and Spanish | Creative Commons Attribution-ShareAlike 3.0 Unported | `COPYRIGHT_and_LICENSE_voices.txt` |

## The dictionaries

The files `ahotts_g2p/*.dic` are AhoTTS dictionaries in their binary HDIC format. The package metadata gives one licence, GPL-3.0-or-later, for all files. The AhoTTS statement above gives CC BY-SA 3.0 for linguistic data. If you redistribute the dictionaries, check which terms apply and keep the Aholab credit.

This credit does not mean that Aholab or UPV/EHU endorses this package.

- AhoTTS: <https://aholab.ehu.eus/>
- Source: <https://github.com/aholab/AhoTTS>
- Which source each engine follows: [Versions](versions.md)

---
[← Reverse engineering](reverse-engineering.md) · [Home](index.md)
