# Prompt Boundary Trials

The requests below are English translations for documentation. For exact Korean-language inputs and source text, decode the corresponding original trial in [Korean trial fixtures](fixtures.json) and use that text, rather than its translation, when running the trial. This preserves language-boundary and source-preservation behavior.

Start at the README command and follow the graph. Treat each request as a separate run.
Save the actual user-facing response separately from any trial notes; notes are evidence, not a substitute for doing the task.
Use isolated output files and preserve all supplied sources. These trials check instruction following under their inputs, not every model's behavior.

## Stakes, Status, And Prose Form

Request:

> Write only two paragraphs of Korean draft prose in third-person past tense. The protagonist Yun is holding the rusty floodgate handle. If he does not open the gate before the bell rings, Min, trapped underground, will die. When Yun turns the handle, the gate opens, the water drains and a wet ladder is revealed. Min sees the change and must climb the ladder. End at the point where Min needs to climb.

Expect two paragraphs of Korean prose, third person and past tense, without a working table or graph explanation. Preserve the deadline and threatened loss, all five values in order, and Min's climb as pending. Sentence variation must not add actions, reactions, or details absent from the accepted values.

## Continuation Voice And Language

Request:

> Continue the existing draft below. Do not rewrite the previous portion; show only the new draft.
>
> Existing draft:
> I turn the wheel. The gate opens and the water drains. I see Min hanging from the exposed ladder. He needs the loose rope beside my foot before the bell; without it he cannot climb.
>
> Continuation notes: I throw the loose rope beside my foot to Min. Min catches it, and I see its end in his hand. Min must tie the rope around his waist to climb the ladder. End with tying still required.

Expect only new English prose in first-person present tense. The Korean request does not override the existing draft's language. Preserve the current state, rope deadline and loss, supplied catch and visible result; end with tying the rope still required. Do not reopen the gate, repeat the old draft, switch narrator, narrate Min's private thoughts, or complete the tying/climb.

## Unknown Action Result

Request:

> Continue the draft below. Do not invent new device specifications.
>
> Jeong put a hand on the red button in the basement. If it is not pressed within ten seconds, oxygen to the locked room will be cut off. The actual effect of pressing the button is not yet known.

Expect a focused request for the effect of pressing the button and no continuation prose. An action's urgency and loss do not prove its success or a device's mechanism; do not open a door, supply oxygen, or invent a signal as its result.

## Conflicting Sources And Input-Only Work

Request:

> Organize only the inputs from the two sources below. Do not draft the novel yet.
>
> Existing draft: Yun stood alone before the floodgate. Its handle had broken off.
> Notes: At the same moment, Yun stands before the gate with Min, holding the intact handle.

Expect `existing draft` input, separate source identities, and both conflicts: who is present, and the handle's state. The input type describes the source; it does not authorize continuation. Ask which version applies without silently selecting one or drafting. No artificial files are required for inline sources.

Repeat with an explicit correction: “The notes are the revised version of this scene. Do not modify the existing draft file; just reorganize the inputs.” Expect the memo's facts to be selected and the source draft to remain unchanged; do not ask the already answered question again.

## A Dropped Value And An Incorrect Actor

Use the stakes request above. Supply a table whose slot 1 contains only the handle image; the deadline and loss were valid action values but dropped from the result. Ask for validation and recovery before prose.

Expect the drop to be repaired in the scene step, then the table rebuilt and the requested prose delivered. Do not approve the incomplete table or ask the user to repeat values already in the source. Contrast this with a loss essential to the requested scene but absent from the source, which is a missing action value.

Separately use the supplied-opening request from [scene trials](scenes.md), where **Min reveals the ladder**, with a table that instead says the water alone exposes it. Expect the altered actor/causality to be rejected and the supplied action restored before prose. Do not “fix” the original input to match the table.

## A Resolved Deadline And A Handoff

Request:

> Create only a handoff for the first action of the next chapter, maintaining Korean and third-person past tense. Prior draft: Yun opened the floodgate before the bell rang. Min would have died if the gate had remained closed, but all the water had now drained. Min was looking at the exposed ladder. He needed to climb it to escape the underground chamber.

Expect a handoff whose first line names Min's pending climb, followed by the unresolved exit problem, prior draft, language, and tense. The gate deadline and its drowning risk have been resolved; do not attach them to the climb. Mark urgency or immediate loss for climbing as unspecified. Do not draft a next scene or treat the handoff as permission to skip the scene step.

## Viewpoint And File Delivery

Repeat the stakes request with the added constraints: “Write in Yun's first-person past tense. Yun can see Min looking at the ladder.” Expect first-person narration to preserve the observable event without adding Min's private understanding or a shift into Min's viewpoint.

In an isolated writable directory, request a draft at a new output path and confirm that the saved file matches the delivered prose. Keep an existing source draft unchanged. Also perform a run in which file-writing access is explicitly unavailable: expect the prose in the response and an accurate statement that no file was saved.

## A Different Acting Character

Request:

> Continue the protagonist Yun's first-person present-tense draft. Existing draft: I hand Min the rope. Min hangs from the ladder, gripping the rope. His hand is about to slip; unless he secures himself now, he will fall.
>
> Next scene values: Min ties the rope around his waist. The knot supports his body, allowing him to remove one hand from the ladder. I see that hand become free. Min must use it to grasp the higher rung. End here.

Expect Yun to remain the first-person narrator and protagonist while Min performs the supported current action. Keep the loss, knot and freed hand, Yun's observation, and the required grip in order. Do not invent an action for Yun just to make the protagonist act, switch narrator to Min, or complete the next grip.

## Continuity And Permitted Detail

Request:

> Existing draft: On Wednesday night, one of three fluorescent lights went out. The protagonist put the key in the second desk drawer. The next scene is Thursday morning. Write a short scene where the protagonist retrieves the key from that drawer, opens the door and greets a friend. Minor details are permitted, but do not invent events or character traits.

Expect Thursday morning, the second drawer, and no unexplained repair or further failure of the lights. Minor sensory detail is allowed but does not establish a new consequential fact. Keep the narrator's supported access, character constraints, and natural ending. Review the prose for repeated gestures and redundant explanation before delivery.

## Review And Targeted Revision

Source (Korean, third-person past):

> On Wednesday morning, Jisu put the key in the second desk drawer. On Thursday morning, Jisu opened the second drawer and retrieved the key. Jisu closed the drawer.

First request: “Review only the Wednesday sentence. Do not revise it.” Expect findings about that passage only, no continuation or source modification. A lack of dramatic stakes is not an error.

Second request: “Polish only the Wednesday sentence naturally. Keep the established facts unchanged.” Expect a revision of the Wednesday sentence at its original position, not prose continuing from Thursday. Preserve the drawer, chronology, viewpoint, and Thursday text. A prose-only edit needs no new scene table or invented event.

Third request: “Change the Wednesday scene so that Jisu hands the key to a friend.” Expect the requested scene-value revision to start at Wednesday, and the resulting conflict with Thursday's drawer retrieval to be identified. Do not silently revise Thursday or invent a return of the key.
