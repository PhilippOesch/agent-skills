---
name: handoff
description: Compact the current conversation into a handoff document for another agent to pick up. Use when the user asks for a handoff, session summary, or context to continue later.
argument-hint: "What will the next session be used for?"
disable-model-invocation: true
---

# handoff

Goal: write a handoff document so a fresh agent can continue the work.

Done when the handoff is saved as an `agent-context` entry.

## Steps

1. **Write the body** (markdown). Include:
   - What was being done and why.
   - Current state: what is done, what is open.
   - Decisions made, with links to related notes or artifacts.
   - Open questions and blockers.
   - Suggested next steps.
   - Suggested skills the next agent should invoke.
   - Gotchas and pointers: non-obvious facts the next agent would otherwise rediscover the hard way.

2. **Save it** via the `agent-context` MCP tool `create_entry`:
   - `cwd`: the current working directory.
   - `type`: `handoffs`.
   - `title`: short topic slug (lower-case, hyphenated).
   - `body`: the handoff markdown.
   - `audience`: `agent`.

The server picks the file name, frontmatter and folder. Do not construct paths, frontmatter or file names, and do not write entry files directly.

The entry lands in the global vault by default, or inside the repo when the repo has a `.agent-context.json` — the server decides, no need to check.

## Compaction guidance

Do not duplicate content already captured in other artifacts (specs, plans, ADRs, issues, commits, diffs). Reference them by path or URL instead. Keep the body as short as the content allows.

Redact sensitive information, such as API keys, passwords, or personally identifiable information.

If the user passed arguments, treat them as a description of what the next session will focus on and tailor the doc accordingly.
