---
name: office-skill-evaluator
description: Use when evaluating whether a skill, agent, prompt workflow, GitHub repo, or automation is a high-quality office scenario skill suitable for enterprise productivity communities such as Feishu Aily SkillHub. Applies to skill scouting, content operations, migration triage, and quality review for document, spreadsheet, presentation, research, workflow, reporting, and automation use cases.
---

# Office Skill Evaluator

Use this skill to judge whether a candidate is a strong office productivity skill rather than a generic AI demo.

## What To Evaluate

Apply this skill when the candidate is any of:

- A GitHub repo
- A prompt-based skill
- An agent workflow
- A browser automation flow
- A document, spreadsheet, or presentation automation
- A research, reporting, or internal ops workflow

## Core Standard

A high-quality office skill should meet most of these conditions:

- Solves a real recurring work task
- Fits a clear workplace role or function
- Has structured inputs and concrete outputs
- Produces artifacts or actions, not only chat text
- Reduces repetitive labor, coordination cost, or handoff loss
- Can be reused with small parameter changes
- Can reasonably connect to tools people already use
- Has acceptable risk, accuracy, and permission boundaries

If the candidate is impressive but mainly entertainment, coding-only, toy demo, or one-off content generation, do not classify it as a strong office skill.

## Evaluation Workflow

1. Identify the job to be done.
   Clarify who uses it, how often, and what manual process it replaces.

2. Extract the workflow shape.
   Note the inputs, steps, dependencies, outputs, and whether it writes back to tools or only returns text.

3. Score the candidate.
   Use the rubric in [references/rubric.md](references/rubric.md).

4. Judge Feishu/Aily fit.
   Prefer candidates that can plausibly map to docs, sheets, drive files, meetings, tasks, forms, IM, wiki, or browser-based internal systems.

5. Recommend an action.
   Choose one:
   - `Directly import`
   - `Import after adaptation`
   - `Keep for inspiration only`
   - `Reject`

## Office-First Heuristics

Prefer candidates with these traits:

- Batch document handling
- Spreadsheet analysis and reporting
- PPT, briefing, or summary generation
- Research synthesis from multiple sources
- Meeting, task, approval, HR, finance, sales, or ops workflows
- Form filling, record syncing, data cleaning, or browser-side repetitive actions
- Reusable templates for recurring internal work

Be cautious with:

- Pure vibe-writing skills with no downstream action
- Personal entertainment or consumer novelty
- Heavy domain claims without validation
- Security-sensitive automations with unclear guardrails
- Tools that require many hidden credentials or fragile setup
- Demos that look polished but do not map to real work

## Output Format

Return the evaluation in this structure:

```md
# Verdict
`Directly import | Import after adaptation | Keep for inspiration only | Reject`

# Summary
1-3 sentences on what the skill does and whether it is truly office-oriented.

# Scores
- Office relevance: X/5
- Workflow closure: X/5
- Reusability: X/5
- Output usefulness: X/5
- Feishu fit: X/5
- Safety and trust: X/5
- Setup friction: X/5
- Differentiation: X/5
- Total weighted score: XX/100

# Why It Works
- ...

# Risks
- ...

# Adaptation Ideas
- ...

# Recommended Tags
- ...
```

## Decision Rules

- `80+` and no major red flags: usually `Directly import`
- `65-79`: usually `Import after adaptation`
- `50-64`: usually `Keep for inspiration only`
- `<50` or serious safety / trust / relevance issues: `Reject`

Override the score if there is a major blocker such as:

- No clear office user
- No reusable workflow
- No concrete deliverable
- Unsafe or unverifiable actions
- Setup burden too high for community adoption

## Adaptation Guidance

When a candidate is promising but not ready, suggest how to office-ize it:

- Narrow the audience to a specific role
- Convert free-form prompting into structured inputs
- Change output into docs, sheets, slides, tasks, records, or messages
- Add file templates, field mappings, or workflow steps
- Add Feishu-native handoff points
- Reduce permissions and operational risk

## Notes

- Prioritize business usefulness over novelty.
- Prioritize repeatability over “looks cool”.
- Prioritize integration and deliverables over pure conversation quality.
