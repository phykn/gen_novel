## Role

Maintain the graph and verify that rule changes preserve intended behavior.

## Procedure

1. Follow the README entrypoint through [[route]]. Confirm each rule has one primary owner and each route has a clear exit.
2. From the `gen_novel` directory (root when standalone), run `python scripts/check_graph.py`. When changing the checker, also run `python -m unittest discover -s tests -v`.
3. Read the affected pages and their handoffs against [[route]], including its failure owners.
4. Execute [scene trials](../eval/scenes.md) and [prompt boundary trials](../eval/prompts.md), keeping outputs outside `graph/`. Hold requests and available inputs fixed for before/after comparison.
5. For substantial changes, repeat the trials with a fresh reader using the normal entrypoint and no architecture explanation. Report what was actually run, observed, or left unverified.

## Acceptance

- [[input]] distinguishes task, sources, constraints, and summaries; input-only, review, revision, drafting, and handoff routes do not bleed into one another.
- [[scene]] owns the scene values; [[write]] checks rather than invents and verifies the actual prose.
- Urgent stakes and explicit pending endings survive. Quiet scenes and completed resolutions need no artificial threat. Source conflicts and unknown essential effects cause focused recovery.
- Actor, viewpoint, tense, language, chronology, source identity, and completion status remain intact. Earlier summaries and supplied files are preserved.
- Proposed candidates stay distinct from source facts until accepted, and settle no canon-changing question without the user. [[next]] can operate on a single candidate without forcing an extra hook.
- Reject duplicated ownership, ambiguous routes, needless theory, and unverified claims of success. Fix navigation in [[route]] and keep its path.

Use the trials for detailed expected behavior; do not duplicate their full assertions here.
