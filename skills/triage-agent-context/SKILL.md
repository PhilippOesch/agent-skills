---
name: triage-agent-context
description: "Triage stale agent-context entries. Run weekly (Friday)."
disable-model-invocation: true
---

# triage-agent-context

Find stale agent-context entries and close the ones the user approves.

Use only the `agent-context` MCP tools to change entries. Change no status before the user approves the table.

## Stale rule

Age = today's date minus the entry's `updated` (yyyy-mm-dd).

- Type `specs`: never stale.
- `draft`: stale when age is more than 7 days.
- `active`: stale when age is more than 14 days.

## Steps

1. Call `list_entries` with no `cwd` and no `project`. This returns draft and active entries of all projects. Each item has `path`, `title` and `frontmatter` (`type`, `status`, `updated`).
2. Apply the stale rule. Done when every listed entry is marked stale or not stale.
3. Read each stale entry (`path`). Propose `done`, `dropped` or `keep` with a one-line reason. Done when every stale entry has a proposal.
4. Show one table: path, type, status, updated, proposal, reason. Wait for the user to approve or edit it.
5. For each approved `done` or `dropped` row, call `set_status(path, status)`. This moves the entry to the archive, or deletes it when the store is a git repo (git history keeps it). `keep` changes nothing.
6. Report how many entries were closed and how many remain stale.
