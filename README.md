# pycotovia

<!-- agent-hint
covers: what pycotovia does, how to install it and how to run it
source: pycotovia/phonemize.py, pycotovia/cli.py, pyproject.toml
generated: no
verify: python -c "import re,sys,subprocess as s,textwrap as w; t=open(sys.argv[1]).read(); b=lambda k: ''.join(w.dedent(x) for x in re.findall(r'^ *\x60{3}'+k+r'\n(.*?)^ *\x60{3}',t,re.S|re.M)); f=lambda p: p.stdout+'FAILED'*bool(p.returncode); r=lambda *c: f(s.run(c,capture_output=True,text=True)); sys.exit(r(sys.executable,'-c',b('python'))!=b('text') or any(r('bash','-c',c).split()!=re.sub('(?m)^# ','',o).split() for c,o in re.findall(r'(?m)^(\w.*)\n((?:# .*\n)+)',b('bash'))))" README.md
see: docs/index.md
-->

`pycotovia` is a pure-Python grapheme-to-phoneme (G2P) library for Galician and Spanish. It is a port of the G2P part of [Cotovia](http://webs.uvigo.es/gtm_voz), the text-to-speech system of the Multimedia Technologies Group (University of Vigo) and the Centro Ramón Piñeiro. It needs no C build.

## Install

```bash
uv pip install --prerelease=allow pycotovia
```

It needs Python 3.11 or later and [scriptconv](https://pypi.org/project/scriptconv/).

## Quickstart

```python
import pycotovia

print(pycotovia.phonemize("Ola, como estás?"))
print(pycotovia.phonemize("México", lang="es"))
print(pycotovia.phonemize("México", lang="gl"))
print(pycotovia.phonemize("guerra", alphabet="ipa"))
```

```text
ola komo estas 
meksiko 
meSiko 
ɡera 
```

The output is in the Cotovia notation, unless you pass `alphabet`. From the command line:

```bash
echo "Ola mundo" | pycotovia -l gl
# ola mundo
```

pycotovia is not a replacement for the Cotovia binary. It does not expand numbers or abbreviations. Read [Limitations](docs/limitations.md) first.

## Documentation

| Page | What you get there |
| :--- | :--- |
| [Index](docs/index.md) | The reading order of all pages |
| [API](docs/api.md) | Functions, output levels, alphabets and the command line |
| [Limitations](docs/limitations.md) | What the library does not do |
| [Architecture](docs/architecture.md) | The pipeline and the modules |
| [Algorithm](docs/algorithm.md) | Syllables, stress and rewrite rules |
| [Phonemes](docs/phonemes.md) | The Cotovia symbols and their IPA |
| [Exceptions](docs/exceptions.md) | The word lists for `x` and `w` |
| [Parity](docs/parity.md) | What matches the Cotovia binary and what does not |
| [Oracles](docs/oracles.md) | The two binary builds that define the behaviour |

The `examples/` directory has scripts for single words, Spanish and files.

## Origin and licence

`pycotovia` is GPL-3.0-or-later (`LICENSE`, `pyproject.toml`). Cotovia's C++ code is GPL-3.0+. Each Cotovia voice has its own licence, and this package has no voice.

An AI assistant wrote this port. It read the public Cotovia C++ source, so the port is not a clean-room implementation: it is derived from that source. A person guided the work and checked it against the Cotovia binary, without reading the source. The GPL licence follows from the derivation. Whether AI-written code carries copyright is not settled law.

The rules, syllabification, stress and exception lists are the work of the Multimedia Technologies Group, University of Vigo, and the Centro Ramón Piñeiro para a Investigación en Humanidades. This credit does not mean that they endorse this port.
