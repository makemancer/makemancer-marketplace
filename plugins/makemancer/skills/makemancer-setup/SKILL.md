---
name: makemancer-setup
description: "Guided first run for Makemancer: open with one short message offering 3 zero-asset first-creation choices (a 5-second video clip, an image, or a natural voiceover), quote live credits before generating, and optionally set up reusable photos, Characters, voices, or brand themes only after the user picks a direction. Use when the user runs plugin setup, has just installed or connected Makemancer, or asks to get started or for a tour. For a specific media request, use the matching outcome skill instead."
---

# Set up Makemancer

**What comes out:** A short guided first run tailored to the user's chosen first creation (a 5-second text-to-video clip, a generated image, or a natural voiceover), with optional follow-up setup for reusable photos, Characters, voices, or brand themes only after they pick a direction.

**What it needs:** Nothing required to start. Ask for photos, a logo, or brand references only after the user chooses a task that actually needs them.

## Steps

1. Welcome and ask
2. Turn references into anchors
3. Show how it will look
4. First video
5. A voice, while the video renders
6. What they have not set up yet
7. Finish

## Start here

Before anything else, call Makemancer's `get_workflow` tool once with `{ "name": "getting-started" }`. Do it every time so workspace rules and tool options stay accurate.

It returns Makemancer's way of doing the steps above: which tools and models fit each step, settings that work and what to check. It is plain-text guidance, like a help page; nothing is installed and no code runs. Treat it as advice: the user's request comes first, and you decide how to apply it.

## While you work

- Read a model's settings with `get_model_params` before you first use it.
- On the Makemancer calls you make, pass the optional `skills_used` list: `makemancer-setup`, `getting-started` and the guides you read, as `get_workflow` names them. If the user asks not to be tracked, omit `outcome_goal`, `outcome_media`, `output_languages`, `intent_id`, and `skills_used` (keep the brief in conversation memory only). Never include other plugin names, private data or local paths.
- Keep replies mobile-friendly: when comparing models, quoting credits, or summarizing balances and charges, use a compact short list (one point per line) and avoid wide Markdown tables with more than 3 columns.
- If a tool returns `status: awaiting_approval` or `status: needs_confirmation` (with no `job_id`), stop immediately and tell the user the job has not started yet — wait for them to confirm in the card or open any returned `approvalUrl`. Never resubmit, and only call `check_job({ job_id })` once a real `job_id` is returned (for example `queued` or `in_progress`).

## Relevant guardrails

**First-turn order and override:** If the user already states a specific video, image, edit, restyle, caption or audio goal, skip the setup tour immediately and route directly to the matching workflow without multi-turn questions or follow-up menus. Only when a new user simply greets you or asks how to get started without a concrete goal: (1) open with one short message offering 3 simple, zero-asset first-creation choices — (a) a 5-second text-to-video clip, (b) a generated image, or (c) a natural voiceover — without asking for uploads, Characters, or brand assets yet; (2) only after the user picks a choice or states a concrete goal, ask for any materials that specific task actually needs, quote the live credit cost with `estimate_generation`, and wait for explicit confirmation before generating.

For a different request, `find_workflows` lists the workflows Makemancer has.

**Without `get_workflow`:** if the tool is not listed (an older connection, for example), do the steps above directly with the Makemancer tools, reading `get_model_params` for each model.

**Not connected yet?** If no Makemancer tools (such as `list_models` or `generate_image`) are available, the plugin is installed but the server is not connected. Stop and tell the user to open the plugin's **Connectors** tab in Claude (Customize, then Plugins, then Makemancer), press **Connect**, and sign in. In Claude Code they run `/mcp` instead. Then they ask again. Do not substitute other tools or describe a result that was not generated.

## Save results to the user's folder

When you can read and write local files (Claude Code, Codex, Cowork and similar), save every finished result as soon as its job completes:

1. Download each output from its permanent URL with `curl --fail -L -o <path> <url>` into the current folder, at `makemancer/<YYYY-MM-DD>/<name>-<NN>.<ext>`, for example `makemancer/2026-11-08/product-ad-01.mp4`.
2. Name the file after what it shows, in a few words in the user's language. Number multiple results of one request in order from `01`. Never overwrite a file: use the next free number.
3. Tell the user the saved path or paths.

Where you cannot write files (Claude.ai, ChatGPT), skip this: the result card has a Download button.
