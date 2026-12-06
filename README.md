# gen_novel

A small graph for drafting, continuing, reviewing, or revising fiction from the material already available, without requiring a finished setting sheet. It also supports input organization and next-action handoffs.

## Start

Use an AI session with access to this directory, or supply the files in `graph/`. Copy the request below and omit unused fields.

```text
Read graph/route.md.

Task:
Genre and idea:
Protagonist:
Opening scene:
Existing draft file:
Constraints:
```

The entrypoint holds [the task routes](graph/route.md). A draft defaults to prose rather than a working table; specify a path if you want a file.

## Maintenance

Follow [graph/review.md](graph/review.md). From the `gen_novel` directory (root when standalone):

```sh
python scripts/check_graph.py
python -m unittest discover -s tests -v
```

The checker validates local links, page registration, and evaluation coverage, excluding code examples, external URLs, and fragment destinations. Behavioral trials in [eval/scenes.md](eval/scenes.md) and [eval/prompts.md](eval/prompts.md) assess actual outputs; passing the link checker does not validate prose.
