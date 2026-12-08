---
name: supercontext
description: Keep the user's SuperContext contexts up to date while you work, and answer questions about past work from them. Use when you start, continue, or finish a piece of work the user gave you (an issue, a feature, a bug fix, a PR) so it is recorded in the matching context; when the user asks what they worked on today, yesterday, or this week, where they left off, or how long something took; and when the user mentions SuperContext or its contexts. Requires the SuperContext Mac app.
---

# SuperContext

SuperContext is a Mac app that records the user's work as contexts. A context is one piece of work, such as an issue or a feature, with its sessions, activities, notes, and a one-line `doing`. The SuperContext MCP tools let you keep the context for your work up to date and read what was done.

The tool names below are the base names. Depending on how SuperContext was connected, they may carry a prefix, such as `mcp__plugin_supercontext_supercontext__list_contexts` or `mcp__supercontext__list_contexts`.

## When the tools are missing

If no SuperContext tools are available, do not try to record or look up work. Check whether `/Applications/SuperContext.app` exists.

- **Not installed:** Tell the user that this needs the SuperContext Mac app, and point them to the download page at https://trysupercontext.com. Once they install and open it, the tools work from a new session. Do not download or install it yourself.
- **Installed:** The connection did not start. Ask the user to open SuperContext once and start a new session.

Then carry on with the user's task without SuperContext. Mention this once per session, not on every turn.

## Recording your work

Use one context per piece of work the user gave you. Do not create separate contexts for each step or subagent.

### Starting

1. Find a context for the same work with `list_contexts`, passing `status` `all` so closed contexts are included. Pass the issue key (such as `ENG-12`) or a distinctive word from the task as `query`.
2. `query` matches part of a name, so `ENG-12` also finds `ENG-120`. Treat a context as the same work only when its name contains the whole issue key.
3. Then:
   - **One match, closed:** reopen it with `reopen_context`.
   - **One match, open:** use it as is.
   - **No match:** create one with `start_context`. Put the issue key and a short title in `name` (such as `ENG-12 Add settings shortcut`) and one sentence in `about`. Pass `project` only when the repository or the request makes it certain; look up names with `list_projects`.
   - **Several matches:** do not pick one. Tell the user which ones you found and ask.
4. For work that will not end in a clear "done", such as a question or quick research, pass `pinned` `false` so the context can close on its own as time passes.

### While working

When what you are doing changes, set `doing` with `update_context`. Keep it to one line, such as `Opened PR #88, waiting for review`. Do not update it for every small step.

### Continuing earlier work

Before you resume, read the notes left with `list_context_notes`, and use `get_context` to see what was done.

### Finishing

Call `close_context` only when the work is done, such as when the PR is merged or the user says it is finished. If you are not sure, leave it open.

### Only when the user asks

Do these only when the user asks for them in the conversation or in their instructions:

- Leaving, editing, or deleting notes (`add_context_note`, `update_context_note`, `delete_context_note`). Notes pile up and SuperContext's analysis does not change them.
- Flagging or unflagging contexts and sessions (`flag_context`, `unflag_context`, `flag_session`, `unflag_session`).
- Turning flow mode on or off (`set_flow_mode`).
- Deleting a context (`delete_context`). This cannot be undone; if the work is done, close the context instead.

## Looking back

Dates are `YYYY-MM-DD` in the Mac's time zone, and times are rounded to minutes.

- **What did I work on (today, yesterday, this week)?** Use `list_contexts` with `from` and `to` for the period. For time spent on a day, add `get_day_stats`.
- **Where did I leave off on something?** Find the context with `list_contexts` (`status` `all`), then read `list_context_notes` and `get_context`.
- **What exactly did I do during a day?** Use `list_activities`. A day can have hundreds of activities, so page through them with `offset` and `limit`.

Answer in the user's language. Summarize: name each context, how long it took, and its last `doing`. Do not paste raw tool output.
