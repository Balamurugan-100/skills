---
name: pr-description-writer
description: Write a pull request description as exactly three concise bullets covering the problem, cause, and fix. Use when the user asks to create or write a PR description, draft a PR description, or describe changes for a PR.
---

# PR Description Writer

## When to use

Use this skill when the user asks to create or write a PR description, or to describe the current changes for a pull request.

## Workflow

1. **Read the actual change first.** Do not guess.
   - Inspect the current branch and change context (`git status`, `git diff`, `git diff --staged` when relevant, and recent branch commits such as `git log --oneline -n 10`).
   - Read the changed files and any other necessary files (tests, docs, related code) to understand the intent and real impact.
2. **Check repo-specific PR conventions.** Look for PR templates or contribution guidance (for example `.github/pull_request_template*`, `pull_request_template*`, `CONTRIBUTING*`, or PR guidance in `docs/`). Follow relevant repo expectations (required links, issue references, tone, scope) while keeping the required output format below.
3. **Write the description** based on what the change means for users or the system.

## Output format (required)

- Output exactly 3 bullet points, in this order.
- No title, no heading, and no extra text before or after the bullets.
- No labels/titles on the bullets themselves.
- Use `-` for each bullet.

Bullet order:
1. What the issue is.
2. What caused the issue.
3. What the fix is.

## Writing rules

- Keep it simple, clear, and human-readable.
- Explain the intent of the change and its impact on the end user or the system.
- Do not explain the code or implementation details (avoid function names, file names, class names, and code-level mechanics unless absolutely necessary for clarity).
- Be concrete and honest; do not invent impact that is not supported by the diff or context.
- Keep each bullet to 1-2 short sentences.
- If the change is not a bug fix, describe the gap/problem, why it existed, and what the change now enables or improves.
