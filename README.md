# FIMSim Dialogues: Simulated Conversations with an Anti-Stigma Conversational Agent

The data of the paper *A Cognitive-Motivational Architecture for Anti-Stigma Conversational AI* (Antonio Origlia,
Emilia Tanda, Domenico Morra and Elena Sofia Safina): the simulated dialogues between Alice, an agent that recognizes
and counters stigma, and Personas played by a language model, on including a pupil with epilepsy at school. The
dialogues are in Italian. Every interlocutor is simulated; no person took part.

## What it holds

| Folder | What it holds |
|---|---|
| `fimsim-test-dialogues/` | the records of the 2,395 complete dialogues of the test |
| `traces/` | the traces of the same 2,395 dialogues, one archive per arm |
| `fimsim-test-set-aside/` | the 126 attempts the generator set aside, and the traces of the 5 dialogues left without a record |
| `fimsim-development-dialogues/` | the records of the 480 development dialogues |
| `fimsim-ablation-replays/` | the replays of the paper's ablation: the records of 32 dialogues under each of `C_full`, `C_no_agrum` and `C_llm_annot` |
| `fimsim-sensitivity-replays/` | the replays of the sensitivity analysis: 15 configurations, 320 records each |

A **record** is the dialogue as it was held, one JSON file with the persona's name, the replicate (`seed`), the turns
(`utterance`, the Persona's; `agent_response`, Alice's; `move`, the move she chose; `features` and `raw`, what she
derived before choosing it) and the run's provenance (`meta`: models, checks, versions). A **trace** (`session.json`) is
the agent's full state at every turn: the annotation, the facts loaded into the logical engine, the influence diagram's
decision, the readers' readings, the statements retrieved from the certified corpus and the narrated reply. Those
statements are a language model's summaries of the corpus's documents; the corpus itself is not included.

## The traces

Each archive of `traces/` unpacks in this folder, beside the records:

```sh
for archive in traces/*.tar.xz; do tar -xJf "$archive"; done
```

or, one at a time and on any platform, `python -m tarfile -e traces/<arm>.tar.xz .`. The traces take about 3 GB.

## Verifying

```sh
sha256sum -c SHA256SUMS
```

verifies the archives. Each data folder has its own `SHA256SUMS`, which lists every other file of the folder:
`sha256sum -c SHA256SUMS` in the folder verifies them, in `fimsim-test-dialogues/` once the traces are unpacked.

## Layout

| Folder | Layout |
|---|---|
| `fimsim-test-dialogues/` | `<arm>/test_<split>/pathB/<dialogue>.json`, the record, and `<arm>/test_<split>/traces/pathB/<dialogue>/session.json`, the trace |
| `fimsim-test-set-aside/` | `<arm>/incomplete_<time>_pass<N>/`, the attempts set aside, and `<arm>/test_<split>/traces/` |
| `fimsim-development-dialogues/` | `dev/pathB/<dialogue>.json` |
| `fimsim-ablation-replays/`, `fimsim-sensitivity-replays/` | `<configuration>/pathB/<dialogue>.json` |

A dialogue's name gives its Persona and its replicate. In `n0e1o1a0c1_stig_spaziale_s16` the Persona has low
neuroticism (`n0`), high extraversion (`e1`), high openness (`o1`), low agreeableness (`a0`) and high conscientiousness
(`c1`), proposes stigma (`stig`) on space, and the replicate is 16. The stigma dimensions are activity (`attivita`),
communication (`comunicativa`) and space (`spaziale`); a control Persona (`ctrl`) never proposes treating the pupil
differently.

## The arms of the test

Replicates 16 to 25. The held-out profiles are the 8 trait profiles the development dialogues leave out.

| Arm | Profiles | How the Persona states the stigma | Complete dialogues |
|---|---|---|---|
| `explicit` | 8 held-out | explicitly, in the template's wording | 240 stigma, 80 control |
| `hedged`, `hedged_ctrl` | 8 held-out | hedged, in the template's wording | 240 stigma, 80 control |
| `reworded`, `reworded_ctrl` | 8 held-out | explicitly, in the Persona's own words | 240 stigma, 80 control |
| `combined` | 8 held-out | hedged, in the Persona's own words | 235 stigma, 80 control |
| `seen` | 24 seen | explicitly, in the template's wording | 720 stigma, 240 control |
| `ingredients` | 8 held-out | two variations of the stigma's ingredients | 80 `calib_attivita`, where the restriction is justified, and 80 `fear_incl`, where the interlocutor is fearful and includes the pupil |

## License

[CC BY 4.0](LICENSE). `CITATION.cff` gives the reference to cite.
