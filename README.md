# ahotts-g2p

<!-- agent-hint
covers: what ahotts-g2p does, how to install it and how to run it
source: ahotts_g2p/__init__.py, pyproject.toml
generated: no
verify: python -c "import re,sys,subprocess as s,textwrap as w; t=open(sys.argv[1]).read(); b=lambda k: ''.join(w.dedent(x) for x in re.findall(r'^ *\x60{3}'+k+r'\n(.*?)^ *\x60{3}',t,re.S|re.M)); f=lambda p: p.stdout+'FAILED'*bool(p.returncode); r=lambda *c: f(s.run(c,capture_output=True,text=True)); sys.exit(r(sys.executable,'-c',b('python'))!=b('text') or any(r('bash','-c',c).split()!=re.sub('(?m)^# ','',o).split() for c,o in re.findall(r'(?m)^(\w.*)\n((?:# .*\n)+)',b('bash'))))" README.md
see: docs/index.md
-->

`ahotts-g2p` is a grapheme-to-phoneme (G2P) library for Basque and Spanish. It is a Python port of the front-end of [AhoTTS](https://github.com/aholab/AhoTTS), the text-to-speech system of Aholab (UPV/EHU). It needs no C build.

## Install

```bash
uv pip install --prerelease=allow ahotts-g2p
```

The package needs Python 3.10 or later and [scriptconv](https://pypi.org/project/scriptconv/).

## Quickstart

```python
from ahotts_g2p import phonemize

print(phonemize("Bai."))
print(phonemize("Ez, horrek ez du balio!"))
print(phonemize("Hola mundo.", lang="es", version="classic"))
print(phonemize("hori horrek", dialect="northern"))
```

```text
bAj .
Eʂ , Orek eʂ tU βalIo !
Ola mUndo
hOɾi hoʁEk
```

A capital vowel is a stressed vowel. The same output from the command line:

```bash
ahotts-g2p "Bai eta ez."
# bAj eta Eʂ .
```

## Documentation

| Page | What you get there |
| :--- | :--- |
| [Index](docs/index.md) | The reading order of all pages |
| [Usage](docs/usage.md) | The function, the command line, output alphabets and limits |
| [Versions](docs/versions.md) | `classic` and `modern`, and the voices that use each one |
| [Dialects](docs/dialects.md) | The Northern Basque dialect |
| [Architecture](docs/architecture.md) | The pipeline and the dictionary format |
| [Accuracy](docs/accuracy.md) | The parity tests and their thresholds |
| [Reverse engineering](docs/reverse-engineering.md) | The AhoTTS sources and binaries that the port follows |
| [Licensing](docs/licensing.md) | The licences of this package and of AhoTTS |

## Related projects

- [AhoTTS](https://github.com/aholab/AhoTTS) is the C++ engine of Aholab (UPV/EHU). It is the source of the rules.
- [pyAhoTTS](https://github.com/TigreGotico/pyAhoTTS) binds the C++ library to Python. It needs a build.

## Licence

`LICENSE` and `pyproject.toml` declare GPL-3.0-or-later. AhoTTS states GPL-3.0+ for its code and CC BY-SA 3.0 for its voice models and linguistic data. Read [Licensing](docs/licensing.md) before you redistribute the dictionaries.
