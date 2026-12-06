## Role

Check the scene values, then render or revise prose, verify the actual text, and deliver the requested output.

## Check

| Slot | Required value |
| --- | --- |
| 1 | Opening context, motivation, applicable stakes |
| 2 | Executed action and actor |
| 3 | Supported change or payoff |
| 4 | Who perceives or experiences it, and how |
| 5 | Supported ending; actor and action if pending |

Check all five slots against [[route]], [[scene]], and [[input]] constraints. Filled cells alone are not a pass: verify causality, source support, viewpoint, and completion status. Quiet closure is valid; an unknown essential result is not closure. Return a failed value to its owner with the slot and reason; do not invent repairs here. For a prose-only review, apply the same criteria to the existing prose without building a table.

## Rendering

- For drafting or a scene-value revision, render the checked table in slot order without forcing five paragraphs. For prose-only revision, keep the source's scene values and edit only the requested passage.
- Dramatize: show the values through what characters perceive, do, and say rather than summarizing them. Use character-specific dialogue and minor details permitted by [[route]]. Do not pad length by repeating beats or adding another scene.
- Render the accepted ending. Leave a pending action pending; let a completed resolution close naturally.

## Prose Verification

Reread the text against the accepted values, relevant sources, and [[input]] constraints:

- Check character behavior and voice, viewpoint access, chronology and relative dates, location, object states, quantities, knowledge, and adjacent-scene transitions.
- Separate observation, testimony, inference, and uncertainty. Correlation or an attempted action is not proof; verify a consequential factual mechanism or leave it conditional.
- Remove redundant explanations, stock gestures, summary where a moment could be shown, and mechanical transitions, while retaining deliberate motifs and the intended ending.

Repair prose-only issues here and recheck. In a review-only task, report issues instead of editing.

## Delivery

- Use the requested form and language. Default to prose, without working tables or verification notes. After it, list only consequential provisional choices the user has not accepted, when there are any; permitted minor details need no list. For continuation return only new prose unless a combined draft is requested.
- Save only to the requested or authorized path, outside `graph/`, preserving the source unless editing it was requested. Report the actual save result; without write access, return the text and state that it was not saved.
- A scene table produces one scene, not a complete chapter by default. Follow [[next]] only for a supported handoff.
