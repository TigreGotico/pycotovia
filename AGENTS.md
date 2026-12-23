# AGENTS.md

`pycotovia` is a Python port of the Cotovia G2P for Galician (`gl`) and Spanish (`es`). The Cotovia binary is the reference, not an opinion about correct pronunciation.

## Map

- `pycotovia/phonemize.py`: the pipeline and the public `phonemize`.
- `pycotovia/engine.py`, `rules_data.py`: the rewrite engine and its rules.
- `pycotovia/syllabify.py`, `stress.py`, `exceptions.py`, `lookup.py`: the per-word stage.
- `pycotovia/prosody.py`, `tonicity.py`, `timbre.py`: the `tra=4` stage.
- `pycotovia/morphology.py`, `verb_data.py`: the verb analyser.
- `pycotovia/alphabets.py`, `phonemes.py`: output alphabets and symbols.
- `tools/`: table generators and `parity_harness.py`.
- `tests/gold/`: recorded binary output. Do not edit it by hand.
- `docs/`: start at `docs/index.md`.

## Commands

```bash
uv venv
uv pip install --prerelease=allow -e . pytest
.venv/bin/pytest -q tests
```

`tests/test_parity.py` needs a built Cotovia binary (`COTOVIA_BIN`, `COTOVIA_BIN_PRISTINE`) and skips without it. See `docs/oracles.md`.

## Rules

- A deliberate difference from the binary needs an entry in `docs/parity.md` or `docs/oracles.md`.
- `tests/test_morphology.py` fails when the verb lemma agreement with `tests/gold/verb_lemmas.tsv` is below 92 %.
- `pycotovia/version.py` belongs to the release workflow. Do not edit it.
- Open pull requests against `dev`.
