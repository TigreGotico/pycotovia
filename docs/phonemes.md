# Phonemes

<!-- agent-hint
covers: the Cotovia phoneme symbols, their IPA and the differences between Galician and Spanish
source: pycotovia/phonemes.py
generated: no
verify: python -c "from pycotovia import COTOVIA2IPA as m, phonemize as p; assert m['J'] == 'ɲ' and m['rr'] == 'r' and m['r'] == 'ɾ' and p('cinco xaneiro niño llingua') == 'TiNko Sanejro niJo ZiNgwa '"
see: exceptions.md
-->

This page maps the Cotovia symbols to IPA and to spellings.

## Example

```python
from pycotovia import phonemize

print(phonemize("cinco xaneiro niño llingua"))
```

```text
TiNko Sanejro niJo ZiNgwa 
```

## Consonants

| Cotovia | IPA | Example word |
| :--- | :--- | :--- |
| `b` `B` | `b`, `β` | `banco`, `cabo` |
| `d` `D` | `d`, `ð` | `dado`, `nada` |
| `g` `G` | `ɡ`, `ɣ` | `gato`, `amigo` |
| `p` `t` `k` | `p`, `t`, `k` | `porta`, `tango`, `casa` |
| `f` `s` `x` | `f`, `s`, `x` | `foto`, `mesa`, `xente` (Spanish: `gente`) |
| `T` | `θ` | `zapato`, `cena` |
| `S` | `ʃ` | `xaneiro` (Galician) |
| `tS` | `tʃ` | `chico` |
| `m` `n` `N` `J` | `m`, `n`, `ŋ`, `ɲ` | `mesa`, `nada`, `cinco`, `niño` |
| `l` `Z` | `l`, `ʎ` | `luz`, `llingua` |
| `r` `rr` | `ɾ`, `r` | `cara`, `perro` |
| `j` `w` | `j`, `w` | `hielo`, `hueso` |

A voiced stop `b`, `d`, `g` is a fricative `B`, `D`, `G` between vowels.

## Vowels

| Cotovia | IPA | Note |
| :--- | :--- | :--- |
| `a` `e` `i` `o` `u` | `a`, `e`, `i`, `o`, `u` | |
| `E` `O` | `ɛ`, `ɔ` | open vowels of Galician. At `tra=1`, a written `é` gives `E`. At `tra=4`, nouns also get them. |

## Markers

| Symbol | Meaning |
| :--- | :--- |
| `^` | stress, after the vowel (`tra` 2 and above) |
| `-` | syllable separator (`tra` 3 and above) |
| `#` `%` | phrase blocks (`tra=5`) |

## Galician and Spanish

| Spelling | `gl` | `es` |
| :--- | :--- | :--- |
| `x` | `S` (`ks` in listed words) | `ks` |
| `z`, `c` before `e` or `i` | `T` | `T` |
| `g` before `e` or `i`, `j` | `x` | `x` |
| `ll` | `Z` | `Z` |

`COTOVIA2IPA` holds the map that `cotovia_to_ipa` uses. Print it with this command:

```bash
python -c "from pycotovia import COTOVIA2IPA; print(COTOVIA2IPA)"
```

---
[← Algorithm](algorithm.md) · [Home](index.md) · [Exceptions →](exceptions.md)
