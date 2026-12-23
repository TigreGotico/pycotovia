# pycotovia documentation

<!-- agent-hint
covers: the reading order of the docs and one line for each page
source: docs/
generated: no
verify: python -c "import re,sys,subprocess as s,textwrap as w; t=open(sys.argv[1]).read(); b=lambda k: ''.join(w.dedent(x) for x in re.findall(r'^ *\x60{3}'+k+r'\n(.*?)^ *\x60{3}',t,re.S|re.M)); f=lambda p: p.stdout+'FAILED'*bool(p.returncode); r=lambda *c: f(s.run(c,capture_output=True,text=True)); sys.exit(r(sys.executable,'-c',b('python'))!=b('text') or any(r('bash','-c',c).split()!=re.sub('(?m)^# ','',o).split() for c,o in re.findall(r'(?m)^(\w.*)\n((?:# .*\n)+)',b('bash'))))" docs/index.md && diff <(ls docs/*.md | grep -v index.md | xargs -n1 basename | sort) <(grep -o '([a-z0-9-]*\.md)' docs/index.md | tr -d '()' | sort -u)
see: ../README.md
-->

`pycotovia` turns Galician and Spanish text into the phonemes of the Cotovia text-to-speech system, in pure Python.

The reference is the Cotovia binary. [Parity](parity.md) says which parts match it.

## Quickstart

```bash
uv pip install --prerelease=allow pycotovia
```

```python
from pycotovia import phonemize

print(phonemize("guerra", tra=3))
```

```text
ge^-rra 
```

## Pages

| Page | What you get there |
| :--- | :--- |
| [API](api.md) | Functions, output levels, alphabets and the command line |
| [Limitations](limitations.md) | What the library does not do |
| [Architecture](architecture.md) | The pipeline and the modules |
| [Algorithm](algorithm.md) | Syllables, stress and rewrite rules |
| [Phonemes](phonemes.md) | The Cotovia symbols and their IPA |
| [Exceptions](exceptions.md) | The word lists for `x` and `w` |
| [Parity](parity.md) | What matches the Cotovia binary and what does not |
| [Oracles](oracles.md) | The two binary builds that define the behaviour |
