# Algorithm

<!-- agent-hint
covers: how a word becomes syllables, stress and phonemes
source: pycotovia/syllabify.py, pycotovia/stress.py, pycotovia/engine.py
generated: no
verify: python -c "import re,sys,subprocess as s,textwrap as w; t=open(sys.argv[1]).read(); b=lambda k: ''.join(w.dedent(x) for x in re.findall(r'^ *\x60{3}'+k+r'\n(.*?)^ *\x60{3}',t,re.S|re.M)); f=lambda p: p.stdout+'FAILED'*bool(p.returncode); r=lambda *c: f(s.run(c,capture_output=True,text=True)); sys.exit(r(sys.executable,'-c',b('python'))!=b('text') or any(r('bash','-c',c).split()!=re.sub('(?m)^# ','',o).split() for c,o in re.findall(r'(?m)^(\w.*)\n((?:# .*\n)+)',b('bash'))))" docs/algorithm.md
see: phonemes.md
-->

This page shows the five steps with examples. You do not need to speak Galician or Spanish to follow it.

## Example

```python
from pycotovia import phonemize

print(phonemize("guerra cantar seguir guia cuido fui", tra=3))
```

```text
ge^-rra kan-ta^r se-Gi^r Gja^ ku^j-Do fu^j 
```

## Steps

1. **Preparation.** The word is lowercased. `ao` and `aos` become `ó` and `ós`, as in Cotovia.
2. **Syllables.** Vowels next to each other are one syllable (diphthong, triphthong) or two (hiatus). `i`, `u` and `ü` are weak vowels, and `a`, `e`, `o` are strong. Groups such as `bl`, `br` and `rr` stay together. In `guia`, `uia` is a triphthong, so the word alone is `gja`.
3. **Stress.** A written accent decides. Without it, a word that ends in a vowel, `n` or `s` is stressed on the syllable before the last one, and another word on the last syllable. When the stressed vowel is `i` or `u` and another vowel is directly before it, the stress moves to that vowel (`fui`, `cuido`, `viu`). After `qu` or `gu`, the `u` is silent and the stress stays on the `i` (`quilo`, `guiar`).
4. **Exceptions.** `x` and `w` words change as [Exceptions](exceptions.md) describes. This step comes after stress, so a final `-x` counts as a consonant for stress.
5. **Rules.** The words are joined as `## word word ##`. The engine reads from the left, takes the longest rule whose antecedent matches, writes its consequent and moves on. With no match, it copies one character.

## Stress and the operator-precedence defect

Cotovia has a defect in the `q` and `g` test of its stress code, which moves the stress of every `ui` word to the `i`. pycotovia fixes it by default. `keep_bugs=True` keeps it:

```python
print(phonemize("fui cuido", tra=2))
print(phonemize("fui cuido", tra=2, keep_bugs=True))
```

```text
fu^j ku^jDo 
fwi^ kwi^Do 
```

[Oracles](oracles.md) gives the C code and the reason for the fix.

---
[← Architecture](architecture.md) · [Home](index.md) · [Phonemes →](phonemes.md)
