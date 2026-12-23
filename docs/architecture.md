# Architecture

<!-- agent-hint
covers: the G2P pipeline and the module that does each step
source: pycotovia/phonemize.py
generated: no
verify: python -c "import re,sys,subprocess as s,textwrap as w; t=open(sys.argv[1]).read(); b=lambda k: ''.join(w.dedent(x) for x in re.findall(r'^ *\x60{3}'+k+r'\n(.*?)^ *\x60{3}',t,re.S|re.M)); f=lambda p: p.stdout+'FAILED'*bool(p.returncode); r=lambda *c: f(s.run(c,capture_output=True,text=True)); sys.exit(r(sys.executable,'-c',b('python'))!=b('text') or any(r('bash','-c',c).split()!=re.sub('(?m)^# ','',o).split() for c,o in re.findall(r'(?m)^(\w.*)\n((?:# .*\n)+)',b('bash'))))" docs/architecture.md && python -c "import re,pathlib as l; T=''.join(re.findall(r'(?m)^\| (\x60.*?) \|',open('docs/architecture.md').read())); assert set(re.findall(r'\x60(\w+\.py)\x60',T))=={p.name for p in l.Path('pycotovia').glob('*.py')}-{'__init__.py','__main__.py','version.py','timbre_data.py'}"
see: algorithm.md
-->

This page maps the pipeline to the modules and to the C sources of Cotovia.

```mermaid
flowchart TD
  A[text] --> B[split into sentences at . : ;]
  B --> C[words: letters and hyphen]
  C --> D[for each word: lowercase, ao to ó, syllables, stress, x and w exceptions]
  D --> E{tra 4 or more}
  E -- yes --> F[prosody: tonicity and noun timbre]
  E -- no --> G[join as '## words ##']
  F --> G
  G --> H[rewrite rules]
  H --> I[remove markers for the output level]
  I --> J[convert the alphabet]
```

A hyphen before `lo`, `la`, `los` or `las` joins the two parts into one word (`amosa-lo` is `amosalo`). Another hyphen splits them (`ben-estar`):

```python
from pycotovia import phonemize

print(phonemize("amosa-lo ben-estar"))
```

```text
amosalo BeN estar 
```

## Modules

| Module | C source | Purpose |
| :--- | :--- | :--- |
| `phonemize.py` | `transcripcion.cpp` | runs the pipeline |
| `syllabify.py` | `sil_acen.cpp` | syllables |
| `stress.py` | `sil_acen.cpp` | stress |
| `exceptions.py`, `lookup.py` | `trat_fon.cpp` | exception lists and their search |
| `engine.py` | `transcripcion.cpp` | rewrite engine |
| `rules_data.py` | `alof_gal.hpp`, `alof_cas.hpp` | rewrite rules |
| `prosody.py`, `tonicity.py`, `timbre.py` | `trat_fon.cpp` | the `tra=4` stage |
| `function_words.py` | the function-word dictionary | word categories |
| `morphology.py`, `verb_data.py` | `verbos.cpp` | verb analyser, which the pipeline does not call |
| `phonemes.py` | `fonemas.cpp` | symbols and IPA |
| `charset.py` | `letras.hpp` | Latin-1 character classes |
| `alphabets.py` | none | conversion with `scriptconv` |
| `cli.py` | `main.cpp` | command line |

## Rules

`rules_data.py` maps the code of the first character to `(antecedent, consume, consequent)` tuples, with the longest antecedent first, as the C engine does. `GALEGO_RULES_SV` and `CASTELLANO_RULES_SV` are the two rule sets, and `lang` selects one. `exceptions.py` also branches on `lang`.

The other tables come from a [cotovia-mirror](https://github.com/TigreGotico/cotovia-mirror) checkout through `tools/gen_function_words.py`, `tools/gen_timbre_lists.py`, `tools/gen_verb_tables.py` and `tools/gen_verb_gold.py`.

---
[← Limitations](limitations.md) · [Home](index.md) · [Algorithm →](algorithm.md)
