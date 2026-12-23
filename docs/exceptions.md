# Exception lists

<!-- agent-hint
covers: the word lists that change x and w, and how to add an entry
source: pycotovia/exceptions.py, pycotovia/lookup.py
generated: no
verify: python -c "import re,sys,subprocess as s,textwrap as w; t=open(sys.argv[1]).read(); b=lambda k: ''.join(w.dedent(x) for x in re.findall(r'^ *\x60{3}'+k+r'\n(.*?)^ *\x60{3}',t,re.S|re.M)); f=lambda p: p.stdout+'FAILED'*bool(p.returncode); r=lambda *c: f(s.run(c,capture_output=True,text=True)); sys.exit(r(sys.executable,'-c',b('python'))!=b('text') or any(r('bash','-c',c).split()!=re.sub('(?m)^# ','',o).split() for c,o in re.findall(r'(?m)^(\w.*)\n((?:# .*\n)+)',b('bash'))))" docs/exceptions.md
see: parity.md
-->

The regular rules cannot read some words, such as Greek and Latin words where `x` is `/ks/`, and foreign words with `w`. Cotovia has hand-made lists for them, and this package ports them.

## Example

```python
from pycotovia import phonemize

print(phonemize("complexo anexo sandwich México"))
print(phonemize("complexo exemplo xerogl México", lang="es"))
print(phonemize("relax tórax"))
print(phonemize("twist newton"))
```

```text
kompleSo anekso sandGitS meSiko 
komplekso eksemplo SeroGl meksiko 
rrelaks toraks 
twist neBtoN 
```

## The lists

All lists match the start of a word. They are in `pycotovia/exceptions.py`.

| List | Effect | Examples of entries |
| :--- | :--- | :--- |
| `X_PASA_A_KS` | Galician: `x` is `ks` | `anex`, `conex`, `sexo`, `taxi` |
| `PRONUNCIANSE_CON_XE` | `x` stays `S`, even if the other list matches | `complexo`, `exem`, `oxalá` |
| `W_PRONUNCIASE_GU` | `w` is read as `gu` | `sandwi`, `hawa`, `whisk`, `wind` |
| `W_PRONUNCIASE_U` | `w` is read as `u` | `twist` |

The rules for `x` run in this order:

1. A final `-x` is `ks` in both languages, whatever the lists say (`relax`, `tórax`).
2. A word in `PRONUNCIANSE_CON_XE` keeps its `x` for the rewrite rules. The Galician rules make it `S`. The Spanish rules make it `ks` (`complexo` gives `komplekso`), or `S` at the start of the word (`xerogl`, `xeros`).
3. In Galician, a word in `X_PASA_A_KS` has `ks`. Another word has `S`.
4. In Spanish, every other word has `ks`.

A `w` of a word in neither list is read as `b`.

The `_prefix_match` search is the binary search of Cotovia, followed by a backward scan. Some lists are not fully sorted, so an entry can be unreachable, as in the binary. The entry `newto` of `W_PRONUNCIASE_U` is one: `newton` gives `neBtoN`. See [Parity](parity.md).

## Add an entry

1. Add the start of the word to its list in `pycotovia/exceptions.py`.
2. Add a test to `tests/test_phonemize.py`.
3. Run `pytest -q tests/test_phonemize.py`.

An entry matches each word that starts with it, so `maxil` also matches `maxilar`.

---
[← Phonemes](phonemes.md) · [Home](index.md) · [Parity →](parity.md)
