# Phonemize text

<!-- agent-hint
covers: how to call phonemize and the command line, and what they do not do
source: ahotts_g2p/__init__.py, ahotts_g2p/__main__.py, ahotts_g2p/notation.py
generated: no
verify: python -c "import re,sys,subprocess as s,textwrap as w; t=open(sys.argv[1]).read(); b=lambda k: ''.join(w.dedent(x) for x in re.findall(r'^ *\x60{3}'+k+r'\n(.*?)^ *\x60{3}',t,re.S|re.M)); f=lambda p: p.stdout+'FAILED'*bool(p.returncode); r=lambda *c: f(s.run(c,capture_output=True,text=True)); sys.exit(r(sys.executable,'-c',b('python'))!=b('text') or any(r('bash','-c',c).split()!=re.sub('(?m)^# ','',o).split() for c,o in re.findall(r'(?m)^(\w.*)\n((?:# .*\n)+)',b('bash'))))" docs/usage.md
see: versions.md
-->

This page shows how to call the function and the command line, and where the output is wrong.

## Example

```python
from ahotts_g2p import phonemize

print(phonemize("Hola mundo.", lang="es"))
print(phonemize("Kaixo mundua.", version="classic"))
print(phonemize("bürü", dialect="northern"))
```

```text
Ola mUndo .
kajʃO mundUa
byʁy
```

## Install

```bash
uv pip install --prerelease=allow ahotts-g2p
```

The package needs Python 3.10 or later. Its one dependency is `scriptconv`. The AhoTTS dictionaries are inside the package, so there is no download.

To install from source with the tests:

```bash
git clone https://github.com/TigreGotico/ahotts-g2p
cd ahotts-g2p
uv venv
uv pip install --prerelease=allow -e '.[test]'
.venv/bin/pytest -q
```

## The function

```
phonemize(text, lang="eu", version="modern", dialect="standard", alphabet="native")
```

| Argument | Values | Effect |
| :--- | :--- | :--- |
| `lang` | `eu`, `es` | Basque or Spanish. |
| `version` | `modern`, `classic` | The AhoTTS engine. See [Versions](versions.md). |
| `dialect` | `standard`, `northern` | `northern` is for Basque only, and it ignores `version`. See [Dialects](dialects.md). |
| `alphabet` | `native`, `ipa`, `x-sampa` | The notation of the output. |

The result is one string with a space between words. An unsupported `lang`, `version`, `dialect` or `alphabet` raises `ValueError`.

`version="modern"` keeps punctuation as separate tokens. `version="classic"` and the Northern dialect drop it.

In Basque text, the engine expands whole numbers, numbers with a case suffix (`1870eko`, `22an`), decimals with a comma, and Roman numerals:

```python
print(phonemize("22an"))
print(phonemize("XXI", version="classic"))
```

```text
Oɣejta βiAn
oɣEjta βatɡAren
```

## Output alphabets

The `native` alphabet is the training format of AhoTTS voice models. It uses one character for each phoneme. `ipa` gives plain IPA with the stress mark `ˈ`. `x-sampa` is converted from that IPA by `scriptconv`.

```python
print(phonemize("Bai.", alphabet="ipa"))
print(phonemize("Kaixo mundua", version="classic", alphabet="x-sampa"))
```

```text
bˈaj .
kajS"o mund"ua
```

Use only these three. `SUPPORTED_ALPHABETS` also lists `arpa`, `lexique`, `kirshenbaum`, `cotovia`, `rfe` and `halabi`. They raise `ValueError` on common Basque and Spanish words. `x-sampa` also raises `ValueError` on the nasal vowels of some French names in the Northern dialect.

In the `native` alphabet, a capital vowel is stressed, `C` is `tʃ`, `V` is `ts` and `P` is `tʂ`. The table also reserves `H`, `K` and `T` for the aspirated stops `pʰ`, `kʰ` and `tʰ`. No row of the test corpora has these three.

The module also exports `SAMPA_TO_IPA`, the ordered map from SAMPA to IPA that the pipeline uses:

```python
from ahotts_g2p import SAMPA_TO_IPA

print(SAMPA_TO_IPA["tS"], SAMPA_TO_IPA["s`"])
```

```text
tʃ ʂ
```

## Command line

```bash
ahotts-g2p "Kaixo mundua"
# kajʃO mundUa

python -m ahotts_g2p --alphabet x-sampa "Kaixo mundua"
# kajS"o mund"ua

echo "Kaixo mundua" | ahotts-g2p
# kajʃO mundUa
```

With no text argument, the command reads one sentence from each line of standard input. The options are `--lang`, `--version`, `--dialect` and `--alphabet`.

The script `examples/batch_file.py` reads a file of `ID|text` lines and writes `ID|phonemes` lines. It keeps only the second field:

```bash
python examples/batch_file.py metadata.txt metadata_phonemes.txt
```

## Limits

With `lang="es"` and `version="modern"`, a number that expands to several words cuts the end of the sentence. The output has one group for each word of the source text, so the last words are lost, ordinary words included:

```python
print(phonemize("1975 fue", lang="es"))
print(phonemize("1975 fue", lang="es", version="classic"))
```

```text
mIl noβeθjEntos
mIl noβeθjEntos setEnta i θInko fwE
```

The reference engine does the same. Write Spanish numbers as words, or use `version="classic"`.

In Basque, a number with a final full stop (`3. mailan`) is not read as an ordinal. Write ordinals as words.

---
[Home](index.md) · [Versions →](versions.md)
