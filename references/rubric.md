# Office Skill Rubric

Use 0-5 for each dimension.

## 1. Office Relevance

- `5`: Directly solves common workplace tasks for clear roles such as ops, HR, finance, sales, PM, admin, support, or managers
- `3`: Adjacent to work but still somewhat generic
- `1`: Mostly consumer, hobby, or novelty
- `0`: Not office-related

Weight: `20`

## 2. Workflow Closure

- `5`: Covers a real workflow from input to artifact or action
- `3`: Useful midpoint step but not full workflow
- `1`: Mostly brainstorming or chat
- `0`: No usable workflow

Weight: `15`

## 3. Reusability

- `5`: Reusable across teams or repeated tasks with small input changes
- `3`: Reusable but narrow
- `1`: One-off or highly bespoke
- `0`: Demo only

Weight: `15`

## 4. Output Usefulness

- `5`: Produces documents, sheets, slides, structured summaries, records, tasks, or system actions
- `3`: Produces useful text but needs manual rework
- `1`: Mostly inspiration
- `0`: No clear deliverable

Weight: `15`

## 5. Feishu Fit

- `5`: Naturally maps to Feishu docs, sheets, drive, wiki, tasks, meetings, IM, approvals, or browser-based internal systems
- `3`: Can fit after some adaptation
- `1`: Weak fit
- `0`: No realistic fit

Weight: `10`

## 6. Safety And Trust

- `5`: Low-risk and easy to review
- `3`: Moderate risk but manageable with checks
- `1`: High risk, weak verification, or unclear permissions
- `0`: Unsafe for community promotion

Weight: `10`

## 7. Setup Friction

- `5`: Easy to understand and use
- `3`: Some setup or dependency burden
- `1`: Fragile or credential-heavy
- `0`: Too hard for broad adoption

Weight: `10`

## 8. Differentiation

- `5`: Distinct use case or clearly better packaging than generic chat
- `3`: Useful but common
- `1`: Easily replaced by a plain prompt
- `0`: No differentiated value

Weight: `5`

## Weighted Score

Compute:

`sum((dimension_score / 5) * weight)`

Maximum: `100`

## Fast Reject Rules

Reject or down-rank sharply if any of these are true:

- No repeat usage scenario
- No workplace owner or target role
- No concrete output
- Too dependent on hidden manual judgment
- Strong security, privacy, or compliance concerns
- Better framed as a general prompt than a standalone skill

## Good Office Skill Patterns

- Weekly report generation from source materials
- Batch policy or contract summarization
- Meeting notes to task extraction
- Spreadsheet cleanup plus analysis
- Multi-source research brief creation
- PPT generation from structured inputs
- Browser-assisted internal system data entry
- Approval or reconciliation workflow helpers

## Weak Patterns

- “Write something better” with no workflow
- Generic life coaching or motivational chat
- Pure image fun or meme generation
- Open-ended chat with no deliverable
- Single-shot demos that do not generalize
