# VeraGrid LLM Benchmark

Benchmark large language models on AC optimal power flow (AC-OPF) multiple-choice questions using [VeraGrid](https://github.com/SanPen/VeraGrid).

The suite evaluates three interface modes on a fixed **150-question** set derived from one power-system circuit:

| Mode | What the model can do |
|------|------------------------|
| `no_tool` | Answer from reasoning alone (no tools, no code execution) |
| `code_generation` | Write one Python script; it is executed once in the reference environment |
| `agent` | Use a full agent loop (shell, files) with a seeded workspace and reference OPF runner |

Model calls go through the **Cursor Agent CLI** (`cursor-agent`), or optionally the Claude Code CLI.

## Repository contents

| Path | Role |
|------|------|
| `benchmark_runner.py` | Run model × mode sweeps; writes JSONL checkpoints |
| `benchmark_report.py` | Aggregate results into tables, figures, and a PDF |
| `benchmark_appendix_report.py` | Extra appendix figures and PDF |
| `web_opf_agent.py` | Reference VeraGrid AC-OPF solver |
| `evaluator.py` | Load questions and extract answer letters |
| `agent.py`, `tools.py`, `prompt_builder.py` | Cursor-agent helpers used by the runner |
| `opf_mcq_generator_150.py` | Optional: regenerate the 150-question set |
| `mcq_questions.web.json` | Frozen eval set (150 MCQs) |
| `eval_circuit.web.json` | Circuit used by every question |
| `opf_results.web.json` | Reference OPF solution |
| `benchmark_results/raw/` | Recorded per-question traces from the paper runs |

## Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

For report generation (matplotlib / reportlab):

```bash
pip install -r requirements-report.txt
```

Requirements:

- Python with `VeraGridEngine` (see `requirements.txt`)
- `cursor-agent` on your `PATH` (to re-run models)

To use a different Python for the reference OPF and generated scripts:

```bash
export VERAGRID_PYTHON=/path/to/python
```

## Regenerate tables and figures

No API calls required. Uses the included JSONL under `benchmark_results/raw/`:

```bash
python benchmark_report.py
python benchmark_appendix_report.py
```

Outputs are written under `benchmark_results/`.

## Run the benchmark

Smoke test:

```bash
python benchmark_runner.py --limit 2 --models gpt-5.2 --modes no_tool --workers 1
```

Full sweep (example):

```bash
python benchmark_runner.py \
  --models gpt-5.2 claude-4.5-sonnet gemini-3-flash grok-4.3 grok-4.5-xhigh composer-2.5 claude-opus-4-8 \
  --modes no_tool code_generation agent \
  --workers 4
```

Results append to `benchmark_results/raw/{model}__{mode}.jsonl` and resume if a run is interrupted.

Optional Claude Code backend:

```bash
export CLAUDE_BIN=/path/to/claude
python benchmark_runner.py --backend claude-code --models ... --modes ...
```

## Regenerate the question set (optional)

The eval set is frozen in `mcq_questions.web.json`. To rebuild from the reference OPF:

```bash
python opf_mcq_generator_150.py --input opf_results.web.json -o mcq_questions.web.json --seed 0
```

Refresh the OPF solution from the circuit:

```bash
python web_opf_agent.py \
  --json-file eval_circuit.web.json \
  --results-output opf_results.web.json \
  --vnom 20
```

## Notes

- Included JSONL files are the recorded paper runs. Fresh model runs may differ across API or model versions.
- `agent.py` / `tools.py` / `prompt_builder.py` are import dependencies of the runner; you do not need the interactive website agent to use this repo.
