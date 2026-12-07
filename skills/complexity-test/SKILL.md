---
name: complexity-test
description: Scores a Brook task against the complexity requirements, out of 100, and lists specific ways to increase the complexity. Use two times - on the idea after the grill step and before the script is written, and on the final script after the rewrite step. Also use when the user asks how complex a task or idea is.
---

# Complexity test

This test gives a score for the complexity of a task and tells the user how to improve it. The rules are in the `task-audit` skill, section 3 to 5. Read them first.

## Two modes

- **Idea mode** (process step 3). Run it on `idea.md` before the script is written. It finds a weak idea before you write a full script.
- **Script mode** (process step 9). Run it on the final `script.md`. It confirms that the script shows the complexity on screen.

Write the mode at the top of the report. Save each report in `scores.md`.

## How to run the test

1. Run the test in a sub-agent with a fresh context. The sub-agent must not see the conversation that made the idea or the script. A writer who scores their own work gives scores that are too high.
   - Idea mode: give it `idea.md`, `task-log.md`, and the `task-audit` and `complexity-test` skill files.
   - Script mode: give it `idea.md`, `script.md`, and the same two skill files.
2. Use the correct evidence for the mode.
   - Idea mode: score from the answers in `idea.md`. A decision counts only if the idea names its options and its constraint. Score dimensions 6 and 7 from the planned result check and the Expertise answer.
   - Script mode: score from the script, not from the idea. A decision counts only if the script shows Brook make it on screen and say the reason.
3. For each score, quote the lines that are the evidence. If there is no evidence, the score is 0 for that item.
4. Do not change the idea or the script. Report only.
5. In script mode, compare the two scores. If the script score is lower than the idea score, say which planned items the script does not show.

## Stop conditions

If one of these is true, the maximum total score is 40. Report it first.

- The analysis is done before the recording starts (an explainer, not a task).
- The only phases are setup, navigation, and export.
- The main "beginner mistake" is taught in a first course.
- The script shows only the results of decisions, not the decisions.

## Score table (100 points)

| # | Dimension | Points | Full points when |
|---|---|---|---|
| 1 | Decisions | 25 | There are 2 or more decisions between named options. The outcome is not known before the work. Each decision needs 2+ years of domain experience. The narration says why the selected option is better and what each alternative would do. |
| 2 | Actions and tools | 20 | The work uses advanced or niche features of the main app (a specialist technique, a build, a non-trivial query or automation). Most of the recording is hands-on work, not scrolling, reading, or pointing. |
| 3 | Connected phases | 15 | There are 3 or more real phases. Each later phase uses a finding or product of an earlier phase. No phase is one step. |
| 4 | Starting input | 10 | The input is incomplete, inconsistent, or messy, and the task changes it substantively. |
| 5 | Constraints | 10 | Each constraint (deadline, regulation, tolerance, stakeholder rule) changes a decision in a visible way. |
| 6 | Result check | 10 | The script checks the result against the Goal on screen, with a method that can fail. |
| 7 | Show, don't tell | 10 | The narration says what needs experience, why, and how a beginner would fail. It does not use empty statements such as "this needs expertise". There is no jargon padding. |

Guide for partial points: full = all conditions are true; half = the item is there but weak or shown one time only; zero = not shown in the script.

## Score bands

- 85 to 100: strong.
- 70 to 84: acceptable, with improvements available.
- 50 to 69: borderline. A reviewer will possibly reject it.
- 0 to 49: weak. Change the idea.

The user makes the final decision. The bands are a guide.

## Report format

```
COMPLEXITY SCORE (<idea mode | script mode>): <total>/100 (<band>)
Stop conditions: <none, or the list>

| # | Dimension | Score | Evidence (script lines) | Gap |
|---|---|---|---|---|

Nearest calibration example: <the example from task-audit section 5 that is most like this task, and why>

Ways to improve (largest gain first):
1. <specific change> - <dimension> - <estimated points gained>
2. ...
```

Rules for the improvements:

- Each improvement must be a specific change to this task. Example: "Add a third option to the suppression decision: block soft bounces after two failures. Show the two contacts it would remove." Not: "Add more decisions."
- Do not recommend more clicks, more apps, or longer narration as a way to add complexity.
- Do not invent app features. If an improvement depends on a feature you did not verify, say so.
- The estimated points are estimates. Label them as estimates.
