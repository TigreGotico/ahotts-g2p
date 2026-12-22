# Accuracy

<!-- agent-hint
covers: how correctness is defined, which test holds it and where the output differs
source: tests/test_oracle.py, tests/data/
generated: no
verify: grep -qF '("eu", "classic"): (99.94, 427)' tests/test_oracle.py && grep -qF '_NORTHERN_THRESHOLD = (99.5, 415)' tests/test_oracle.py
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

The corpus rows for which the reference engine gave no output are not scored. The corpora have no sample of the Spanish number error that [Usage](usage.md#limits) describes.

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
