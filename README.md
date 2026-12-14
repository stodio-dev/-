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
