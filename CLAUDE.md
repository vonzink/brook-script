# Brook Scripts Workspace

## Purpose

This workspace makes recording scripts for Brook. Brook records her Mac screen while she does a complex professional task. She says what she does, where she does it, and why. The recordings are used for AI training.

- **Brook's domain:** Alignment and enterprise SaaS operations.
- **Script length:** 15 to 45 minutes of recording.
- **Output format:** Markdown only.
- **Quality standard:** the rules in the `task-audit` skill.
- Brook does not use AI while she records.
- We make the input files together with the user.

## Writing style

Write all instructions in this file and in the skill files in the style of ASD-STE100 Simplified Technical English:

- Use short sentences. One instruction for each sentence.
- Use the active voice and the imperative ("Read the task log.").
- Use one word for one meaning. Do not change a term after you define it.
- Use simple verb tenses.
- Explain a technical term the first time you use it.

Use the same style for reports and questions to the user.

## Process

Do the steps in this order. Do not skip a step.

| # | Step | What you do | Skill |
|---|---|---|---|
| 1 | Brainstorm | Read `task-log.md`. Give 3 to 5 candidate ideas. Recommend one. | `idea-process` |
| 2 | Grill | Interview the user in rounds until no question remains. Audit the idea. Get the user's confirmation. Write `idea.md`. | `idea-process`, `task-audit` |
| 3 | Complexity test (idea) | Get the complexity score of the idea. Show it to the user. The user decides: continue, improve the idea, or stop. | `complexity-test` |
| 4 | Screen check | Get a screenshot or a description from Brook for each app screen that the script will use. Write `screens.md`. | `script-writing` |
| 5 | Write | Write the first draft of `script.md`, `metadata.txt`, and `inputs.md`. | `script-writing` |
| 6 | Review | Read the draft against the checklist in `script-writing`. Make a list of defects. Do not correct them in this step. | `script-writing` |
| 7 | Edit | Correct each defect in the list. | `script-writing` |
| 8 | Rewrite | Write the full script again as one clean version. Read it as speech. Make sure that it is consistent from start to end. | `script-writing` |
| 9 | Complexity test (script) | Get the complexity score of the script and the improvements. | `complexity-test` |
| 10 | Script test | Get the script score and the improvements. | `script-test` |
| 11 | Present | Show the user the script, the scores, and the improvement lists. | - |

Rules for the process:

- Do not start step 3 until the user confirms the idea in step 2.
- Do not start step 4 until the user accepts the idea score in step 3.
- Do not start step 5 until step 4 is complete. If a screen is not verified, the user must tell you to continue without it.
- Run steps 3, 9, and 10 in a sub-agent with a fresh context. A sub-agent is a second agent that does not see this conversation.
- Do not change the script after step 8 unless the user tells you to. The scores must describe the script that the user sees.
- In step 11, the user decides if the script is acceptable. Do not make this decision for the user.
- If the user asks for changes, make them, then do steps 9 to 11 again.

## Skills (`skills/`)

The skill files are in the visible `skills/` folder. `.claude/skills` is a symlink (a pointer) to it, so Claude Code can load them. Edit the files in `skills/`. Do not delete the symlink.

| Skill | Use it to |
|---|---|
| `idea-process` | Make and develop a task idea: brainstorm, interview, audit, idea answers. |
| `task-audit` | Find the rules: private information, chain, priority apps, UI change, variety, complexity. |
| `script-writing` | Write the script, the metadata, and the input list. Review them against the checklist. |
| `complexity-test` | Give a complexity score out of 100 and ways to increase the complexity. |
| `script-test` | Give a format and detail score out of 100 and ways to improve the script. |

## Files

```
Sample script.pdf          # the model for the script format
Metadata Master FIle.rtf   # the required metadata format
task-log.md                # one row for each task; read it before each brainstorm
skills/                    # the skill files
tasks/<NN>-<short-name>/
  idea.md                  # Goal, Chain, Expertise, Workflow, audit result
  script.md                # the spoken script
  metadata.txt             # Topology, Request, Task Description
  screens.md               # the verified app screens: labels and positions
  screens/                 # the screenshots from Brook
  inputs.md                # input files and output files for the chain
  scores.md                # the test reports (idea score, script scores)
```

## Working rules

- Do not invent rules. If a rule is not in the skills, ask the user.
- Do not invent app behavior, menu names, or screen positions. Make a list of what you did not verify.
- Keep facts, assumptions, and estimates separate.
- Do not put private or non-public personal information in a script or an input file. Use fictional data.
