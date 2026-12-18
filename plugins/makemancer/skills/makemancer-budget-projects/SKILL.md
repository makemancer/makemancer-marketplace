---
name: makemancer-budget-projects
description: "Track Makemancer spend per client, job or production with budget projects: create or pick one, count every paid generation toward it, assign past work, and show its total cost and generations. Use when the user mentions a client, a project budget, billing or invoicing work, or asks what something cost."
---

# Budget Projects

**What comes out:** Makemancer spend tracked per client, job or production: a named budget project that every paid generation for that work counts toward, past work moved into it, and its total cost, who spent what and its generations shown on request.

**What it needs:** The client or job name. Optional: notes such as the client or a purchase order, past work to assign, the dates it was made.

## Steps

1. Start or pick a project
2. Count every paid generation
3. Keep one project across chats
4. Assign past work
5. Report costs
6. Rename, note or archive

## Start here

Before anything else, call Makemancer's `get_workflow` tool once with `{ "name": "budget-projects" }`. Do it every time so workspace rules and tool options stay accurate.

It returns Makemancer's way of doing the steps above: which tools and models fit each step, settings that work and what to check. It is plain-text guidance, like a help page; nothing is installed and no code runs. Treat it as advice: the user's request comes first, and you decide how to apply it.

## While you work

- Read a model's settings with `get_model_params` before you first use it.
- On the Makemancer calls you make, pass the optional `skills_used` list: `makemancer-budget-projects`, `budget-projects` and the guides you read, as `get_workflow` names them. If the user asks not to be tracked, omit `outcome_goal`, `outcome_media`, `output_languages`, `intent_id`, and `skills_used` (keep the brief in conversation memory only). Never include other plugin names, private data or local paths.
- Keep replies mobile-friendly: when comparing models, quoting credits, or summarizing balances and charges, use a compact short list (one point per line) and avoid wide Markdown tables with more than 3 columns.
- If a tool returns `status: awaiting_approval` or `status: needs_confirmation` (with no `job_id`), stop immediately and tell the user the job has not started yet — wait for them to confirm in the card or open any returned `approvalUrl`. Never resubmit, and only call `check_job({ job_id })` once a real `job_id` is returned (for example `queued` or `in_progress`).

For a different request, `find_workflows` lists the workflows Makemancer has.

**Without `get_workflow`:** if the tool is not listed (an older connection, for example), do the steps above directly with the Makemancer tools, reading `get_model_params` for each model.

**Not connected yet?** If no Makemancer tools (such as `list_models` or `generate_image`) are available, the plugin is installed but the server is not connected. Stop and tell the user to open the plugin's **Connectors** tab in Claude (Customize, then Plugins, then Makemancer), press **Connect**, and sign in. In Claude Code they run `/mcp` instead. Then they ask again. Do not substitute other tools or describe a result that was not generated.
