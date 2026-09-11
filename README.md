# crowe-codex

A Python library and command line tool that sends one coding task to several language model APIs (Anthropic, OpenAI, Ollama, NVIDIA) in fixed orders, such as one model writes code and another critiques it, and returns the outputs with a score.

## Status

`experimental`. The package installs and 220 of 221 unit tests pass, but the command line strategies do not run: `DualEngine._auto_detect()` in `src/crowe_codex/core/engine.py` is `pass`, so no agents are ever registered and every `crowe-codex adversarial|consensus|verify|pipeline|mesh|evolve|auto` call fails with `Error: 'claude'` (a KeyError), with or without API keys. The library path works if you register agents yourself (see below). Not on PyPI (404), so `pip install crowe-codex` fails. Lint (`ruff`) reports 65 errors, and one test fails on Python 3.13. Every CI run on GitHub has failed. Last commit 2026-02-24; all 11 commits were made on that day.

## Install and first run

Requires Python 3.11 or newer.

```bash
git clone https://github.com/MichaelCrowe11/crowe-codex
cd crowe-codex
python3 -m venv .venv
.venv/bin/pip install -e ".[dev]"
.venv/bin/crowe-codex --version
```

Output on 2026-09-10 (macOS arm64, Python 3.13.14):

```
crowe-codex, version 2.0.0
```

```bash
.venv/bin/pytest tests/ -q --tb=short
```

```
FAILED tests/test_fitness.py::test_base_evaluator_returns_zeros - RuntimeErro...
1 failed, 220 passed in 2.12s
```

The failure is `asyncio.get_event_loop()` raising `RuntimeError: There is no current event loop` on Python 3.13. The tests mock the vendor clients; none of them call a real API.

```bash
.venv/bin/ruff check src/ tests/
```

```
Found 65 errors.
[*] 39 fixable with the `--fix` option (3 hidden fixes can be enabled with the `--unsafe-fixes` option).
```

A command line strategy, with no API keys set:

```bash
.venv/bin/crowe-codex consensus "add two integers"
```

```
Error: 'claude'
Ensure API keys are configured. Run: crowe-codex --help
```

Setting keys does not change this. The engine never reads them.

The library path, with a local Ollama model standing in for all three roles (the only model I had available):

```python
import asyncio
from crowe_codex import DualEngine
from crowe_codex.core.agent import AgentConfig
from crowe_codex.core.ollama_agent import OllamaAgent
from crowe_codex.strategies import Consensus

async def main():
    engine = DualEngine()
    local = OllamaAgent(AgentConfig(name="local", provider="ollama", model="Mcrowe1210/gemma-4-mycelium-e4b:latest"))
    for key in ("claude", "codex", "dispatch"):
        engine.register_agent(key, local)
    result = await engine.run(Consensus(), task="a Python function that adds two integers")
    print("stages:", [o.agent_name for o in result.stage_outputs])
    print("score:", result.confidence.score, "agreement:", result.confidence.cross_vendor_agreement)

asyncio.run(main())
```

```
stages: ['claude', 'codex', 'dispatch']
score: 80 agreement: 0.7
```

The score is not a measurement. See Limits.

Steps I did not run today: any call to the Anthropic, OpenAI, or NVIDIA APIs (no keys were used), `security-audit` with agents, `verify-deps` with agents, the `nim` extra, Python 3.11 and 3.12.

## What runs today

- Vendor adapters, each a thin class with an `execute(prompt)` method: `ClaudeAgent` calls `anthropic.AsyncAnthropic.messages.create` (default model `claude-opus-4-6`); `CodexAgent` calls `openai.AsyncOpenAI.chat.completions.create` (default `gpt-5.3`); `OllamaAgent` calls `ollama.AsyncClient.chat` (default `Mcrowe1210/DeepParallel`, with a keyword table that swaps in other `Mcrowe1210/DeepParallel-*` model names); `NimAgent` calls the OpenAI client against `https://integrate.api.nvidia.com/v1` (default `nvidia/nemotron-4-340b`) and returns a `[NIM_UNAVAILABLE]` string when no key is set. Code: `src/crowe_codex/core/*_agent.py`. Only the Ollama adapter was exercised live today.
- Seven strategies that order prompts across the agents dict keyed `claude`, `codex`, `ollama`, `nim`, `dispatch`: `Adversarial`, `Consensus`, `VerificationLoop`, `Pipeline`, `CognitiveMesh`, `Evolutionary`, `AdaptiveRouter`. Code: `src/crowe_codex/strategies/`. Tests: `tests/test_*.py` with mocked agents. `Consensus` ran live today with the local model.
- `DualEngine.run(strategy, task)` collects the `*_output` strings into `PipelineResult`. Code: `src/crowe_codex/core/engine.py`.
- Security helpers that build prompts and parse model replies: `OWASPScanner`, `SupplyChainVerifier` (also a regex list for typosquat-looking names), `ThreatModelEngine`, `ComplianceMapper`, `AttestationGenerator`. Code: `src/crowe_codex/security/`. These are prompts to a model plus string parsing. They do not run static analysis or query package registries.
- `crowe-codex strategies`, `marketplace`, `dashboard`, `verify-deps`, `security-audit` print tables without failing. With no agents registered the audit prints `0/100 CRITICAL_ISSUES` and `verify-deps` prints `UNKNOWN` for every package.
- `marketplace` lists the built-in strategies from a local JSON index; `dashboard` reads a local JSON store (`src/crowe_codex/cloud/`). Neither talks to a server.
- Plugin loading through the `crowe_codex.strategies` entry point group (`src/crowe_codex/plugins/loader.py`).

## Roadmap (not built)

None recorded in the repo. `src/crowe_codex/cloud/routing_sync.py` describes a hosted sync service in a docstring and marks `sync` as a stub.

## Limits

- The command line strategies are wired to an engine that registers nothing. Fixing `_auto_detect` (or using `AuthManager` in `core/auth.py`, which reads `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, `NVIDIA_API_KEY` but is not called by the engine) is required before any CLI strategy can run.
- The confidence score is a placeholder. `engine.run` sets `architecture_preserved=True`, `tests_passing=True`, `vulnerabilities_found=0`, `owasp_clean=True` unconditionally, and sets `cross_vendor_agreement` to 1.0 if two outputs are byte-identical and 0.7 otherwise (`src/crowe_codex/core/engine.py`). Nothing runs tests or scans code to produce these values.
- `SecurityAttestation` scores are arithmetic over model replies. No claim about the code's security follows from them.
- The `nim` extra depends on `nvidia-nim>=0.1.0`; I did not check that this package exists.
- `AdaptiveRouter` writes its history to `~/.claude/crowe-logic/routing-history.json`.
- No model weights are in this repo. The `Mcrowe1210/DeepParallel*` names are Ollama model tags that must exist on your machine; I did not verify them.
- The CI workflow's PyPI publish job has never run successfully, and the security-scan workflow has failed weekly.

## License and contact

MIT (`LICENSE`, Copyright 2026 Michael Crowe).

Contact: michael@crowelogic.com
