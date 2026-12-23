# Parity with the Cotovia binary

<!-- agent-hint
covers: which parts of the Cotovia G2P pycotovia ports, and where its output differs
source: tools/parity_harness.py, tests/test_parity.py, tests/test_morphology.py
generated: no
verify: python -c "import re,sys,subprocess as s,textwrap as w; t=open(sys.argv[1]).read(); b=lambda k: ''.join(w.dedent(x) for x in re.findall(r'^ *\x60{3}'+k+r'\n(.*?)^ *\x60{3}',t,re.S|re.M)); f=lambda p: p.stdout+'FAILED'*bool(p.returncode); r=lambda *c: f(s.run(c,capture_output=True,text=True)); sys.exit(r(sys.executable,'-c',b('python'))!=b('text') or any(r('bash','-c',c).split()!=re.sub('(?m)^# ','',o).split() for c,o in re.findall(r'(?m)^(\w.*)\n((?:# .*\n)+)',b('bash'))))" docs/parity.md && python -c "import re; m=re.search(r'[b]elow (\d+) %',open('docs/parity.md').read())[1]; assert 'MINIMUM_AGREEMENT = 0.'+m in open('tests/test_morphology.py').read()"
see: oracles.md
-->

This page lists what matches the Cotovia binary and what does not. pycotovia does not claim full parity.

## Scope

Cotovia is a text-to-speech system. pycotovia ports the part that turns text into phonemes. The acoustic side, which starts at `xerar_prosodia()` in `cotovia.cpp`, is out of scope, and nothing after that call changes the phoneme string.

## Levels

`tra=1`, `2` and `3` follow a short path in the binary: tokenize, classify, preprocess, syllabify and stress, then transcribe. At `tra=4` (`-t3`) the binary also runs the morphological analyser, the category tagger, the phrase module and the pause model. pycotovia ports only part of that, so `tra=4` differs from the binary much more than the lower levels.

At `tra=4`, the binary writes pause markers and pycotovia does not. A pause also changes the next sound, so a stop that the binary keeps occlusive can be a fricative in pycotovia.

## Measure it

`tools/parity_harness.py` runs a plain-text corpus through pycotovia and the binary at each level, and reports the word and sentence agreement. Build the binaries as [Oracles](oracles.md) describes.

```bash
python3 tools/parity_harness.py corpus.txt --oracle fixed
python3 tools/parity_harness.py corpus.txt --oracle pristine
```

The corpus has one sentence on each line, without final punctuation. The harness adds it. The binary must get one sentence in each process, because it merges lines.

`tests/test_parity.py` holds recorded regression cases. It needs both binaries (`COTOVIA_BIN`, `COTOVIA_BIN_PRISTINE`), and it skips without them.

## Feature matrix

Status values:

* **PORTED-VERIFIED**: ported, and checked against the binary.
* **PORTED-PARTIAL**: ported, with named gaps.
* **NOT-PORTED**: absent.
* **DIVERGENCE**: deliberately different from the binary, see below.
* **OUT-OF-SCOPE**: after the G2P boundary.

