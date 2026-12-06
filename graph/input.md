## Role

Identify the requested task, source facts, and output constraints.

## Intake

1. Read the user's message and requested files. Record each source identity (path or distinct inline source) and one-line contents. Inline text needs no file. If a requested source is unreadable, identify it and request accessible contents.
2. Record the requested task separately from input type: `existing draft` if draft text is present, otherwise `new start`. A draft may be source material for a review, revision, or new scene; its presence does not authorize continuation.
3. Identify confirmed, uncertain, and delegated values using [[route]]. Resolve material conflicts through explicit user corrections; otherwise report the conflicting sources and ask only if resolution is needed for the requested task. Never silently blend versions or let a summary override its source.
4. Record the intended target scene or revision scope, genre effect if supplied, and output constraints. Do not require a complete setting, character sheet, or style guide.
5. Summarize each file separately if there are multiple files or a file mixes prose and notes. Inline text needs no summary file. Preserve source identity, facts, order, uncertainty, deadlines, and pending actions. Reread the source when a summary is insufficient.
6. Return the organized sources for input-only tasks; otherwise follow the task route in [[route]].

## Output constraints

- Language: explicit request → existing draft language when continuing or revising → main input language. Ask only if still unclear.
- Record protagonist, viewpoint, tense, tone, length, format, forbidden additions, invention permissions, and requested output path.
- Continue from the manuscript's end state; for revision, preserve the state at the target passage and its surrounding continuity. Do not restart completed actions.
- Carry these constraints through drafting, verification, and handoffs. Record persistent provisional details separately from prose when notes or file updates are requested.

## Summary files

Write required summaries during execution, outside `graph/`, to `work/summary/<source-stem>.md`. Keep the original source path in each summary and record the source-to-summary mapping. Reuse the newest summary for the same source if it is strictly newer than the source. Otherwise, if the path is used or exists, find an unused numeric suffix; never overwrite a supplied file or earlier summary. Do not merge different sources into one summary. Without write access, retain separate summaries in context, marked `in chat`.

## Leave

- Requested task, target, input type, genre effect, and output constraints
- Source list and summary locations
- Confirmed facts, material conflicts, undecided values, and permitted invention
