# Architecture

<!-- agent-hint
covers: how text becomes phonemes and how the dictionary is read
source: ahotts_g2p/g2p.py, ahotts_g2p/dict_hdic.py, ahotts_g2p/phones.py
generated: no
verify: python -c "import re,pathlib as l,ahotts_g2p.g2p as g; t=open('docs/architecture.md').read(); M=set(re.findall(r'(?m)^\| \x60(\w+)\x60 .',t)); F=re.findall(r'(?m)^### .*\(\x60(\w+)\x60\)',t); assert M=={p.stem for p in l.Path('ahotts_g2p').glob('*.py')}-{'__main__','version'} and len(F)==3 and all(callable(getattr(g,f)) for f in F)"
see: accuracy.md
-->

This page shows the pipeline, the modules and the dictionary format, for a person who changes the code. The only data input is the binary dictionary, which Python reads with `struct`.

## Modules

| Module | Responsibility |
|---|---|
| `__init__` | public API: `phonemize(text, lang, version, dialect, alphabet)`, `SAMPA_TO_IPA` |
| `versions` | the `Version`/`Lang` enums and the per-version/dialect config table |
| `phones` | phone code tables (`PHEU`, `PH_SAMPA`), `SAMPA_TO_IPA`, single-char folding (`MULTI`) |
| `g2p` | the Basque (eu) engine: normalisation, g2p, syllabification, stress, rendering |
| `es` | the Spanish (es) engine |
| `dict_hdic` | the HDIC binary-dictionary reader |
| `_faithful_search` | the HDIC binary search (`searchBin` / `tokbsearch`) |
| `_eu_pos` | the Basque part-of-speech cascade (`eu_categ` / `pos1`) |
| `notation` | conversion of the native string to IPA and X-SAMPA |

## Pipeline

```mermaid
flowchart LR
  A[text] --> B[normalize] --> C[g2p] --> D[syllabify] --> E[stress] --> F[SAMPA] --> G[IPA] --> H[single character]
  I[HDIC dictionary] --> B
  I --> E
```

The diagram shows the Basque engine. The Spanish engine is in `es.py`, and `es_dicc.dic` respells a short list of foreign words.

### normalize

`phonemize` tokenizes text, collapses runs of `.` , and expands:

- integers (`1870`) -> Basque number words (vigesimal: `hogei`, `berrogei`, ...).
- number + declension suffix (`1870eko`, `22an`) -> number words + suffix.
- Roman numerals (`XXI`) -> ordinal Basque number words.
- dictionary acronyms/abbreviations -> their expansion (pronunciation) field.

Punctuation in `.,!?;:` is kept as standalone tokens and acts as a pause
boundary that splits the sentence into pause groups.

### g2p (`g2p_group`)

Mirrors the AhoTTS C++ grapheme walk. Each character of a **pause group** is
processed in context (the previous/next character can cross word boundaries
within the group), so approximant rules (b/d/g -> β/ð/ɣ), `n` assimilation
(`n` -> `m` before `b/p/m`), digraphs (`tx`, `tz`, `ts`, `dd`, `ll`, `rr`...),
palatalisation (`i` + `n`/`l`), and the `ez`/`ba`/`bait` proclitic sandhi are
all reproduced. Output is a flat list of internal single-char phone codes plus
a map from each phone back to its source word.

### syllabify (`syllabify`)

Per word (syllabification does not cross word boundaries). Walks the vowels and
places boundaries using the AhoTTS cases: `#V`, `CV`, `VCV` -> `V-CV`, `CCV`
(valid onset cluster -> `-CCV`, else `C-CV`), and `VV` (diphthong stays in one
syllable, otherwise `V-V`). Valid onset clusters are consonant + `l` / `r`.

### stress (`_agrp_stress`)

Stress applies to an accentual group, which is a head word and the words that join it (`eu_stre.cpp`). The head word sets the type of the group:

- `MRK`: the first syllable of the group. The dictionary flag `STR_MRK` is one source of this type.
- `OROK`: the second syllable, or the first syllable of a one-syllable group.
- `GABE` or `NONE`: no stress. A coordinator such as `eta` or `baina` at the end of a terminated phrase gets stress on its last syllable.

In `modern`, a silent `h` at the start of the head word moves the stress one syllable earlier.

### SAMPA -> IPA -> single-char

Internal phone codes map to SAMPA (`PH_SAMPA`), SAMPA to IPA (`SAMPA_TO_IPA`),
then multi-char IPA sequences and stressed vowels fold to single characters
(`MULTI`) so the result is one character per phoneme -- the form a
StyleTTS2-style model trains on. All three tables live in `phones`.

## The HDIC dictionary decode

The Basque `.dic` files are AhoTTS's binary lexicons in the **HDIC** format. The
`dict_hdic` module parses them with `struct` -- no C build.

Format:

```
signature  "Aholab aHoTTS HDIC Database\x1A" + NUL   (28 B)
type       CHAR[2] ("eu")
version    UINT32 (== 0)
4 block descriptors (base, n, slen, [exlen])
per entry: UINT16 len | str[slen] | UINT32 ref | [UINT16 explen | exp[exlen]]
```

There are 4 sorted-array blocks (blocks 0/1 case-sensitive, 2/3
case-insensitive). Block 3 is the ~17k-word main lexicon. Each entry's 32-bit
`HDicRef` encodes part-of-speech groups and the flags the pipeline consults:

- `STR_MRK` (bit 15) -- first-syllable lexical stress.
- `SALBTF_N_J_N` (bit 21) -- suppress `n` -> ɲ palatalisation.
- plus `SALBTF_I_J`, `J_X`, `L_l`, `Z_T`, `TF_MRK`.

Driving stress and palatalisation from the **decoded dictionary flags** (rather
than a small curated list) is what lets the port generalise across the full
lexicon: hundreds of words carry these flags. A handful of phonetic-rule /
romanisation quirks the dictionary does not encode through its bits remain as
explicit per-word handling.

---
[← Dialects](dialects.md) · [Home](index.md) · [Accuracy →](accuracy.md)
