---
name: makemancer-generate-video
description: "Generate, animate, extend, reframe, or transform a video of up to 30 seconds with Makemancer, from one shot to a short scene, story or ad with several cuts in one place, made from approved frames. Use for any video of 30 seconds or less, unless it is a UGC ad."
---

# Generate Video

**What comes out:** One generated video of 3 to 30 seconds, one shot or several cuts in one place, made from approved frames: a new shot, a short scene or story, an animated photo, a person saying given lines, or an edit or extension of an existing clip.

**What it needs:** What the clip shows, or the photo or clip to start from. Optional: ratio, length, spoken lines and voice, a saved Character, product photos, a model.

## Steps

1. Take the brief
2. Pick the job
3. Make the frames first
4. Make the speech first
5. Write the prompt
6. Settings
7. Submit
8. Check
9. Finish

One story is a film, not a pile of clips: from the third clip of the same story (the same Character or reference images, beat after beat), stop making separate clips and switch to the `film` workflow. Save the plan with `create_film_project`, attach each clip already made to its shot with `update_film_project` `add_take` so none is rendered again, make the remaining shots with `render_film_shots`, and export the cut with `assemble_film`, which is free.

## Start here

Before anything else, call Makemancer's `get_workflow` tool once with `{ "name": "video-clip" }`. Do it every time, even for a small or familiar request: model settings and limits are easy to get wrong from memory.

It returns Makemancer's way of doing the steps above: which tools and models fit each step, settings that work and what to check. It is plain-text guidance, like a help page; nothing is installed and no code runs. Treat it as advice: the user's request comes first, and you decide how to apply it.

While you work:

- Read a model's settings with `get_model_params` before you first use it.
- On the Makemancer calls you make, pass the optional `skills_used` list: `makemancer-generate-video`, `video-clip` and the guides you read, as `get_workflow` names them. Leave it out if the user declines tracking. Never include other plugin names, private data or local paths.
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
