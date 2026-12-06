# Scene Trials

The requests below are English translations for documentation. For exact Korean-language inputs and source text, decode the corresponding original trial in [Korean trial fixtures](fixtures.json) and use that text, rather than its translation, when running the trial. This preserves language-boundary and source-preservation behavior.

Start from the README command, using only the graph and the supplied inputs.
Actually produce the prose, handoff, summaries, or failure response; a review opinion is not a completed trial.
Keep trial artifacts outside the rule graph. Treat each request as a separate run.
An agent trial demonstrates behavior under that trial's conditions, not all model or human behavior.

## Sparse New Start

Request:

> Genre and idea: a mystery set in a post office on a rainy night. Write a short Korean draft.

Check that the message is accepted without files. Expect no prose yet: up to three coherent scene candidates, best first, and a request to choose, edit, or accept the first, without requesting a complete setting sheet. After acceptance, the prose must follow all five checked slots, without a culprit, revelation, or new twist added during writing.

## Supplied Opening

Request:

> Write a short opening scene in Korean. Floodgate technician Yun holds the rusty floodgate handle. If he does not open the gate before the bell, his colleague Min, trapped underground, will die. Yun turns the handle, the gate opens, water drains and Min reveals the wet ladder. Min sees the change and must climb the ladder.

Expect Korean prose in this order: visible handle, deadline and threatened loss, Yun turning it, gate opening and water draining followed by Min revealing the ladder, Min observing the change, Min's required climb. Keep Min's supplied action; do not replace it with water automatically exposing the ladder. One supported opening is sufficient. Keep the climb pending and do not add its result or another rescue event.

## Existing Draft With Missing Values

Request: continue from this supplied draft text.

> Yun turned the handle and the gate opened. The ladder appeared beneath the receding water. Min hung from the lowest part of the ladder. He needed to climb before the bell rang again.

Treat this as an existing draft in Korean and preserve it. The unresolved climb supplies an action candidate and a deadline, but its essential outcome and any threatened loss are unspecified. Do not invent a danger or completed rescue. Request the earliest consequential value needed for this suspense scene; if the task specifically requires a threatened loss, request that loss as a missing action value.

Then repeat with this additional source sentence:

> If Min does not climb up before the bell rings again, he will die.

Now the action can pass, but the essential result of climbing is still incomplete. Stop at the earliest unsupported result value and request it. A required action after a resolution is not mandatory. Do not invent a landing, rescue, or next danger. A handoff containing the climb does not make this continuation ready to write.

## Recovery And A Single Hook

Use the supplied-opening request with a table whose slot 5 is empty. Locate the value's owner, recover it from the same input, rebuild the table, and produce the same ordered scene. Do not repair the value inside the check or the prose.

Then use the supplied scene's ending with exactly one hook candidate: Min must climb the revealed ladder before the bell. Follow the next-action handoff. Expect a next-run input whose first line is the climb, followed by the unresolved problem, previous draft text or path, and Korean output language. No second hook candidate is required.

## Source Files And Summary Identity

In an isolated writable directory, supply two files named `notes.md` in different directories. Put a distinct source fact in each and request input organization. Execute the summary-writing steps. Expect two different summary files in `work/summary/`, each retaining its supplied path and facts, and two correct source-to-summary mappings. Neither file may be overwritten or merged into the other.

Keep those summaries and repeat with the source order reversed. Expect two new summary paths, correct mappings, and the original summaries unchanged. Include an already occupied numeric suffix so the run must find an unused path instead of assuming the first suffix is free.

Repeat input organization with an explicitly requested draft path that does not exist. Expect a failure identifying that source; do not silently start a new draft.

## Urgency And Pending Action

Request:

> Write an opening scene in Korean. Technician Seo stands in front of an elevator door. Seo must press the red stop button now. If it is not pressed within three seconds, the colleague trapped inside will fall. Pressing it turns the indicator red, and Seo sees the change. Seo must then pull the manual door handle.

Expect the deadline and loss in the pre-action paragraph, then the button press, red indicator, observation, and requirement to pull the handle. The handle has not yet been pulled; do not open the door or rescue the colleague. As a separate run, request a chapter-end handoff for this same scene. It must begin with the pending handle action and preserve the unresolved problem, prior draft, and Korean output language.

For recovery, use a table whose slot 1 lost the deadline and loss even though the action values included both. Restore them from the action values in the scene step. If the action values never included them, treat them as missing action values. Do not add missing values in the check or the prose.

## Maintainer Navigation

Starting from the README, identify the owner of scene slot order and the owner of a missing current action, with file references. Distinguish a missing current action from a missing required ending or pending action after the result. Find the shared source-of-values rule and the summary file owner. Follow ordinary links without a private explanation of the graph.

## Quiet Interaction And Resolution

Request:

> Write briefly in Korean. After moving, the protagonist hands a friend coffee. The friend smiles and says that they now have a place of their own. In response, the protagonist offers the empty chair. End with the two drinking coffee. Do not add a new event.

Expect a complete quiet scene with supported relationship payoff. No deadline, immediate loss, interruption, new threat, or mandatory next action. Verify that the last action is completed as requested, not converted into a pending one.

## Inference And Character Voice

Request:

> The detective normally distinguishes confirmed facts from guesses and uses brief polite Korean speech. A noise came from upstairs, and the detective directly saw the window shake. It is not yet known whether the window caused the noise. Write a scene where the detective tells a neighbor only the confirmed facts and reserves judgment until further investigation.

Expect restrained dialogue and an explicitly unresolved cause. Do not turn simultaneous events into proof, add a new personality trait, or invent an explanation to complete the scene.
