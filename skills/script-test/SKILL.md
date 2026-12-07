---
name: script-test
description: Scores a Brook script against the format requirements and the level of detail of its instructions and actions, out of 100, and lists specific ways to improve it. Use after the complexity test, as the last step before the script is shown to the user, or when the user asks to check a script.
---

# Script test

This test gives a score for the format and the detail of a script and tells the user how to improve it. The format rules are in the `script-writing` skill. Read them and `Sample script.pdf` first.

## How to run the test

1. Run the test in a sub-agent with a fresh context. Give it only: `script.md`, `metadata.txt`, `idea.md`, the sample script, and the `script-writing` and `script-test` skill files.
2. Count, do not estimate, where a count is possible:
   - the number of click actions and the number of `**[PAUSE]**` markers
   - the spoken words in each section
   - the number of steps that have no location
3. Calculate the length: spoken words ÷ 130 per minute, plus 1 second for each PAUSE, plus wait time.
4. Do the "stranger test" on each phase: can a person who has never seen this app do each step from the script text only, with no guess? Each step that needs a guess is a defect.
5. For each defect, give the section and quote the line.
6. Do not change the script. Report only.

## Stop conditions

If one of these is true, the maximum total score is 40. Report it first.

- Private or non-public personal information can appear on screen.
- A step uses an AI feature.
- The calculated length is less than 15 minutes or more than 45 minutes.
- A required section is missing (Setup, Opening, Phases, Final-output check, Epilogue).

## Score table (100 points)

| # | Dimension | Points | Full points when |
|---|---|---|---|
| 1 | What and where | 20 | Each step gives the exact on-screen label in bold and the screen location of the element. |
| 2 | Completeness of actions | 15 | Each click, typed value, dropdown selection, scroll, and app switch is written. Repeated steps are written in full. The script says what appears after an action when the next step needs it. |
| 3 | PAUSE markers | 15 | Each click has one PAUSE directly after it. No click is without a PAUSE. |
| 4 | Why | 15 | Each sub-goal and each step that is not obvious has a reason. Each decision gives the options, the alternatives, and the constraint. |
| 5 | Structure | 10 | All sections are there and in order. Setup has the reset state, layout, clipboard text, UI change, "Never click" and "Never open" items, and the PAUSE legend. The Opening is 2 minutes or less and gives the goal, the input, the apps, and the plan. |
| 6 | Ending | 5 | The final output is opened and checked against the Goal before the Epilogue. The Epilogue gives the verification, the key decision, the alternatives, the hardest case, the limitation, and the common mistake. |
| 7 | Speakable text and pace | 5 | Short sentences, first person, present tense. Abbreviations are defined at first use. No silent interval is longer than about 5 seconds. |
| 8 | Timing | 5 | Each section heading has a time estimate. The estimates agree with the calculated length. |
| 9 | Metadata | 5 | Topology agrees with the app switches in the script and uses only LOOKUP, CREATE, MODIFY. Request is identical to the Goal. Task Description is a numbered list. |
| 10 | Verified screens | 5 | The script lists each step that depends on a screen that was not verified. No label or position is invented. |

For dimensions 1 to 4, calculate the score from the defect rate: points × (steps without a defect ÷ total steps), rounded to the nearest whole number.

## Score bands

- 90 to 100: ready to record.
- 75 to 89: usable after small corrections.
- 50 to 74: needs an edit pass.
- 0 to 49: write the script again.

The user makes the final decision. The bands are a guide.

## Report format

```
SCRIPT SCORE: <total>/100 (<band>)
Stop conditions: <none, or the list>
Counts: <clicks> clicks, <pauses> PAUSE markers, <words> spoken words, calculated length <mm:ss>

| # | Dimension | Score | Defects (section + quoted line) |
|---|---|---|---|

Ways to improve (largest gain first):
1. <section> - <the line> - <the corrected line or the missing data>
2. ...

Steps Brook must check on the real screen:
- ...
```

Rules for the improvements:

- Give the corrected text where you can. Example: change "Click Save." to "I'm clicking **Save**, top right of the left panel. **[PAUSE]**".
- Do not invent a label or a position to complete a correction. If the data is missing, write "location not known - verify on screen".
