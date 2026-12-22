# AGENTS.md

`ahotts-g2p` is a Python port of the AhoTTS text front-end for Basque (`eu`) and Spanish (`es`). The reference is the output of the AhoTTS binaries, not an opinion about correct pronunciation.

## Map

- `ahotts_g2p/__init__.py`: `phonemize()`, the public API.
- `ahotts_g2p/g2p.py`: the Basque engine. `es.py`: the Spanish engine.
- `ahotts_g2p/versions.py`: the configuration of each engine.
- `ahotts_g2p/phones.py`: the phone tables. `notation.py`: the output alphabets.
- `ahotts_g2p/dict_hdic.py`, `_faithful_search.py`, `_eu_pos.py`: the dictionary reader and the part-of-speech rules.
- `ahotts_g2p/*.dic`: the AhoTTS dictionaries.
- `tests/data/`: reference output of the AhoTTS engines. Do not edit it by hand.
- `examples/`: runnable scripts.
- `docs/`: start at `docs/index.md`.

## Commands

```bash
uv venv
uv pip install --prerelease=allow -e '.[test]'
.venv/bin/pytest -q
```

## Rules

- `tests/test_oracle.py` sets the lowest word match and exact-line count for each engine. A change must not lower them.
- The default output (`alphabet="native"`) is a training format for voice models. A change to it breaks the models that use it.
- Never edit `ahotts_g2p/version.py`. The release workflow writes it.
- Open pull requests against `dev`.
