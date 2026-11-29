# Nirvana GTD Review

Interactive daily/weekly GTD review in Claude, reading and (with confirmation) updating NirvanaHQ through the official Nirvana MCP connector.

## Setup

```
claude mcp add --transport http nirvana https://mcp.nirvanahq.com/mcp
```

Then run `/mcp` in Claude Code and complete the OAuth sign-in for `nirvana`. No tokens or passwords are stored by this skill.

Restart the session after adding the server so the `mcp__nirvana__*` tools load.

## Usage

Say "daily review", "weekly review", "morning review" or "review my tasks". The skill:

1. Confirms the account (`whoami`) and pulls counts (`get_task_counts`).
2. Fetches only the lists each section needs (inbox, overdue, focus, waiting, project next actions; weekly adds Someday/Later, stalled/blocked projects, areas).
3. Walks through the review one section at a time.
4. Saves a markdown checklist to `~/nirvana-review/YYYY-MM-DD-{mode}-checklist.md`.
5. Offers to apply the decisions to Nirvana. Nothing is written without an explicit yes.

## Tools used

`whoami`, `get_task_counts`, `get_tasks`, `get_areas_contexts_people`, `update_tasks`, `create_tasks`.
Writes require a plan with edit capability (`whoami` reports this).
