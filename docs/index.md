# ahotts-g2p documentation

<!-- agent-hint
covers: the reading order of the docs and one line for each page
source: docs/
generated: no
verify: python -c "import re,sys,subprocess as s,textwrap as w; t=open(sys.argv[1]).read(); b=lambda k: ''.join(w.dedent(x) for x in re.findall(r'^ *\x60{3}'+k+r'\n(.*?)^ *\x60{3}',t,re.S|re.M)); f=lambda p: p.stdout+'FAILED'*bool(p.returncode); r=lambda *c: f(s.run(c,capture_output=True,text=True)); sys.exit(r(sys.executable,'-c',b('python'))!=b('text') or any(r('bash','-c',c).split()!=re.sub('(?m)^# ','',o).split() for c,o in re.findall(r'(?m)^(\w.*)\n((?:# .*\n)+)',b('bash'))))" docs/index.md && diff <(ls docs/*.md | grep -v index.md | xargs -n1 basename | sort) <(grep -o '([a-z0-9-]*\.md)' docs/index.md | tr -d '()' | sort -u)
see: ../README.md
-->

`ahotts-g2p` turns Basque and Spanish text into the phoneme string that AhoTTS produces, with no C build.

The main result is parity with the AhoTTS binaries. [Accuracy](accuracy.md) gives the test that holds it.

## Quickstart

```bash
uv pip install --prerelease=allow ahotts-g2p
```

```python
from ahotts_g2p import phonemize

print(phonemize("Kaixo mundua, zer moduz zaude?"))
```

```text
kajʃO mundUa , ʂEr moðUʂ ʂawðE ?
```

## Pages

| Page | What you get there |
| :--- | :--- |
| [Usage](usage.md) | The function, the command line, output alphabets and limits |
| [Versions](versions.md) | `classic` and `modern`, and the voices that use each one |
| [Dialects](dialects.md) | The Northern Basque dialect |
| [Architecture](architecture.md) | The pipeline and the dictionary format |
| [Accuracy](accuracy.md) | The parity tests, their thresholds and the known differences |
| [Reverse engineering](reverse-engineering.md) | The AhoTTS sources and binaries that the port follows |
| [Licensing](licensing.md) | The licences of this package and of AhoTTS |
