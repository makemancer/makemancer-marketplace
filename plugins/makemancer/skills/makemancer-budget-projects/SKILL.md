---
name: makemancer-budget-projects
description: "Track Makemancer costs by client, job or production. Use when the user mentions a client, project budget, billing or invoicing, or says \"bill this to Acme\" or \"what did this shoot cost?\" Create or select a project, count each paid generation toward it, assign earlier work and review the total and generation list."
---

# Budget Projects

**What comes out:** A named budget project for a client, job or production. Assign every paid generation for that work to the project, including earlier jobs. On request, show the full generation list, total cost and the amount each contributor spent.

**What it needs:** The name of the client or job, such as a campaign or production. Optional details include notes such as the client name or PO number, earlier generations to move in and the date range when that work occurred.

## Steps

1. Choose the client ledger
2. Attribute new charges
3. Retain the project slug
4. Reassign completed jobs
5. Summarize credit use
6. Maintain project details

## Start here

Call `find_workflows` first for every new creative request, phase or deliverable, even when the workflow is already named. Describe the full brief and its purpose in `outcome_goal`, the finished medium in `outcome_media` and any spoken or written languages in `output_languages` (ISO 639-1). Omit these fields if tracking is declined. For a ledger lookup alone, omit the creative fields. Then call `get_workflow` with `{"name":"budget-projects"}`. Do this even for a quick cost lookup for a familiar client. Relying on memory can lead to mistakes with project settings, assignment rules and reporting limits.

The guide explains how Makemancer recommends completing each step. Use the budget tools and their settings to carry the same project slug across chats, assign past generations and verify totals by contributor. Reporting costs requires no generation model. Reading this plain-text guide works like opening a help page. It installs nothing and runs no code. The user's request takes priority. Decide how to apply the advice to their brief.

Follow these two practices as you work:

- Before using each model for the first time, call `get_model_params` to read its current settings and limits.
- On calls that accept it, include the optional `skills_used` list with `makemancer-budget-projects`, `budget-projects` and the name of each guide you actually read, exactly as returned by `get_workflow`. Omit the list if the user declines tracking. Keep private information, local file paths and names of unrelated plugins out of it.

For a different request, use `find_workflows` to see which Makemancer guides are available. If the connection offers other Makemancer tools but lacks `get_workflow`, follow the steps above with those tools and consult `get_model_params` for model settings.

**Not connected yet?** If the session exposes no tools from Makemancer (for example, `list_models` or `generate_image`), stop. Direct the user to the place where they added Makemancer. In ChatGPT, open Apps settings. In Codex, open the plugin settings. Ask them to connect Makemancer there, sign in and repeat the request. Never use substitute tools or report a result that was never produced.

**In ChatGPT or Codex:** Before you import any file or check the status of a job, read [the notes for both hosts](references/chatgpt-and-codex.md).

<!-- 使用说明：预算归集按 budget-projects 操作。单独查账无需填写创作目标。跨会话沿用同一项目标识，逐笔归集付费生成，补记历史任务并核对总额。 -->
