# Exception lists

<!-- agent-hint
covers: the word lists that change x and w, and how to add an entry
source: pycotovia/exceptions.py, pycotovia/lookup.py
generated: no
verify: python -c "from pycotovia import phonemize as p; assert p('complexo anexo sandwich México') == 'kompleSo anekso sandGitS meSiko ' and p('México', lang='es') == 'meksiko '"
see: parity.md
-->

The regular rules cannot read some words, such as Greek and Latin words where `x` is `/ks/`, and foreign words with `w`. Cotovia has hand-made lists for them, and this package ports them.

## Example

```python
from pycotovia import phonemize

print(phonemize("complexo anexo sandwich México"))
print(phonemize("México", lang="es"))
```

```text
kompleSo anekso sandGitS meSiko 
meksiko 
```

## The lists

All lists match the start of a word. They are in `pycotovia/exceptions.py`.

| List | Effect | Examples of entries |
| :--- | :--- | :--- |
| `X_PASA_A_KS` | Galician: `x` is `ks` | `anex`, `conex`, `sexo`, `taxi` |
| `PRONUNCIANSE_CON_XE` | `x` stays `S`, even if the other list matches | `complexo`, `exem`, `oxalá` |
| `W_PRONUNCIASE_GU` | `w` is read as `gu` | `sandwi`, `hawa`, `whisk`, `wind` |
| `W_PRONUNCIASE_U` | `w` is read as `u` | `twist`, `newto` |

In Spanish, `x` is `ks` in every word, except the words of `PRONUNCIANSE_CON_XE`.

The `_prefix_match` search is the binary search of Cotovia, followed by a backward scan. Some lists are not fully sorted, so an entry can be unreachable, as in the binary. See [Parity](parity.md).

## Add an entry

1. Add the start of the word to its list in `pycotovia/exceptions.py`.
2. Add a test to `tests/test_phonemize.py`.
3. Run `pytest -q tests/test_phonemize.py`.

An entry matches each word that starts with it, so `maxil` also matches `maxilar`.

---
[← Phonemes](phonemes.md) · [Home](index.md) · [Parity →](parity.md)
