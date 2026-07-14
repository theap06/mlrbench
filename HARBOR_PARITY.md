# Harbor Parity Reproduction — MLR-Bench

This branch (`harbor-parity`) of the fork carries the script used to produce the
**original-side** numbers for the Harbor adapter parity experiment
([harbor#1547](https://github.com/harbor-framework/harbor/pull/1547)). It is the
upstream MLR-Bench codebase unchanged, plus:

- [`parity_runner.py`](parity_runner.py) — clones and runs the **official
  MLR-Agent pipeline from this repo** (idea → literature review → proposal →
  experiment → paper), then scores each paper with the same 9-dimension
  MLR-Judge rubric used on the Harbor side. It does **not** reimplement the
  agent. The script is byte-identical to
  [`adapters/mlr-bench/parity_runner.py`](https://github.com/harbor-framework/harbor/blob/mlr-bench/adapters/mlr-bench/parity_runner.py)
  in the Harbor PR.
- [`.env.example`](.env.example) — parity API configuration template.

## Reproduce the original-side numbers

```bash
git clone -b harbor-parity https://github.com/theap06/mlrbench.git
cd mlrbench
pip install litellm openai python-dotenv

cp .env.example .env   # set OPENAI_API_KEY / ANTHROPIC_API_KEY to your parity key

python parity_runner.py --task-ids \
  iclr2023_bands,iclr2024_bgpt,iclr2025_agenticai,icml2023_spigm,icml2024_alignrl,neurips2023_diffusion,neurips2023_genbio,neurips2024_ssl,neurips2024_math_ai,neurips2024_trl
# or the full benchmark:
# python parity_runner.py
```

Per-task rewards land in `parity_results/<task>/reward.txt` and the aggregate in
`parity_results/parity_rewards.json`.

> **Note on the currently-reported numbers**: the preliminary 10-task figures in
> the Harbor PR (original mean 0.7222, single run per task) predate this script — they were
> generated with an earlier prompt-level reproduction of MLR-Agent. The full
> 201-task parity will be re-run with this script (which invokes the official
> `mlrbench.agent.*` stage functions) once a fresh parity API key is issued.

## Configuration

| Setting | Value |
|---------|-------|
| Agent model | `gpt-5-mini` (via parity API, `OPENAI_BASE_URL`) |
| Judge model | `anthropic/claude-haiku-4-5` (9-dimension MLR-Judge rubric) |
| Reward | `(sum of 9 dimension scores − 9) / 36` → [0, 1] |

## Experiment-stage note

Upstream's experiment stage shells out to a coding-agent CLI
(`claude` / `codex` / `gemini`). The parity API does not provide one, so when no
coding-agent CLI is on `PATH` the runner substitutes an experimental plan
written by the upstream LLM client (the Harbor-side `MlrBenchAgent` has the same
limitation, keeping the comparison fair). All other stages run through the
official upstream code in this repo.
