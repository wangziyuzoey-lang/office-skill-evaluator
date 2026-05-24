# Office Skill Evaluator

Evaluate whether a skill, agent, prompt workflow, GitHub repo, or automation is a strong office productivity skill instead of a generic AI demo.

This project is designed for people who scout, curate, migrate, or review productivity-focused skills for enterprise communities such as Feishu Aily SkillHub.

## What It Does

`office-skill-evaluator` helps answer questions like:

- Is this GitHub project actually useful for office work?
- Should this skill be imported directly, adapted first, or rejected?
- Does it create real deliverables such as docs, sheets, slides, tasks, or structured outputs?
- Is it a repeatable workflow or just a one-off prompt demo?
- Is it a good fit for Feishu-style collaboration and enterprise productivity scenarios?

## Who It Is For

- Product operations teams curating AI skills
- Community operators scouting open-source projects
- PMs reviewing whether a workflow deserves to become a reusable skill
- Platform teams building skill marketplaces for work scenarios

## Evaluation Standard

A strong office skill usually has most of these traits:

- Solves a recurring work task
- Fits a clear workplace role or function
- Has structured inputs and concrete outputs
- Produces artifacts or actions, not only chat text
- Reduces repetitive labor or coordination cost
- Can be reused with light parameter changes
- Connects to tools people already use
- Has acceptable permission, safety, and trust boundaries

If something is flashy but mainly entertainment, toy demo, coding-only, or one-off content generation, it should not be treated as a high-quality office skill.

## Files

- [SKILL.md](./SKILL.md): main evaluator skill
- [references/rubric.md](./references/rubric.md): scoring rubric and reject rules

## How To Use

1. Review the candidate.
   Identify the target user, job to be done, workflow shape, and outputs.

2. Score it with the rubric.
   Use the weighted dimensions in [references/rubric.md](./references/rubric.md).

3. Decide the recommendation.
   Choose one of:
   - `Directly import`
   - `Import after adaptation`
   - `Keep for inspiration only`
   - `Reject`

4. Suggest office-oriented adaptation if needed.
   Convert generic demos into structured, role-specific, output-driven skills.

## Scoring Dimensions

- Office relevance
- Workflow closure
- Reusability
- Output usefulness
- Feishu fit
- Safety and trust
- Setup friction
- Differentiation

The weighted total score is calculated out of `100`.

## Recommended Decision Bands

- `80+`: usually `Directly import`
- `65-79`: usually `Import after adaptation`
- `50-64`: usually `Keep for inspiration only`
- `<50`: usually `Reject`

Major blockers can override the score, such as:

- No clear office user
- No reusable workflow
- No concrete deliverable
- Unsafe or unverifiable actions
- Setup burden too high for community adoption

## Example Use Cases

- Screening GitHub repos for office automation value
- Reviewing prompt-based skills before listing them in a marketplace
- Deciding whether an AI workflow should become a formal enterprise skill
- Standardizing quality review for document, spreadsheet, PPT, research, or browser automation skills

## Example Output

```md
# Verdict
`Import after adaptation`

# Summary
This project is useful for office work because it helps transform source materials into recurring deliverables, but it still needs packaging for a clearer target role.

# Scores
- Office relevance: 4/5
- Workflow closure: 4/5
- Reusability: 4/5
- Output usefulness: 5/5
- Feishu fit: 4/5
- Safety and trust: 4/5
- Setup friction: 3/5
- Differentiation: 4/5
- Total weighted score: 80/100

# Why It Works
- Produces clear workplace outputs
- Maps well to recurring reporting workflows

# Risks
- Still too generic for direct marketplace listing

# Adaptation Ideas
- Narrow to a specific office role
- Convert inputs into a guided form

# Recommended Tags
- reporting
- office-automation
- document-workflow
```

## What Good Office Skills Often Look Like

- Weekly report generation from source materials
- Batch contract or policy summarization
- Meeting notes to tasks
- Spreadsheet cleanup and analysis
- Multi-source research briefs
- PPT generation from structured inputs
- Browser-assisted internal workflow automation

## What Weak Candidates Often Look Like

- Generic writing prompts
- Open-ended chat with no deliverable
- Consumer novelty or entertainment
- One-shot demos with poor repeatability
- Tools that depend too much on hidden manual judgment

## Notes

This project is intentionally office-first. It prioritizes business usefulness, repeatability, integration, and concrete deliverables over novelty alone.
