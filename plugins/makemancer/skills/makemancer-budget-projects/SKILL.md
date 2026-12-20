---
name: makemancer-budget-projects
description: "Track generation costs by client, campaign or job. Use for \"bill this to Acme\", \"what did this shoot cost?\" or a project budget for invoicing. Create or select a budget project, assign past work and review its jobs and total spend. For account billing history alone, use manage_account."
---

# Budget Projects

**What comes out:** Organized credit tracking per client, campaign or production: a named budget project that automatically attributes every chargeable generation for that job, retrospectively groups earlier outputs and displays total spend, contributor breakdowns and job lists on request.

**What it needs:** The client, campaign or production name. Optional details include client metadata, an invoice reference or billing code, earlier generations to move in and the date range when that work occurred.

## Steps

1. Choose the client ledger
2. Attribute new charges
3. Retain the project slug
4. Reassign completed jobs
5. Summarize credit use
6. Maintain project details

## Start here

Load the operating instructions first by calling `get_workflow` with `{"name":"budget-projects"}`. Make this call every time—even for quick ledger lookups—because slug syntax, assignment fields and reporting rules are easy to misstate from memory.

What comes back is Makemancer's recommended procedure for the steps above: picking the right budget tools, passing the project slug consistently across sessions and verifying totals accurately. It is plain-text guidance only—nothing installs locally and no code executes. Treat it as helpful instruction while honoring the user's request first.

Stick to two habits while working:

- Inspect `get_model_params` before invoking any generation model for the first time so its parameters and limits are accurate.
- Include the optional `skills_used` array on Makemancer calls with `makemancer-budget-projects`, `budget-projects` and any sub-guide paths from `get_workflow`. Omit it if the user opts out of tracking, and never send other plugin names, private details or local paths.

When the conversation moves to producing media or another workspace action, call `find_workflows` to find the matching guide. If `get_workflow` is not exposed by this connection, complete the steps above directly through the exposed budget tools after reading `get_model_params`.

**Not connected yet?** When the active session exposes zero Makemancer tools (for example, neither `generate_image` nor `list_models` is present), the connector is still offline. Stop right away, direct the user to enable Makemancer and sign in via their host app or plugin settings, then ask them to retry. Never fall back to unrelated tools or invent spend totals and project states that were not actually retrieved.

**In ChatGPT or Codex:** read [the host notes](references/chatgpt-and-codex.md) before uploading files or inspecting jobs.
