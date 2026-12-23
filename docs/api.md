# API reference

<!-- agent-hint
covers: the public functions, the output levels, the alphabets and the command line
source: pycotovia/__init__.py, pycotovia/phonemize.py, pycotovia/alphabets.py, pycotovia/cli.py
generated: no
verify: python -c "import re,sys,subprocess as s,textwrap as w; t=open(sys.argv[1]).read(); b=lambda k: ''.join(w.dedent(x) for x in re.findall(r'^ *\x60{3}'+k+r'\n(.*?)^ *\x60{3}',t,re.S|re.M)); f=lambda p: p.stdout+'FAILED'*bool(p.returncode); r=lambda *c: f(s.run(c,capture_output=True,text=True)); sys.exit(r(sys.executable,'-c',b('python'))!=b('text') or any(r('bash','-c',c).split()!=re.sub('(?m)^# ','',o).split() for c,o in re.findall(r'(?m)^(\w.*)\n((?:# .*\n)+)',b('bash'))))" docs/api.md
see: limitations.md
-->

This page lists the public functions.

## Example

```python
import pycotovia

print(pycotovia.phonemize("guerra", tra=2))
print(pycotovia.phonemize("a defensa", tra=4))
print(pycotovia.phonemize("cantar", alphabet="x-sampa"))
```

```text
ge^rra 
a De-fE^N-sa 
kanta4 
```

## `phonemize(text, lang="gl", tra=1, alphabet="cotovia", keep_bugs=False)`

It returns a string. Words are separated by spaces, and the string ends in a space.

| Argument | Effect |
| :--- | :--- |
| `lang` | `gl` or `es`. Another value raises `ValueError`. |
| `tra` | The output level, below. |
| `alphabet` | The notation of the output. Only valid with `tra=1`. |
| `keep_bugs` | `True` reproduces the stock Cotovia binary. See [Oracles](oracles.md). |

| `tra` | Cotovia flag | Output |
| :--- | :--- | :--- |
| 1 | `-t0` | phonemes |
| 2 | `-t1` | and stress marks `^` |
| 3 | `-t2` | and syllable separators `-` |
| 4 | `-t3` | and prosody: function words lose the stress mark, nouns get open `E` and `O` |
| 5 | none | the raw output of the rule engine, with `#` and `%` blocks |

`tra=N` matches the binary flag `-t(N-1)`. At `tra=4`, pycotovia writes no pause markers.

## `Phonemizer(lang="gl", keep_bugs=False)`

The class form, for many calls:

```python
from pycotovia import Phonemizer

p = Phonemizer(lang="gl")
for word in ["casa", "cantar", "guerra"]:
    print(p.phonemize(word))
```

```text
kasa 
kantar 
gerra 
```

## Alphabets

`alphabet` converts the output with `scriptconv`. `cotovia` is the native notation. `ipa`, `x-sampa` and `rfe` are the other ones to use. `rfe` has no symbol for the open vowels `E` and `O`, so it raises `UnmappedSymbolError` for words that have one, such as the very common `é`, and `só` and `ao`.

`ALPHABETS` also lists `arpa`, `lexique` and `kirshenbaum`. They raise `UnmappedSymbolError` on common words.

An unknown name, or a name with `tra` above 1, raises `AlphabetError`.

## `cotovia_to_ipa(text)` and `COTOVIA2IPA`

`cotovia_to_ipa` maps a Cotovia phoneme string to IPA with the `COTOVIA2IPA` dictionary.

```python
from pycotovia import cotovia_to_ipa

print(cotovia_to_ipa("gerra"), cotovia_to_ipa("meSiko"))
```

```text
ɡera meʃiko
```

## Command line

```bash
pycotovia [-l gl|es] [-a alphabet] < input.txt > output.txt
echo "Ola mundo" | python -m pycotovia -a ipa
# ola mundo
```

The command reads one line at a time from standard input. It has no option for `tra` or `keep_bugs`.

## Internal modules

These are not public. They help a person who changes the code.

| Function | Effect |
| :--- | :--- |
| `pycotovia.syllabify.syllabify(word)` | splits a word into syllables |
| `pycotovia.stress.assign_stress(syllabified, lang)` | places the stress mark |
| `pycotovia.engine.apply_rules(text, rules)` | runs the rewrite engine |
| `pycotovia.exceptions.trata_excepcions_xe`, `trata_excepcions_w` | the exception rewrites |

---
[Home](index.md) · [Limitations →](limitations.md)
