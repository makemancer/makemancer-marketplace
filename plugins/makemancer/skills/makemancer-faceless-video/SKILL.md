---
name: makemancer-faceless-video
description: "Make a faceless narrated video with Makemancer: an explainer, history piece, story or what-if short with a voiceover in a drawn look such as whiteboard, stickman, paper cut-out or storybook. Use for faceless channel videos."
---

# Faceless Narrated Video

**What comes out:** A video with no presenter on camera where a narrator speaks and drawn pictures carry the idea: one to three minutes, 16:9 or 9:16, in one illustrated style, or a vertical 45 to 60 second short that answers one "what if…" or "why does…" question with every frame drawn in code.

**What it needs:** A topic, a question or a finished script. Optional: length, ratio, style, narrator voice, language, captions, music, facts or sources to use.

## Steps

1. Pick the format and take the brief
2. Pick the style (illustrated)
3. Script, look and cast
4. Show the plan and stop
5. Narration, frames, clips
6. Check every block
7. Assemble, check and deliver

## Start here

Before anything else, call Makemancer's `get_workflow` tool once with `{ "name": "faceless-video" }`. Do it every time, even for a small or familiar request: model settings and limits are easy to get wrong from memory.

It returns Makemancer's way of doing the steps above: which tools and models fit each step, settings that work and what to check. It is plain-text guidance, like a help page; nothing is installed and no code runs. Treat it as advice: the user's request comes first, and you decide how to apply it.

While you work:

- Read a model's settings with `get_model_params` before you first use it.
- On the Makemancer calls you make, pass the optional `skills_used` list: `makemancer-faceless-video`, `faceless-video` and the guides you read, as `get_workflow` names them. Leave it out if the user declines tracking. Never include other plugin names, private data or local paths.
- Keep replies mobile-friendly: when comparing models, quoting credits, or summarizing balances and charges, use a compact short list (one point per line) and avoid wide Markdown tables with more than 3 columns.
- If a tool returns `status: awaiting_approval` or `status: needs_confirmation` (with no `job_id`), stop immediately and tell the user the job has not started yet — wait for them to confirm in the card or open any returned `approvalUrl`. Never resubmit, and only call `check_job({ job_id })` once a real `job_id` is returned (for example `queued` or `in_progress`).

For a different request, `find_workflows` lists the workflows Makemancer has.

**Without `get_workflow`:** if the tool is not listed (an older connection, for example), do the steps above directly with the Makemancer tools, reading `get_model_params` for each model.

**Not connected yet?** If no Makemancer tools (such as `list_models` or `generate_image`) are available, the plugin is installed but the server is not connected. Stop and tell the user to open the plugin's **Connectors** tab in Claude (Customize, then Plugins, then Makemancer), press **Connect**, and sign in. In Claude Code they run `/mcp` instead. Then they ask again. Do not substitute other tools or describe a result that was not generated.

## Save results to the user's folder

When you can read and write local files (Claude Code, Codex, Cowork and similar), save every finished result as soon as its job completes:

1. Download each output from its permanent URL with `curl --fail -L -o <path> <url>` into the current folder, at `makemancer/<YYYY-MM-DD>/<name>-<NN>.<ext>`, for example `makemancer/2026-11-08/product-ad-01.mp4`.
2. Name the file after what it shows, in a few words in the user's language. Number multiple results of one request in order from `01`. Never overwrite a file: use the next free number.
3. Tell the user the saved path or paths.

Where you cannot write files (Claude.ai, ChatGPT), skip this: the result card has a Download button.
