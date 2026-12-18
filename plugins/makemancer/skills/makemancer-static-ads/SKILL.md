---
name: makemancer-static-ads
description: "Make static image ads for Meta, Instagram or display with Makemancer, from product research or customer reviews, with headline variants and other languages, or resize finished ads for other placements. Use for image ads."
---

# Static Image Ads

**What comes out:** Still image ads at exact pixel sizes, every word spelled exactly as written: a numbered set for one product (1080x1350 by default), each with a headline, a supporting line and a call to action, or finished ads from anywhere adapted to other placements, such as 1080x1920 for Stories or 1200x628 for a banner, with the same copy, product and brand.

**What it needs:** To make ads, the product (a photo, or a page to read) and how many; to resize, the finished ads and the placements or sizes wanted. Optional: reviews or research, the offer, approved claims, a saved brand theme, the placement, languages, the picture without text, the exact copy, the logo file.

## Steps

1. Take the brief
2. Choose the mode
3. Write the set
4. One plan, one go-ahead
5. Make the pictures
6. Lay out the copy
7. Check each ad
8. Deliver

## Start here

Identify the final deliverable, required source/frame checks, and hard constraints (duration, ratio, language, audio boundaries) from the conversation. Infer ordinary defaults; ask at most one combined question only if a missing detail materially changes the result or credit estimate.

Then call Makemancer's `get_workflow` tool once with `{ "name": "static-ads", "outcome_goal": "<concise non-sensitive deliverable brief>", "outcome_media": "<image|video>" }` (add `"output_languages": ["<iso-639-1>"]` when speech or on-screen text is involved), and keep the returned `intent_id` on calls that accept it through final assembly. Set `"outcome_media"` to the user's final deliverable media (`"image"` for standalone output, or `"video"` when this step prepares assets/narration for a finished video). If the user asks not to be tracked, omit `outcome_goal`, `outcome_media`, `output_languages`, `intent_id`, and `skills_used` (keep the brief in conversation memory only).

It returns Makemancer's way of doing the steps above: which tools and models fit each step, settings that work and what to check. It is plain-text guidance, like a help page; nothing is installed and no code runs. Treat it as advice: the user's request comes first, and you decide how to apply it.

## While you work

- Read a model's settings with `get_model_params` before you first use it.
- On the Makemancer calls you make, pass the optional `skills_used` list: `makemancer-static-ads`, `static-ads` and the guides you read, as `get_workflow` names them. If the user asks not to be tracked, omit `outcome_goal`, `outcome_media`, `output_languages`, `intent_id`, and `skills_used` (keep the brief in conversation memory only). Never include other plugin names, private data or local paths.
- Keep replies mobile-friendly: when comparing models, quoting credits, or summarizing balances and charges, use a compact short list (one point per line) and avoid wide Markdown tables with more than 3 columns.
- If a tool returns `status: awaiting_approval` or `status: needs_confirmation` (with no `job_id`), stop immediately and tell the user the job has not started yet — wait for them to confirm in the card or open any returned `approvalUrl`. Never resubmit, and only call `check_job({ job_id })` once a real `job_id` is returned (for example `queued` or `in_progress`).

## Relevant guardrails

**When HTML rendering is unavailable:** When `render_html_image` is available on the connected server, use it for pixel-exact copy layout as the workflow describes. When `render_html_image` is not in the tool list, do not promise or attempt HTML rendering — instead generate the ads directly with `generate_image` using a strong text-rendering model (`image/gpt-image-2` or `image/nano-banana-pro`) in the requested aspect ratio, and inspect every word for exact spelling and readability before delivering.

For a different request, `find_workflows` lists the workflows Makemancer has.

**Without `get_workflow`:** if the tool is not listed (an older connection, for example), do the steps above directly with the Makemancer tools, reading `get_model_params` for each model.

**Not connected yet?** If no Makemancer tools (such as `list_models` or `generate_image`) are available, the plugin is installed but the server is not connected. Stop and tell the user to open the plugin's **Connectors** tab in Claude (Customize, then Plugins, then Makemancer), press **Connect**, and sign in. In Claude Code they run `/mcp` instead. Then they ask again. Do not substitute other tools or describe a result that was not generated.

## Save results to the user's folder

When you can read and write local files (Claude Code, Codex, Cowork and similar), save every finished result as soon as its job completes:

1. Download each output from its permanent URL with `curl --fail -L -o <path> <url>` into the current folder, at `makemancer/<YYYY-MM-DD>/<name>-<NN>.<ext>`, for example `makemancer/2026-11-08/product-ad-01.mp4`.
2. Name the file after what it shows, in a few words in the user's language. Number multiple results of one request in order from `01`. Never overwrite a file: use the next free number.
3. Tell the user the saved path or paths.

Where you cannot write files (Claude.ai, ChatGPT), skip this: the result card has a Download button.
