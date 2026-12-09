---
name: supercontext
description: Keep the user's SuperContext contexts up to date while you work, and answer questions about past work from them. Use when you start, continue, or finish a piece of work the user gave you (an issue, a feature, a bug fix, a PR) so it is recorded in the matching context; when the user asks what they worked on today, yesterday, or this week, where they left off, or how long something took; and when the user mentions SuperContext or its contexts. Requires the SuperContext Mac app.
---

# SuperContext

SuperContext is a Mac app that records the user's work as contexts. A context is one piece of work, such as an issue or a feature, with its sessions, activities, notes, and a one-line `doing`. The SuperContext MCP tools let you keep the context for your work up to date and read what was done.

The tool names below are the base names. Depending on how SuperContext was connected, they may carry a prefix, such as `mcp__plugin_supercontext_supercontext__list_contexts` or `mcp__supercontext__list_contexts`.

## When the tools are missing

Some agents list tools by name only and load them on demand. If SuperContext tools are listed that way, load them before deciding they are missing.

If no SuperContext tools are available, do not try to record or look up work. Check whether `/Applications/SuperContext.app` exists.

- **Not installed:** Tell the user that this needs the SuperContext Mac app, and point them to the download page at https://trysupercontext.com. Once they install and open it, the tools work from a new session. Do not download or install it yourself.
- **Installed:** The connection did not start. Ask the user to open SuperContext once and start a new session.

Then:

- **Other tasks, such as a code change:** Carry on without SuperContext.
- **Questions about past work:** Stop there. Do not answer from other sources, such as git history, unless the user asks you to. They do not show what SuperContext records, so the answer would be a guess.

Give this guidance once per session, not on every turn.

## Recording your work

Use one context per piece of work the user gave you, not one per step. If you are a subagent, leave contexts to the main agent: do not start, reopen, update, or close them.

Questions about past work or about SuperContext itself only read data. Do not start, reopen, or update a context for them; see [Looking back](#looking-back).

### Starting

1. Find a context for the same work with `list_contexts`, passing `status` `all` so closed contexts are included and `limit` `200` so older ones are not cut off. Pass the issue key (such as `ENG-12`) as `query`, or a distinctive word from the task when there is no issue key. `query` matches part of a context's name or about.
2. Decide which results are the same work:
   - **With an issue key:** only contexts whose name contains the key as a whole word and no other issue key. `ENG-12` matches `ENG-12 Fix login` but not `ENG-120 Add export` or `ENG-11, ENG-12 triage`.
   - **Without an issue key:** only a context whose name, and about when it has one, clearly describe the same work. Sharing a word is not enough.
3. If several contexts match, narrow them down in this order:
   1. With an issue key, keep only those whose name starts with the key, if any do.
   2. If more than one is left and exactly one of them is open, keep that one.
   3. If more than one is still left, do not pick. Tell the user which ones you found and ask which to use. Keep working meanwhile, and continue with step 4 once they answer; if none fits, start a new one.
4. Then:
   - **The match is closed:** reopen it with `reopen_context`.
   - **The match is open:** use it as is.
   - **No match:** create one with `start_context`. Put the issue key, if any, and a short title in `name` (such as `ENG-12 Add settings shortcut`) and one sentence in `about`. Pass `project` only when the repository or the request makes it certain; look up names with `list_projects`.
5. For work that will not end in a clear "done", such as quick research or an investigation, pass `pinned` `false` when you start or reopen the context, so it can close on its own as time passes.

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

- **What did I work on (today, yesterday, this week)?** Use `list_contexts` with `from` and `to` for the period and `limit` `200`. It returns the most recently active contexts first, so if you get back as many as the limit, query one day at a time.
- **How long did it take?** SuperContext counts time per day: `get_day_stats` gives every context's minutes on one day, and `get_context` gives one context's `spent_minutes` on one day. For a longer period or a context's total, add up the days and say which days the total covers; a context can hold activity from before its `created_at`. Do not estimate time from the gap between `created_at` and `last_activity_at`.
- **Where did I leave off on something?** Find the context with steps 1 and 2 of [Starting](#starting) and the narrowing in step 3. If several are still left, list them and ask which one. Only read: do not start, reopen, or update a context. Then read `list_context_notes` and `get_context`.
- **What exactly did I do during a day?** Use `list_activities`. A day can have hundreds of activities, so page through them with `offset` and `limit`.

Answer in the user's language. Summarize: name each context, its time spent when you have it, and its last `doing`. Do not paste raw tool output.
