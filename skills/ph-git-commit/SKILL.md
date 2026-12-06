---
name: git-commit
description: Generate a Conventional Commit message for the staged diff. Use when the user asks for a commit message.
---

Generate a Conventional Commit message for the staged diff.
Steps

    Read git diff --staged.

    Write a commit message in this form:

    <type>[optional scope]: <description>

    [optional body]

    [optional footer]

        Type: feat, fix, docs, style, refactor, perf, test, build, ci, chore, revert.
        Scope: optional; use for the affected component (e.g. api, auth, parser).
        Subject: under 50 characters, imperative mood, lowercase, no trailing period.
        Body: wrap at 72 characters; explain why/what, not how.
        Footer: use for BREAKING CHANGE: or issue references (Closes: #123).

    Output only the commit message, with no commentary or markdown code fence.

Completion

Done when a single Conventional Commit message matching the staged diff is produced.
