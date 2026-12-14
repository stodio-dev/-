# CL — Concept Language

An experimental compact, domain-neutral language for technical communication between machines and AI models. CL aims to reduce token usage and semantic drift by assigning each concept a unique code and making epistemic status explicit.

## Components
- [SPEC.md](SPEC.md): normative grammar, modes, validation and examples.
- [lexicon.json](lexicon.json): machine-readable vocabulary; [lexicon.txt](lexicon.txt) is the compact model-facing representation.
- [cl.py](cl.py): Python parser, validator, compressor and natural-language glosser.
- [experiment/](experiment/README.md): comparative experiments against natural language, including relay experiments in v2.

## Usage
Requires Python 3. From the repository root:

```sh
python cl.py check example.cl
python cl.py gloss example.cl
python cl.py pack example.cl
python cl.py lexicon
```

This is a research prototype; reduced token usage and improved fidelity are experimental goals, not guaranteed outcomes.


## Reading order
Start with [SPEC.md](SPEC.md), then [CRITICAL_INVARIANTS.md](CRITICAL_INVARIANTS.md) and [AGENTS.md](AGENTS.md). The [experiment protocol](experiment/README.md) and [v2 protocol](experiment/v2/README.md) document evaluation separately from the language specification. Experimental results are not proof of universal compression or reasoning improvements.

## Workflow diagram

```mermaid
flowchart TD
  N0["Concept representation"] --> N1
  N1["CL encoding"] --> N2
  N2["Parser and validation"] --> N3
  N3["Gloss or relay"] --> N4
  N4["Evaluation"]
```
