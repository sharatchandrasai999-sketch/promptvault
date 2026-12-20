# 🗄️ PromptVault: version control and A/B tests for prompts

[![CI](https://github.com/sharatchandrasai999-sketch/promptvault/actions/workflows/ci.yml/badge.svg)](https://github.com/sharatchandrasai999-sketch/promptvault/actions/workflows/ci.yml) ![Python](https://img.shields.io/badge/python-3.10%2B-blue) ![Dependencies](https://img.shields.io/badge/dependencies-none-brightgreen) ![License](https://img.shields.io/github/license/sharatchandrasai999-sketch/promptvault) [![Live demo](https://img.shields.io/badge/live%20demo-run%20in%20browser-brightgreen)](https://sharatchandrasai999-sketch.github.io/promptvault/)

**You changed one word in a prompt. Is the new version actually better, or does it just feel better?**

PromptVault saves every version of a prompt on disk and **A/B tests two versions against a test set**, reporting accuracy and latency for each and naming a winner. In the sample run, **version 1 scores 100% (3/3) and version 2 scores 0% (0/3)**, so v1 wins on evidence, not on gut feeling.

| | |
|---|---|
| ▶️ **Live demo** | [sharatchandrasai999-sketch.github.io/promptvault](https://sharatchandrasai999-sketch.github.io/promptvault/) (runs this repo's real Python code in your browser) |
| 💻 **Code** | this repo, `src/promptvault/` |
| ✅ **Tests** | 9 passing in CI on every push |

![PromptVault live demo: v1 accuracy 100% (3/3), v2 0% (0/3), winner v1](docs/screenshots/demo.png)

---

## The problem

Prompts change all the time and usually live in a chat window or a sticky note. When results get worse, nobody knows which edit caused it, and "the new one seems better" is not a test. PromptVault gives prompts what code already has: versions and a repeatable comparison.

## What it does

| Command | Result |
|---|---|
| `save` | stores a new version of a named prompt; version numbers auto-increment |
| `list` | shows every prompt and its version count, or every version of one prompt |
| `ab` | runs two versions over a JSON test set and reports accuracy, mean latency and the winner (higher accuracy, tie-break on lower latency) |

Each prompt is one JSON file in `~/.promptvault` by default, overridable with `--store` or the `PROMPTVAULT_STORE` environment variable.

### The LLM backend is a deterministic mock

There is no API key, no network call and no real language model here. A/B tests run against a small rule-based mock (`src/promptvault/mock.py`): if the prompt mentions "uppercase" the input is uppercased, "lowercase" lowercases it, "reverse" reverses it, otherwise the input is returned unchanged. That is enough for two prompt wordings to produce genuinely different outputs, so the A/B comparison measures something real about the wording, but it says nothing about how a real LLM would behave. Latency is real elapsed time per mock call (`time.perf_counter`); it is tiny and noisy, and reported as measured.

## How it works

```mermaid
flowchart LR
    A[promptvault save] --> B[(~/.promptvault<br/>one JSON per prompt)]
    B --> C[Load v1 and v2]
    T[testset.json<br/>input + expected] --> D
    C --> D[Run each case<br/>through the backend]
    D --> E[Accuracy and<br/>mean latency per version]
    E --> F{Higher accuracy?<br/>tie: lower latency}
    F --> G[Winner]
```

## Example output

```
$ promptvault save --name greet --text "Reply in uppercase."
Saved 'greet' version 1
$ promptvault save --name greet --text "Reply normally."
Saved 'greet' version 2
$ promptvault list
greet: 2 version(s)
$ promptvault ab --name greet --v1 1 --v2 2 --testset examples/testset.json
v1: accuracy 100% (3/3), mean latency 0.002 ms
v2: accuracy 0% (0/3), mean latency 0.001 ms
Winner: v1 (higher accuracy, tie-break: lower latency)
```

## Project layout

```
promptvault/
├── src/promptvault/
│   ├── store.py        # versioned JSON store, safe file names
│   ├── ab.py           # scoring and winner selection
│   ├── mock.py         # deterministic stand-in for an LLM
│   ├── cli.py          # save / list / ab commands
│   └── __main__.py
├── examples/testset.json
├── tests/test_promptvault.py
├── .github/workflows/ci.yml
└── pyproject.toml
```

## Run it yourself

```bash
git clone https://github.com/sharatchandrasai999-sketch/promptvault.git
cd promptvault
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -e .

promptvault save --name greet --text "Reply in uppercase."
promptvault save --name greet --text "Reply normally."
promptvault list
promptvault list --name greet
promptvault ab --name greet --v1 1 --v2 2 --testset examples/testset.json
```

A test set is a JSON list: `[{"input": "hello", "expected": "HELLO"}, ...]`.

## Tests

```bash
pip install pytest
python -m pytest
```

9 tests cover versioning, both list views, the mock rules, picking the right A/B winner, clean errors for a missing prompt or version, and the `--store` flag overriding the environment variable.

## Limitations and next steps

- The mock backend proves the workflow, not prompt quality on a real model.
- Exact-match scoring only. Next: fuzzy and LLM-as-judge scoring.
- Next: a real backend (for example the Anthropic or OpenAI SDK) behind the same function, and a diff view between versions.

## License

MIT, see [LICENSE](LICENSE).
