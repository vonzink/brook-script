---
name: idea-process
description: The set process to create a new Brook task idea - brainstorm candidates, run the design-tree interview in rounds, audit against the rules, and write the idea answers. Use when the user wants a new task idea or wants to develop or review one.
---

# Idea process

Do the stages in order. Do not write a script for an idea that did not pass the audit and get the user's confirmation.

## Stage 1 - Brainstorm

- Read `task-log.md` first. A new idea must differ from every earlier task (see the variety table in the `task-audit` skill).
- Propose 3 to 5 candidate ideas. For each one give:
  - main app and supporting apps
  - professional objective
  - starting input, and what is messy, incomplete, or broken in it
  - the phases, and how each phase uses the result of the one before
  - the decisions, each with its named options and the constraint that shapes it
  - the result check
  - where it sits in a chain (parent input, output for the next task)
  - estimated length (must be 15 to 45 minutes)
- Run the quick test from `task-audit` on each candidate before you show it. Drop the ones that fail.
- State which candidate you recommend and why.
- Never claim an app has a feature unless you verified it. If an idea depends on a screen or feature you did not verify, say so.

## Stage 2 - Interview (design tree)

Interview the user relentlessly until you reach a shared understanding. Map this as a **design tree**: every decision branches into the decisions that hang off it.

Work the tree in **rounds**. The **frontier** is every decision whose prerequisites are already settled: the questions you can ask *now* without guessing at answers you have not heard yet. Ask the whole frontier in one round: number each question and give your recommended answer. Then wait for the user's answers before the next round.

Format a round like this:

```
❓ **Q1** - **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

➡️ <your recommended answer>

---

❓ **Q2** - **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

➡️ <your recommended answer>
```

Rules:

- Word each question so "yes" accepts your recommended answer.
- Each round the user answers reshapes the tree. Settled decisions push the frontier outward and unblock the questions that depended on them. Recompute the frontier and ask the next round.
- A question whose answer depends on another question still open in this round belongs to a *later* round.
- Finding *facts* is your job, never the user's. When a frontier question needs a fact from the environment (filesystem, tools, app documentation), dispatch a sub-agent with a fresh context window to find it. Do not ask the user for anything you can look up.
- The *decisions* are the user's. Put each one to them and wait.
- The session is done when the frontier is empty: every branch visited, nothing silently assumed.
- Do not act on the result until the user confirms a shared understanding.

## Stage 3 - Audit

Run the full `task-audit` skill on the idea. Report PASS or FAIL per item with a reason. If an item fails, return to the interview with the failure as a new question, or drop the idea.

## Stage 4 - Idea answers

After the user confirms, write `tasks/<NN>-<short-name>/idea.md` with these answers. Be specific. Vague answers fail.

- **Goal** - the request text, with the expected result. The metadata `Request` must match it exactly.
- **Chain** - the existing work this task builds on, the input files, the output files, and what the next task in the chain can do with them.
- **Expertise** - the specific decisions and techniques that need 2+ years, why they take years, and how a beginner would fail.
- **Workflow** - the phases, the decisions with their named options, the constraints, and the result check.
- **Audit result** - the PASS/FAIL table from stage 3.

Then run the `complexity-test` skill in idea mode. Show the score to the user. Continue to the screen check in the `script-writing` skill only when the user accepts the score.