| C module / stage | Runs at | pycotovia | Status |
|---|---|---|---|
| `sep_pal.cpp`: `tokenizar` | all | `Phonemizer._tokenize` | PORTED-PARTIAL: hyphen and clitic handling ported, the flex/bison input markup grammar (`lex.yy.cpp`, `variantes.tab.cpp`) is not |
| `clas_pal.cpp`: `clasificar_palabras` | all | implicit | PORTED-PARTIAL: punctuation and letter classes only, no numeral, date, Roman-numeral or acronym classes |
| `preproc.cpp`: `transformacion_de_contraccion` | all | `phonemize.CONTRACCIONS` | PORTED-VERIFIED |
| `preproc.cpp`: everything else in `preprocesa` | all | none | NOT-PORTED |
| `xen_nun.cpp`: numbers to words | all, through `preprocesa` | none | NOT-PORTED |
| `gbm_abreviaturas.cpp`: abbreviation expansion | all, through `preprocesa` | none | NOT-PORTED |
| `leer_frase.cpp`: sentence reading and splitting | all | `_split_sentences` | PORTED-PARTIAL: splits on `.:;` only |
| `sil_acen.cpp`: `silabificar` | all | `syllabify.py` | PORTED-PARTIAL: vowel-sequence handling differs |
| `sil_acen.cpp`: `acentuar_prosodicamente`, `aguda`, `grave` | all | `stress.py` | PORTED-VERIFIED, with one DIVERGENCE (PR #2) |
| `sil_acen.cpp`: `diacritico_dif_aberta_pechada` | all | `stress.diacritico_dif_aberta_pechada` | DIVERGENCE (PR #4) |
| `trat_fon.cpp`: `tratamento_das_excepcions_da_xe` | all | `exceptions.trata_excepcions_xe` | PORTED-VERIFIED |
| `trat_fon.cpp`: `tratamento_das_excepcions_da_w` | all | `exceptions.trata_excepcions_w` | PORTED-VERIFIED, except `twist` |
| `trat_fon.cpp`: `comprobar_en_lista_de_inicio_de_palabras` | all | `lookup.buscar_inicio` | PORTED-VERIFIED |
| `transcripcion.cpp`: rule tables and `transcribe` | all | `engine.py`, `rules_data.py` | PORTED-VERIFIED |
| `transcripcion.cpp`: `sacar_transcripcion` output filter | all | `_strip_t0` | PORTED-VERIFIED |
| `transcripcion.cpp`: `transformar_a_alofonos` | `tra=4` | `engine.py`, same tables | PORTED-PARTIAL: the comment-preserving and intonation-break wrapper is not ported |
| `alofonos.cpp`: `crea_cadena_rupturas`, comment handling | `tra=4` | none | NOT-PORTED |
| `verbos.cpp`: `detectar_desinencias_verbais`, `comprobar_raiz_verbal`, `eliminar_encliticos`, `excep_verbo` | `tra=4` | `morphology.py`, `verb_data.py` | PORTED-PARTIAL: analyser only, see below |
| `morfolo.cpp`: `analise_morfoloxica` (the non-verb dictionaries) | `tra=4` | none | NOT-PORTED |
| `analisis_morfosintactico.cpp`, `Viterbi_categorias.cpp`, `modelo_lenguaje.cpp` | `tra=4` | first-entry lookup in `function_words.py` | NOT-PORTED for the tagger, the lexicon is ported |
| `verbos.cpp`, `timbre.cpp`: `manexo_do_timbre_verbal` and `verbos.txt` | `tra=4` | none | NOT-PORTED |
| `trat_fon.cpp`: `atono_ou_tonico_aberto_ou_pechado_e_w_x` | `tra=4` | `prosody.py`, `tonicity.py`, `timbre.py` | PORTED-PARTIAL: noun timbre and function-word tonicity ported, verb timbre is not |
| `trat_fon.cpp`: `tonica` | `tra=4` | `tonicity.py` | PORTED-PARTIAL: needs the missing tagger for its category input |
| `sintagma.cpp`: `analise_sintagmatico` | `tra=4` | none | NOT-PORTED |
| `pausas.cpp`: `crea_frase_pausas`, `poner_pausas` | `tra=4` | none | NOT-PORTED |
| `trat_fon.cpp`: `insertar_pausa_entre_palabras`, `insertar_tipo_de_proposicion`, `asignar_pausa_entre_frases` | `tra=4` | none | NOT-PORTED |
| `rupturas_entonativas.cpp`, `minor_phrasing.cpp`, `modulo_minor_phrasing.cpp`, `viterbi_mP.cpp` | `tra=4` | none | NOT-PORTED |
| `alternativas.cpp`: alternative transcriptions (`-A`) | `-A` | none | NOT-PORTED |
| `cotovia2eagles.cpp`, `info_estructuras.cpp`: linguistic analysis output (`-L`) | `-L` | none | OUT-OF-SCOPE |
| `prosodia.cpp`, `modelo_duracion.cpp`, `frecuencia.cpp`, `energia.cpp`, `red_neuronal.cpp`, `util_neuronal.cpp`, `grupos_acentuales.cpp`, `Viterbi_acentual.cpp` | after `xerar_prosodia` | none | OUT-OF-SCOPE |
| `seleccion_unidades.cpp`, `descriptor.cpp`, `crea_descriptores.cpp`, `distancia_espectral.cpp`, `procesado_senhal.cpp`, `audio.cpp`, `locutor.cpp`, `cache.cpp`, `indices.cpp`, `matriz.cpp`, `estadistica.cpp` | synthesis | none | OUT-OF-SCOPE |
| `letras.cpp`, `utilidades.cpp`, `perfhash.cpp`, `path_list.cpp`, `gestor_busquedas_memoria.cpp`, `configuracion.cpp`, `options.cpp`, `interfaz_ficheros.cpp` | support | `charset.py`, `lookup.py` | PORTED-PARTIAL, as needed |

## Differences that pycotovia keeps on purpose

The reference build has two fixes of upstream defects. [Oracles](oracles.md) gives the case for each.

## Behaviour that follows the binary

`comprobar_en_lista_de_inicio_de_palabras()` in `trat_fon.cpp` runs a binary search on a list that is not fully sorted, then a backward scan. `lookup.buscar_inicio()` ports it. Some entries after a break in the order cannot be reached.

One known difference stays. The binary reads `twist` with an extra `e` (`tewi^st`), and pycotovia gives `twi^st`:

```python
from pycotovia import phonemize

print(phonemize("twist", tra=2))
```

```text
twi^st 
```

A line with one bare `é` or `ó` comes out closed in the binary and open in pycotovia. It matters only if you call the API with that single letter.

## Verb analyser

`morphology.py` ports the verb path of `verbos.cpp`: the reversed ending dictionary, the root dictionary, the enclitic stripper and the list of exceptions. It tells which verb, model, tense and person a form is. The pipeline does not use it yet, so verb timbre is not resolved.

`tests/test_morphology.py` compares it with `tests/gold/verb_lemmas.tsv`, a frozen extract of the analysis of the binary, and fails when the share of identical lemma sets is below 92 %. It differs mainly where the decision that an enclitic added a written accent differs.

The tables in `verb_data.py` come from `verbos.txt`, `desinencias.txt` and the enclitic table through `tools/gen_verb_tables.py`. The order of the file is kept, because both dictionaries use binary search.

## Known differences at `tra=4`

- Function words such as `sobre`, `onde`, `segundo`, `contra` and `baixo` change stress with their category, and pycotovia has no tagger.
- Verb forms such as `foron`, `temas` and `lemos` keep a closed vowel.
- Vowel sequences such as `maior`, `muíños` and `incluíndo` can split into syllables differently.
- Numbers, abbreviations (`vol.`, `páx.`) and acronyms are not normalized.

---
[← Exceptions](exceptions.md) · [Home](index.md) · [Oracles →](oracles.md)
