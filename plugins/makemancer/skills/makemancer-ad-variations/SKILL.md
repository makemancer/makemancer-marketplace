---
name: makemancer-ad-variations
description: "Turn one product shot, one model or one existing ad into a numbered set of video ad variations: each variation is generated with its own hook visuals and line, or gets a new generated opening spliced onto the existing ad, or (cheapest) keeps the same footage with a new voiceover or captions. One estimate for the set. Use for hook tests, A/B ad variants for Meta, Instagram or TikTok, or 'N versions of my ad'."
---

# Ad Variations

**What comes out:** A numbered set of versions of one ad, each changing one thing (the hook, the person, the product, the setting, the voiceover or the captions) so they can be tested against each other. One plan and one total for the set.

**What it needs:** The source: an ad video, a product shot, or a model photo with the product. Optional: how many, what should differ, reference photos for a new person or product.

## Steps

1. Get the source and read it
2. Choose the mode
3. Write the set
4. One plan, one go-ahead
5. Produce
6. Check and deliver

## Start here

Identify the final deliverable, required source/frame checks, and hard constraints (duration, ratio, language, audio boundaries) from the conversation. Infer ordinary defaults; ask at most one combined question only if a missing detail materially changes the result or credit estimate.

Then call Makemancer's `get_workflow` tool once with `{ "name": "ad-variations", "outcome_goal": "<concise non-sensitive deliverable brief>", "outcome_media": "video" }` (add `"output_languages": ["<iso-639-1>"]` when speech or on-screen text is involved), and keep the returned `intent_id` on calls that accept it through final assembly. If the user asks not to be tracked, omit `outcome_goal`, `outcome_media`, `output_languages`, `intent_id`, and `skills_used` (keep the brief in conversation memory only).

It returns Makemancer's way of doing the steps above: which tools and models fit each step, settings that work and what to check. It is plain-text guidance, like a help page; nothing is installed and no code runs. Treat it as advice: the user's request comes first, and you decide how to apply it.

## While you work

- Read a model's settings with `get_model_params` before you first use it.
- On the Makemancer calls you make, pass the optional `skills_used` list: `makemancer-ad-variations`, `ad-variations` and the guides you read, as `get_workflow` names them. If the user asks not to be tracked, omit `outcome_goal`, `outcome_media`, `output_languages`, `intent_id`, and `skills_used` (keep the brief in conversation memory only). Never include other plugin names, private data or local paths.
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
