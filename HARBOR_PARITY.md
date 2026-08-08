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

## Result

Running this script over the **full 201-task benchmark** with `gpt-5.2` as the
agent model and `anthropic/claude-haiku-4-5` as the judge produced the
original-side mean of **0.6274** recorded in the Harbor PR (cross-task SEM
0.0049, range 0.417–0.750; Harbor-side `MlrBenchAgent` under the identical
model and judge: 0.6417).

## Reproduce the original-side numbers

```bash
git clone -b harbor-parity https://github.com/theap06/mlrbench.git
cd mlrbench
pip install litellm openai python-dotenv

cp .env.example .env   # set OPENAI_API_KEY / ANTHROPIC_API_KEY to your parity key

python parity_runner.py --model gpt-5.2 --force-plan       # all 201 tasks
# useful variants:
#   --limit 10          sanity subset
#   --skip-judge        generate papers now, score later
#   --judge-only        score previously saved papers
```

Per-task rewards land in `parity_results/<task>/reward.txt` and the aggregate in
`parity_results/parity_rewards.json`. The run is resumable: completed tasks are
cached and skipped.

## Configuration

| Setting | Value |
|---------|-------|
| Agent model | `gpt-5.2` (via parity API, `OPENAI_BASE_URL`) |
| Judge model | `anthropic/claude-haiku-4-5` (9-dimension MLR-Judge rubric) |
| Reward | `(sum of 9 dimension scores − 9) / 36` → [0, 1] |

## Experiment-stage note

Upstream's experiment stage shells out to a coding-agent CLI
(`claude` / `codex` / `gemini`). The parity API does not provide one, so when no
coding-agent CLI is on `PATH` (or with `--force-plan`) the runner substitutes an
experimental plan written by the upstream LLM client (the Harbor-side
`MlrBenchAgent` has the same limitation, keeping the comparison fair). All other
stages run through the official upstream code in this repo.
