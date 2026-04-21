# OLMo-in-loop-evals

In-loop evaluation package used by X-gram training.

This repository is a standalone copy of the OLMo in-loop evaluation package used
by the X-gram training stack. It is kept in a separate GitHub repository because
it includes packaged tokenizer files, cached Hugging Face datasets, and
prebuilt OpenEval request files that make the package larger than the main
X-gram code repository.

## Installation

Install directly from GitHub:

```bash
pip install git+ssh://git@github.com/Longyichen/olmo_in_loop_evals.git
```

Or install an editable local checkout:

```bash
git clone git@github.com:Longyichen/olmo_in_loop_evals.git
cd olmo_in_loop_evals
pip install -e .
```

When used with X-gram, place or clone this repository under the X-gram workspace:

```bash
cd /path/to/X-gram
git clone git@github.com:Longyichen/olmo_in_loop_evals.git packages/olmo_in_loop_evals
pip install -e ./packages/olmo_in_loop_evals
```

## Contents

- `src/olmo_eval/tasks.py`: task definitions and task registry.
- `src/olmo_eval/metrics.py`: scoring utilities for language-model evaluation.
- `src/olmo_eval/tokenizers/`: packaged tokenizer JSON files.
- `src/olmo_eval/hf_datasets/`: cached Hugging Face dataset shards used by the
  in-loop tasks.
- `src/olmo_eval/oe_eval_tasks/`: prebuilt OpenEval request files.

## Notes

This repository is intended as an evaluation dependency for X-gram. For model
training, install the main X-gram repository first, then install this package as
an optional eval dependency.
