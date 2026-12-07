---
name: script-writing
description: How to write a Brook recording script, its metadata, and its input-file list - structure, the PAUSE after every click, what/where/why narration, timing, and the pre-delivery checklist. Use when writing, editing, or checking a script or metadata for an approved idea.
---

# Script writing

Write a script only for an idea that passed the `idea-process` stages. Read `Sample script.pdf` before the first script of a session. It is the gold standard. Output is Markdown only.

The script is a spoken script. Brook reads it aloud while she does the actions on screen.

## 0. Screen check (before you write)

A script fails in the recording if a label or a position is wrong. Verify the screens first.

1. From `idea.md`, make a list of each app screen, panel, and dialog that the script will use.
2. Ask the user for a screenshot of each one from Brook's account, in the state it will have at recording time. If a screenshot is not possible, ask for a description: the exact labels and their positions.
3. Save the screenshots in `tasks/<NN>-<short-name>/screens/`. Make sure that they show no private information.
4. Write `screens.md`. For each screen, record the exact labels of the elements the script will use and the position of each element.
5. Write the script only from `screens.md`. If the script needs an element that is not in `screens.md`, ask for it. Do not use your memory of the app.
6. If the user tells you to continue without a screen, mark each step that depends on it with `(not verified)`.

## 1. Structure of `script.md`

1. **Title** - `<Fictional company> - <App> <Task>: Spoken Script`, then the estimated total length.
2. **Setup (not read)** - a bullet list Brook completes before recording:
   - The reset state of each app (for example which workflows are off, which records exist).
   - Window and tab layout, and which apps are minimized in the Dock.
   - The exact position of menu items the script refers to.
   - Clipboard content to copy before recording, if any. Give the text in a code block.
   - The UI change for this task.
   - **Never click** and **Never open** items: anything that shows private information, starts an AI feature, or breaks the task.
   - The legend: `PAUSE = pause 1 second after the click.`
3. **OPENING (about N min, 2 min maximum)** - starts with *(Start recording.)*. Covers the goal, the starting input (or the parent task's output), the apps, and the plan as a numbered list of goals. Defines every abbreviation. States that the data is fictional.
4. **PHASE n - <name> (about N min)** - one section per phase. Each phase opens with the goal it serves and why this step comes now.
5. **Final-output check** - before the epilogue, open the final output and show that it meets the expected result in the Goal.
6. **EPILOGUE (about 1 min)** - reflects on the points that best show expertise: how completion was verified, the key decision, the alternatives and what they would have done, the trickiest case, the limitation, and the common mistake. Ends with *(Stop recording.)*.

## 2. Step rules

- **Every click gets `PAUSE` directly after it.** One click, one PAUSE, one second. No exceptions. Typing and scrolling get no PAUSE unless they end with a click. Write the marker as `**[PAUSE]**`.
- **Every step has the verbal line and the action description.** The spoken words name the action as it happens:
  `I'm clicking **Add another branch**, bottom of the left panel, centered. **[PAUSE]**`
- **Say what, where, and why.**
  - What: the exact on-screen label of the element, in bold.
  - Where: its screen location ("top right of the left panel", "7th item in the left-hand menu", "second box down").
  - Why: the reason, for every sub-goal and every step that is not obvious.
- **Be very detailed.** Write every click, every typed value, every dropdown choice, every scroll, and every app switch. Never write "repeat for the others". Write each repetition in full.
- **State what appears after an action** when Brook needs it to find the next element ("The branch editor opens in a panel on the left.").
- **Decisions.** At each decision, name the options, say what each alternative would do, state the constraint, and say why the chosen option wins. Tie the result to specific records where possible ("Blocking any email warning would lose Zoe.").
- **No long silences.** Silent gaps over about 5 seconds must be rare. If an action takes long (a load, a long scroll), give Brook a line to say during it.
- **Speakable text.** Short sentences. Present tense, first person ("I'm clicking..."). Spell out abbreviations on first use. No symbols Brook cannot read aloud.
- **Stage directions** that are not read go in italics in parentheses.
- **No AI steps.** Brook does not use AI features while she records.
- **Timing.** Put an estimate in each section heading. Estimate: spoken words ÷ 130 per minute, plus 1 second per PAUSE, plus wait time. The total must be 15 to 45 minutes.
- **Hands-on share.** Most of the time must be real work in the main app, not reading or pointing.
- **Verified screens only.** Do not invent menu names, button labels, or positions. List every step that depends on a screen you did not verify, so Brook can check it.

## 3. `metadata.txt`

Follow `Metadata Master FIle.rtf`. Deliver only the three fields. Leave out the example section and the "please delete" section.

```
Topology: <App> (<LOOKUP|CREATE|MODIFY>) -> <App> (<...>) -> ...

Request: <the Goal text>

Task Description:
1. ...
2. ...
3. ...
```

- **Topology** - every app visit in chronological order. Repeat an app each time the script returns to it. Use only LOOKUP, CREATE, or MODIFY. It must match the app switches in the script.
- **Request** - identical to the Goal in `idea.md`, character for character.
- **Task Description** - a high-level summary as a numbered list.

## 4. `inputs.md`

We make the input files together with the user. List:

- each input file, what it contains, and how it was made
- the parent task, if this task continues a chain
- each output file, named for the next task in the chain

## 5. Review checklist

Use this checklist in the Review step. Make a list of the defects. Correct them in the Edit step. Then write one clean version in the Rewrite step. After the Rewrite step, run the `complexity-test` skill, then the `script-test` skill, and save the two reports in `scores.md`.

Verify each item:

- [ ] The script passes the `task-audit` skill, item by item.
- [ ] Estimated total is 15 to 45 minutes. The opening is 2 minutes or less.
- [ ] Every click has a PAUSE.
- [ ] Every step has what and where, and why for all non-obvious steps.
- [ ] Every decision names its options, alternatives, and constraint.
- [ ] Unverified screens are listed for Brook.
- [ ] No private information can appear. "Never open" items are in Setup.
- [ ] No step uses an AI feature.
- [ ] The final output is opened and checked against the Goal before the epilogue.
- [ ] The epilogue covers the expertise points.
- [ ] Topology matches the script's app switches. Request matches the Goal exactly.
- [ ] Everything in the Expertise and Workflow answers appears in the script.
- [ ] `inputs.md` is complete.
- [ ] `task-log.md` has the new row. The UI combination differs from the last task.
