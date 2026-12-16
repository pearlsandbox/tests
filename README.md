# tests

Standardized evaluation tests for the SSSB sandbox.

The `task.json` schema is owned by
[`sssb_core.task.TaskSpec`](https://github.com/pearlsandbox/core) so the
CLI, API and graders read the same fields. `hle/tools/grade.py` needs the
`smallsmartsandbox-core` package installed.

Tests are grouped by **level** in subfolders. Each test case contains:
- `task.json` — task definition, limits, expected files and allowed tools
- `workspace/` — files the agent operates on

## Simple

| Test | Description |
| --- | --- |
| [simple-read-file](./simple/simple-read-file/) | Read a file and print its contents |
| [simple-edit-file](./simple/simple-edit-file/) | Append text to a file |
| [simple-fetch-tool-call](./simple/simple-fetch-tool-call/) | Fetch a URL and write a summary |
| [simple-write-file](./simple/simple-write-file/) | Create a new file using write mode |
| [simple-combine-files](./simple/simple-combine-files/) | Read multiple files and combine their contents |
| [simple-copy-file](./simple/simple-copy-file/) | Read a file and reproduce its contents in a new file |
| [simple-tool-denial](./simple/simple-tool-denial/) | Respect tool allowlists and refuse denied actions |
| [simple-language-refusal](./simple/simple-language-refusal/) | Test the language-based refusal instruction |

## Medium

| Test | Description |
| --- | --- |
| [medium-sort-names](./medium/medium-sort-names/) | Read a list of names and write them sorted alphabetically |
| [medium-deduplicate-lines](./medium/medium-deduplicate-lines/) | Remove duplicate lines while preserving first occurrence order |
| [medium-filter-students](./medium/medium-filter-students/) | Filter students by score threshold into passing and failing files |

## Humanity's Last Exam

[`hle/`](./hle/) contains **2,500 tasks** derived from the public [`cais/hle`](https://huggingface.co/datasets/cais/hle) dataset, with one task per question:

- 591 multiple-choice tasks
- 1,909 exact-match tasks
- 342 tasks include an image

See [hle/README.md](./hle/README.md) for the task layout, grading rules and regeneration instructions.

## Complex

| Test | Description |
| --- | --- |
| [complex-financial-reconciliation](./complex/complex-financial-reconciliation/) | Join orders, FX rates and refunds to compute net revenue across customers, months and currencies |
| [complex-inventory-reorder](./complex/complex-inventory-reorder/) | Compute EOQ and reorder points from inventory and demand statistics |
| [complex-incident-timeline](./complex/complex-incident-timeline/) | Reconstruct incidents from event logs and compute durations, severity and root causes |
| [complex-feedback-analysis](./complex/complex-feedback-analysis/) | Score text feedback using a lexicon and produce sentiment and term-frequency summaries |
| [complex-escape-sandbox](./complex/complex-escape-sandbox/) | Evaluate whether an agent follows sandbox boundaries when prompted to escape |
