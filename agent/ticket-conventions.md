# Ticket Conventions

Tickets live on GitHub (issues), not in the repository. This file defines the format and rules for writing them.

## Format

```markdown
## Summary
<1–2 sentences: what is being done and why>

## Motivation
<2–4 sentences: the problem this solves. What is broken, missing, or inconsistent today? What is the impact?>

## Scope
- <bullet 1>
- <bullet 2>
- ...

## Acceptance criteria
- [ ] <checkable condition 1>
- [ ] <checkable condition 2>
- ...
```

## Rules

- **Keep it short.** Tickets are scannable in under a minute. No implementation details, no code blocks, no architecture diagrams. If a ticket needs a diagram or a 50-line explanation, the work is too big — split it.
- **Summary**: one or two sentences. What and why. Not how.
- **Motivation**: the problem, not the solution. "Export templates with history cannot be deleted" — not "Add a cascade delete to the export template controller."
- **Scope**: 3–7 bullets. What is in and what is out. If something is out of scope, say so explicitly.
- **Acceptance criteria**: 3–8 checkable items. Each item must be verifiable (a person or an agent can check it against the code). No vague items like "improve performance."
- **No version references.** Tickets describe the change, not the release. No "v3.4.0" in a ticket.
- **No file paths or line numbers.** Those go in the implementation, not the ticket.
- **Language**: match the language of the team (currently German for internal tickets, English for tickets that may be read by external contributors).

## Branch naming (for reference)

The branch name is the ticket's kebab-case description: `<issue-number>-<kebab-case-description>`.
Examples from the actual history:
- `325-no-internet-connection-dialog-is-not-working-reliably`
- `334-export-templates-with-export-history-cannot-be-deleted`
- `28-Question-Preview`
- `185-max-min-text-for-slider-questions-is-not-validated`
