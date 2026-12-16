# Humanity's Last Exam (HLE)

Evaluation tasks generated from the public [`cais/hle`](https://huggingface.co/datasets/cais/hle) dataset (test split). The current manifest contains **2,500 questions**, with one task generated for each source row.

## Dataset composition

| Answer type | Tasks |
| --- | ---: |
| Multiple choice | 591 |
| Exact match | 1,909 |
| **Total** | **2,500** |

The category distribution is:

| Category | Tasks |
| --- | ---: |
| Math | 1,021 |
| Biology/Medicine | 280 |
| Computer Science/AI | 241 |
| Physics | 230 |
| Humanities/Social Science | 219 |
| Chemistry | 165 |
| Engineering | 111 |
| Other | 233 |
| **Total** | **2,500** |

The hashed HLE `id` is used as the task folder name, so each task can be traced back to its source row.

## Task layout

Each task has this general structure:

```
hle/hle-<id>/
├── task.json
└── workspace/
    ├── image.*       # present for visual questions
    └── answer.txt    # agent output, created during evaluation
```

The agent must put its answer in `answer.txt` in the workspace root. The expected answer and source metadata are stored in `task.json`.

The generated tasks use `read_file` and `edit_file`. For the **342 image-based tasks**, the generator also adds the `read_image` tool and places the decoded image in the workspace. An evaluation setup must provide an image-capable `read_image` implementation for those tasks to be answerable.

Task metadata includes fields such as `source`, `source_id`, `category`, `subject`, `answer_type` and `expected_answer`.

## Grading

The standard task runner checks whether the expected output file exists. It does not compare the answer with the HLE ground truth. Use the included helper for content-based grading:

```bash
# Grade one task (reads answer.txt from that task's workspace)
python3 hle/tools/grade.py hle/hle-<id>/task.json

# Grade all generated tasks that have an answer.txt
python3 hle/tools/grade.py --all
```

The grader compares the submitted answer with `expected_answer` and normalizes whitespace. For multiple-choice answers, comparison is case-insensitive. For exact-match answers, it also strips outer math delimiters such as `$...$` and `\\(...\\)`.

Exit code `0` means the answer is correct; `1` means it is wrong or missing.

## Regenerating

The generator requires `pyarrow`:

```bash
python3 hle/tools/generate.py /path/to/test-00000-of-00001.parquet
```

It reads the source rows, generates one task per question and rewrites `manifest.json` with task entries and generation metadata. It overwrites generated `task.json` and workspace files, but does not remove task folders that are no longer present in the source data.

## Visual questions

The manifest records **342 tasks with images**. The generator decodes each image into the task workspace (for example, `image.png`, `image.jpg` or `image.webp`) and refers to it in the prompt. These tasks require an image-capable tool; a text-only `read_file` implementation cannot inspect the image content.
