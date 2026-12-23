# Limitations

<!-- agent-hint
covers: what pycotovia does not do
source: pycotovia/phonemize.py, pycotovia/exceptions.py
generated: no
verify: python -c "import re,sys,subprocess as s,textwrap as w; t=open(sys.argv[1]).read(); b=lambda k: ''.join(w.dedent(x) for x in re.findall(r'^ *\x60{3}'+k+r'\n(.*?)^ *\x60{3}',t,re.S|re.M)); f=lambda p: p.stdout+'FAILED'*bool(p.returncode); r=lambda *c: f(s.run(c,capture_output=True,text=True)); sys.exit(r(sys.executable,'-c',b('python'))!=b('text') or any(r('bash','-c',c).split()!=re.sub('(?m)^# ','',o).split() for c,o in re.findall(r'(?m)^(\w.*)\n((?:# .*\n)+)',b('bash'))))" docs/limitations.md
see: architecture.md
-->

This page lists what the library does not do, so that you can decide whether it fits your task.

## Example

```python
from pycotovia import phonemize

print(repr(phonemize("123")))
print(phonemize("Hello, world!"))
```

```text
''
eZo Borld 
```

## Text normalization

- **Numbers** are not expanded. Digits are not letters, so they are dropped. Write numbers as words first.
- **Abbreviations** and acronyms are not expanded. The engine reads `Dr.` as letters.
- **Punctuation** does not appear in the output. `.`, `:` and `;` end a sentence, which changes the phonemes of the first word after them.

## Context and words

- There is no part-of-speech tagger. A function word has one category, so its stress at `tra=4` can differ from the binary.
- There is no dictionary of foreign names. A foreign word gets the Galician or Spanish rules.
- There is no language detection. You pass `lang`.

## Variants and prosody

- Only the standard Galician and the Spanish rules of Cotovia exist. There is no Latin American Spanish.
- There are no pauses, pitch or durations. These are after the G2P boundary.
- The open and closed `e` and `o` of verb forms are not resolved.

[Parity](parity.md) lists the differences from the binary by module.

---
[← API](api.md) · [Home](index.md) · [Architecture →](architecture.md)
