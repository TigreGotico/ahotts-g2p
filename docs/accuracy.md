# Accuracy

<!-- agent-hint
covers: how correctness is defined, which test holds it and where the output differs
source: tests/test_oracle.py, tests/data/
generated: no
verify: python -c "import re,sys,subprocess as s,textwrap as w; t=open(sys.argv[1]).read(); b=lambda k: ''.join(w.dedent(x) for x in re.findall(r'^ *\x60{3}'+k+r'\n(.*?)^ *\x60{3}',t,re.S|re.M)); f=lambda p: p.stdout+'FAILED'*bool(p.returncode); r=lambda *c: f(s.run(c,capture_output=True,text=True)); sys.exit(r(sys.executable,'-c',b('python'))!=b('text') or any(r('bash','-c',c).split()!=re.sub('(?m)^# ','',o).split() for c,o in re.findall(r'(?m)^(\w.*)\n((?:# .*\n)+)',b('bash'))))" docs/accuracy.md && python -c "import re; from tests.test_oracle import _THRESHOLDS as T, _NORTHERN_THRESHOLD as N; R=re.findall(r'(?m)^. \x60(e.)\x60 \x60(\w+)\x60 . ([\d.]+) % . (\d+) .',open('docs/accuracy.md').read()); assert {(a,b):(float(c),int(d)) for a,b,c,d in R}=={**T,('eu','northern'):N}"
see: reverse-engineering.md
-->

Correct means the same output as the AhoTTS reference engines, not resemblance to their source. This page shows the test that checks it. Where a binary differs from its published source, the port follows the binary, because the voice models were phonemized with the binary.

## References

| Engine | Reference | Corpus in `tests/data/` |
| :--- | :--- | :--- |
| `classic` | the pyAhoTTS `libhtts` build (`transcribe_text`) | `eu_corpus.json`, `es_corpus.json` |
| `modern` | the `arrandi` `modulo1y2` build | `eu_corpus.json`, `es_corpus.json` |
| `northern` | the AhoTTS_Iparrahotsa binary | `eu_northern_corpus.json` |

Each row of a corpus has a sentence and the output of the reference engine.

## Thresholds

`tests/test_oracle.py` compares the words at each position and the whole lines. It fails below these values:

| Language and engine | Word match | Exact lines |
| :--- | :--- | :--- |
| `eu` `classic` | 99.94 % | 427 |
| `eu` `modern` | 99.90 % | 421 |
| `es` `classic` | 100 % | 179 |
| `es` `modern` | 100 % | 179 |
| `eu` `northern` | 99.5 % | 415 |

`eu_corpus.json` and `eu_northern_corpus.json` have 430 rows each, and `es_corpus.json` has 179. The corpus rows for which the reference engine gave no output are not scored.

The Spanish `modern` rows hold the lost sentence ends that [Usage](usage.md#limits) describes, because the reference engine loses them too. For example, the row that ends in `manuscrito de 1139.` has `manuskɾIto ðe mIl .` as its reference.

## Measured values

Run this script from the root of the repository. It prints the word match and the exact lines of each engine:

```python
import json

from ahotts_g2p import phonemize


def score(corpus, column, **engine):
    words = same = rows = exact = 0
    for row in json.load(open(f"tests/data/{corpus}.json", encoding="utf-8")):
        gold = row[column].split()
        if gold:
            got = phonemize(row["text"], **engine).split()
            rows += 1
            exact += got == gold
            words += max(len(gold), len(got))
            same += sum(a == b for a, b in zip(gold, got))
    print(*engine.values(), f"{100 * same / words:.2f} % {exact}/{rows}")


score("eu_corpus", "v1", lang="eu", version="classic")
score("eu_corpus", "v3", lang="eu", version="modern")
score("es_corpus", "v1", lang="es", version="classic")
score("es_corpus", "v3", lang="es", version="modern")
score("eu_northern_corpus", "northern", lang="eu", dialect="northern")
```

```text
eu classic 99.94 % 427/430
eu modern 99.90 % 421/424
es classic 100.00 % 179/179
es modern 100.00 % 179/179
eu northern 99.61 % 418/430
```

## Run the test

```bash
uv venv
uv pip install --prerelease=allow -e '.[test]'
.venv/bin/pytest -q tests/test_oracle.py
```

The test needs no AhoTTS binary.

## Known differences

The Basque differences are in a few lines: foreign names, spelled letters and acronyms, some punctuation around brackets and dates, and the strength of the `r` in `«nafar»en`. A few foreign-name declensions in the Northern dialect are not in the dictionary that the port reads.

## Why the result is not memorized

The port reads first-syllable stress, the palatalization exceptions and the part of speech from the dictionary bit fields, with the same binary search as AhoTTS. It computes number and Roman-numeral expansion. Only a small set of foreign-word spellings has explicit rules for each word.

---
[← Architecture](architecture.md) · [Home](index.md) · [Reverse engineering →](reverse-engineering.md)
