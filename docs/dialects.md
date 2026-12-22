# Use the Northern Basque dialect

<!-- agent-hint
covers: how to select the Northern dialect and what it changes
source: ahotts_g2p/versions.py, ahotts_g2p/g2p.py
generated: no
verify: python -c "from ahotts_g2p import phonemize as p; assert p('egin zuen', dialect='northern') == 'eɣIn swen' and p('bortitz bat', dialect='northern') == 'boʁtIV bAt'"
see: architecture.md
-->

The default engine follows Southern Basque. AhoTTS also has an engine for the continental (Iparralde) varieties, [AhoTTS_Iparrahotsa](https://github.com/aholab/AhoTTS_Iparrahotsa). `dialect="northern"` selects the port of it.

## Example

```python
from ahotts_g2p import phonemize

text = "Euskara Euskal Herriko hizkuntza da."
print(phonemize(text, version="classic"))
print(phonemize(text, dialect="northern"))
```

```text
Ewskaɾa ewskAl erIko iʂkUnPa ðA
Ewʂkaɾa ewʂkAl heʁIko hiskUnVa ðA
```

The Northern engine is for `lang="eu"` only. It ignores `version`, because it is one fork of the `classic` engine.

## Differences

The symbols are the characters of the `native` alphabet. `C` is `tʃ`, `V` is `ts`, and `P` is `tʂ`.

| Spelling or feature | Southern | Northern |
| :--- | :--- | :--- |
| `h` | silent | `h` (`ekharri` gives `ekAʁi`) |
| `ü` | `u` | `y` (`bürü` gives `byʁy`) |
| `u` + `e` | two vowels (`ʂuEn`) | a glide (`swEn`) |
| strong `r` | `r` | `ʁ` |
| `s` | `s` | `ʂ` |
| `z` | `ʂ` | `s` |
| `ts` | `V` | `P` |
| `tz` | `P` | `V` |
| `c` before `e` or `i` | `θ` | `ʂ` |
| `ch` | `C` | `ʃ` |
| `y` | `ʝ` | `ɟ` |
| `n` or `l` after `i`, before a vowel | `ɲ`, `ʎ` | `n`, `l` |
| word-final affricate before a consonant | `tz` and `st` reduce | the affricate stays (`bortitz bat` gives `boʁtIV bAt`) |

The Northern engine also rewrites the French spelling `tch` to `tx`. Stress uses the accentual-group rules of `classic` with the Northern dictionary. Because `u` + `e` is one syllable, short verbs such as `zuen` lose the accent after a conjugated verb: `egin zuen` gives `eɣIn swen`, and the Southern engine gives `eɣIn ʂuEn`.

The Northern output adds three phones:

| SAMPA | IPA | Sound |
| :--- | :--- | :--- |
| `R` | `ʁ` | uvular r |
| `J\` | `ɟ` | voiced palatal stop |
| `y` | `y` | close front rounded vowel |

## Source

* **Engine**: [AhoTTS_Iparrahotsa](https://github.com/aholab/AhoTTS_Iparrahotsa)
  (`libhtts`), Aholab (UPV/EHU) -- a fork of the `classic` AhoTTS engine with
  `PhTIparralde` enabled. The Northern deltas are localised to a handful of
  `eu_*` source files (`eu_phtr.cpp` grapheme cases, `eu_uti.cpp` vowel/diphthong
  predicates, `eu_cap.cpp` `tch` rewrite, `eu_syl.cpp`/`eu_stre.cpp`
  syllabification and stress), ported here 1:1 on top of the shared engine.
* **Dictionary**: the Northern `eu_dicc.dic` shipped with that engine, bundled as
  `eu_dicc_northern.dic` and read by the same stdlib HDIC reader as the other
  dictionaries.
* **Encoding**: the engine expects WINDOWS-1252 (cp1252) input; the pure-Python
  port works on Unicode text directly, so no transcoding is needed at the API.

## Behaviour that follows the C source

- **Dropped consonant and stress.** When two `k` or two `s` meet across words, the second word loses its first consonant. The accent then moves one syllable earlier (`eu_phtr.cpp`).
- **Word-final `ts`.** Before a consonant, the affricate reduces to `ʂ` (`eu_phtr.cpp`, case `s`).
- **French names.** The Northern dictionary gives some names a SAMPA transcription with nasal vowels and a marked accent. The engine writes these as they are, for example `ole~pIk` for `Olympique`.

[Accuracy](accuracy.md) gives the parity threshold and the known differences.

---
[← Versions](versions.md) · [Home](index.md) · [Architecture →](architecture.md)
