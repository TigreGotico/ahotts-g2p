# Choose an engine version

<!-- agent-hint
covers: which engine version a voice needs and how the two differ
source: ahotts_g2p/versions.py, ahotts_g2p/__init__.py
generated: no
verify: python -c "import re,sys,subprocess as s,textwrap as w; t=open(sys.argv[1]).read(); b=lambda k: ''.join(w.dedent(x) for x in re.findall(r'^ *\x60{3}'+k+r'\n(.*?)^ *\x60{3}',t,re.S|re.M)); f=lambda p: p.stdout+'FAILED'*bool(p.returncode); r=lambda *c: f(s.run(c,capture_output=True,text=True)); sys.exit(r(sys.executable,'-c',b('python'))!=b('text') or any(r('bash','-c',c).split()!=re.sub('(?m)^# ','',o).split() for c,o in re.findall(r'(?m)^(\w.*)\n((?:# .*\n)+)',b('bash'))))" docs/versions.md && python -c "import re; from ahotts_g2p import phonemize as p; R=re.findall(r'(?m)^. \x60(\w+)\x60 . \x60(\S+)\x60.*? . \x60(\S+)\x60',open('docs/versions.md').read()); assert len(R)==6 and all(p(w,version='classic')==c and p(w)==m for w,c,m in R)"
see: dialects.md
-->

This page tells you which `version` to pass for a given voice, and how the two engines differ. The default is `modern`.

## Example

```python
from ahotts_g2p import phonemize

print(phonemize("horrek", version="classic"))
print(phonemize("horrek", version="modern"))
```

```text
orEk
Orek
```

## The version table

| Version | Upstream source | Consuming model | Basque dict | Distinctive behaviour |
|---|---|---|---|---|
| **`classic`** | [aholab/AhoTTS](https://github.com/aholab/AhoTTS), original engine, complete public C++ source | **HiTZ VITS** voices | original `eu_dicc` | dictionary `STR_MRK` stress through the accentual-group machinery, vowel offglides (`au` -> `aw`, `ai` -> `aj`) |
| **`modern`** | [arrandi/phonemizer-eus-esp](https://huggingface.co/spaces/arrandi/phonemizer-eus-esp) -- `modulo1y2` + `eu_phonemizer_v2.py` wrapper | [**HiTZ/StyleTTS2-eu**](https://huggingface.co/HiTZ) | `eu_dicc_20250326` | dictionary `STR_MRK` stress like `classic` but from the newer dictionary, plus a silent-`h` stress shift, `ʝ` palatalisation, and punctuation emitted as separate tokens |

`pyAhoTTS` builds the `classic` engine from
[ekaitz-zarraga/AhoTTS](https://github.com/ekaitz-zarraga/AhoTTS), a packaging
fork of `aholab/AhoTTS` carrying only build/portability changes (CMake,
makefiles) -- no algorithmic difference.

A separate Northern-dialect fork,
[AhoTTS_Iparrahotsa](https://github.com/aholab/AhoTTS_Iparrahotsa) (pronounced
`/h/`, French vowels, uvular r), is off the `classic`->`modern` line. It is
implemented as a dialect rather than a version --
`phonemize(..., dialect="northern")`. See [dialects.md](dialects.md).

## How the versions relate

`classic` and the `ahotts_common` rewrite are the **same linguistic
engine** (the same `aholab/AhoTTS` repository at different commits): every
`eu_*` source file is identical apart from the licence header and two additive
config branches (`phtiparralde` and `StressDicSingleWords`).

* **`classic`** is the original engine. It applies dictionary `STR_MRK` stress
  through the accentual-group machinery. A marked word like `hori` is stressed on
  its first syllable, and an unmarked word falls back to the regular stress rule.
  It renders diphthong offglides as `j`/`w`.
* **`modern`** is the StyleTTS-era `arrandi` build: the same dictionary `STR_MRK`
  stress mechanism as `classic` but driven by the newer `eu_dicc_20250326` (which
  marks a different set of words -- e.g. `horrek`/`honek`/`hizkuntza` gain
  first-syllable stress while `hori` loses it), plus a silent-`h` rule that
  anchors an empty leading syllable (shifting audible stress one syllable
  earlier for `h`-initial words) and a wrapper that tokenises punctuation.

## Behavioural signatures (eu)

Stress is shown as the capitalised vowel. "Glide" means diphthong offglide as
`j`/`w`. "Full-vowel" means the offglide is kept as plain `i`/`u`.

| word | classic | modern |
|---|---|---|
| `berri` | `berI` | `berI` |
| `hori` | `Oɾi` (1st, dict) | `oɾi` (unmarked here) |
| `horrek` | `orEk` (2nd) | `Orek` (1st, dict) |
| `hizkuntza` | `iʂkUnPa` (2nd) | `IʂkunPa` (1st, dict) |
| `bai` | `bAj` (glide) | `bAj` (glide) |
| `euskara` | `Ewskaɾa` (glide) | `Ewskaɾa` (glide) |

`classic` and `modern` both apply dictionary stress, but from different
dictionaries: `hori` is marked in the `classic` dictionary but not the `modern`
one, while `horrek`/`honek`/`hizkuntza` are marked in the `modern` dictionary
but not the `classic` one.

## Which model used which version

* **HiTZ/StyleTTS2-eu** was phonemized by **`modern`** (arrandi `modulo1y2`). The
  model's training distribution uses dictionary first-syllable stress
  (`horrek -> Orek`, `hizkuntza -> IʂkunPa`), matching the arrandi binary.
* The AhoTTS `tts -Method=Vits` driver phonemized **HiTZ VITS** voices. Its eu
  output matches **`classic`**: dictionary `STR_MRK` stress, offglides,
  the original dictionary.

The modern engine also exposes a flat `transcribe` mode (full-vowel diphthongs,
2nd-syllable stress that bypasses the dictionary). No released model consumes it,
so it is not shipped as a public version.
[reverse-engineering.md](reverse-engineering.md) keeps the research record of
that path for the future.

See [reverse-engineering.md](reverse-engineering.md) for how each version was
identified from the binaries, and [accuracy.md](accuracy.md) for the verified
parity figures.

---
[← Usage](usage.md) · [Home](index.md) · [Dialects →](dialects.md)
