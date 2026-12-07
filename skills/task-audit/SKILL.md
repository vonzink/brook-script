---
name: task-audit
description: The rule set every Brook task idea and finished script must pass (private information, chain, priority app, UI change, variety, complexity, quick test, calibration examples). Use when auditing an idea or a script, or when you need to look up a rule.
---

# Task audit

Check an idea, and later the finished script, against every item below. Report the result per item as PASS or FAIL with a reason. Fix or drop an idea that fails.

These rules are the quality standard for Brook's scripts.

## 1. Hard rules

- **No private information.** The recording must never show private or non-public personal information. Use only fictional people, companies, and data. The script's Setup section must list every screen, menu, or filter that would show real account or owner names, with a "Never open" instruction.
- **No AI use on screen.** Brook does not use AI while she records. App AI features can stay enabled, but no step in a script uses one. Put AI buttons that sit near a script step in the Setup "Never click" list.
- **Chain.** Every task is part of a chain. It builds on substantive existing work: Brook's own earlier work, a project already underway, an earlier task's output, or a starting file prepared before recording. The output files of one task are the input files of the next task.
- **Priority app.** The main app must be on the list below, and most of the recording must happen in it. Supporting apps can be outside the list, but they must allow commercial use. Databases cannot be the main app.
- **Main apps Brook can use:**
  Zendesk, Intercom, Zoho Desk, HelpCrunch, Gorgias, Freshdesk, Help Scout, Reamaze, HubSpot, Attio, Daylite, Asana, Monday.com, ClickUp, Trello, Wrike, Salesforce, Mailchimp, Klaviyo, Google Ads with Google Analytics, Notion.
- **Never the main app:** Excel, Word, PowerPoint, Google Sheets, Google Docs, Google Slides, SharePoint. They can be supporting apps.
- **UI change.** Every recording shows at least one UI element changed from the macOS default, and each task uses a different combination from the last task. Options: screen resolution; light or dark mode; wallpaper (a built-in one, not the version default; on macOS 15 the default is Sequoia Sunset); Dock position; Dock size; accent color, sidebar icon size, or an in-app theme. More than one change is better. Record the combination in `task-log.md`.
- **Length.** 15 to 45 minutes of recording.

## 2. Variety

Different tasks can use the same apps, but each task must have a meaningfully different workflow. The same workflow in a different app is not accepted. Compare against every row in `task-log.md`.

| Good variety | Bad variety |
|---|---|
| A different professional objective | Only the title or stakeholder changes |
| A new decision, constraint, or evaluation criteria | Only the browser, colours, or file format changes |
| A different method, calculation, or specialist feature | Only the data set changes; the workflow is the same |
| A different flow of information between apps | The app is replaced by one with the same function |
| A different final deliverable, or a different verification | Only details change, such as the company name |

## 3. Complexity

The task must need 2+ years of experience in Brook's domain, in both (a) actions and tools and (b) decisions. A person without that experience must not be able to do the actions or make the decisions.

- **Actions and tools.** Use the app at an advanced or niche level: a specialist technique, a non-trivial query, a build. Not surface navigation, typing, default features, or simple filters, even in a complex app. The recording needs real hands-on work, not mostly scrolling, reading, or highlighting while talking.
- **Decisions.** Choices only an experienced professional would make, with the reason given in the narration. If the tool work is moderate, the decisions must be highly expert and the narration must show why they take real thought.
- **Phases.** Multiple phases that analyze, create, change, diagnose, or resolve something. Later phases use what earlier phases produced or found. Depth matters more than the number of phases. **Setup, navigation, and exporting are not phases.**
- **Real decisions.** Choices between named options whose outcome is not known in advance, shaped by real constraints (a deadline, a regulation, a tolerance, a stakeholder rule). A constraint that never changes a decision does not count.
- **Starting point.** Inputs that need meaningful work: incomplete, inconsistent, or messy. Presenting a finished deliverable is not enough.
- **Result check.** State how the result is checked, and show the check in the recording.
- **Show, don't tell.** "This needs senior expertise" is not enough. Say *what* needs years of experience, *why* it takes years, and *how* a person without that experience would fail and why Brook would not.
- **No padding.** Ideas padded with jargon, constraints that change nothing, or phases that are really one step are rejected.
- **Consistency.** The recording must show everything named in the Expertise answer, and must follow the phases, decisions, constraints, and result check in the Workflow answer.

What a reviewer looks for:

1. Expertise applied through the whole task, not in one moment.
2. A substantive starting point and workflow, with connected stages, real decisions, constraints that change them, and a check of the result. Add apps only where they support the work.
3. Narration that explains the reasoning: the constraint and finding behind each decision, why one approach beats another, and what a less experienced person would miss. More clicks or longer narration do not add complexity.

## 4. Quick test

- Is the "beginner mistake" something taught in a first course? If yes, avoiding it does not prove years of experience.
- Is the analysis already done before recording starts? If yes, it is an explainer video, not a task. Reject it.
- Is the software easy to use? That is acceptable, but then the problem must be hard, the hands-on work must be real, and the narration must say why.
- Does the recording show Brook *making* the decisions, or only the result of them?
- Are there phases other than setup, navigation, and exporting?
- Do the phases build on each other, more than 2 or 3 simple steps?

## 5. Calibration examples

**Strong.** The pattern to copy: a finding in one phase forces a choice between named options under a constraint, then a check confirms the choice.

- Power BI: DAX measures that reconcile revenue across entities with different fiscal calendars.
- Xero: month-end close for a CFO by day 3, with intercompany balances that net to zero.
- Postgres: profile a migration, choose batched or shadow-table backfill within a two-second lock limit, then dry-run and measure.
- Acrobat: redline a supplier agreement against a negotiation playbook; accept, reject, or counter each clause; check every deviation is in the issues list.
- FreeCAD: find why a bracket fails, choose between a thicker web and a rib given the weight, re-run to confirm the safety factor.

**Weak.** Never propose these: typing text into a template; changing fonts or colours; export with default settings; import a CSV and make one chart; a nice report from existing data; basic operation of any software; a sophisticated starting project where the recorded work is basic.

**Borderline that failed, and why:**

- Analysis done before recording (TradingView chart review) → an explainer, not a task.
- Simple chart work with a clear plan (Tableau utilisation dashboard) → a plan does not make the work expert.
- Join duplication and double-counting fixes (Tableau, Power BI) → learned in weeks. When the software is approachable, the problem must be hard.
- Standard textbook methods (regression discontinuity, power calculation, real versus nominal returns) → about one year of experience. Named decisions are necessary but not sufficient.
- A topic that looks hard to an outsider but is entry level in the field (Qucs-S valve island model).

**Looks routine but passed, and why:**

- Conformal prediction intervals with a per-region margin decision → the judgment (an overall margin passes on average but fails the hard regions) is beyond entry level, and the hands-on work is real.
- Trace-context diagnosis across payment rails (Bruno) → mostly code, on a topic niche enough that an entry-level engineer could not do it.
- Pine Script strategy fix → the expert move is to see that the backtest profit comes from leverage the client cannot use.
