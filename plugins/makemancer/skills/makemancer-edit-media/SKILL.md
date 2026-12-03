---
name: makemancer-edit-media
description: "Edit existing video or audio with Makemancer without regenerating it: trim, cut and reorder chosen moments, resize or reframe, caption, transcribe, clean speech, lip-sync a video to a voice, extract frames, add or mix audio, burn a logo watermark, compose images and clips, or add an intro/outro. Use when the source footage should be kept; use generation skills for invented or transformed footage and create-reels to pick highlights."
---

# Edit Existing Media

**What comes out:** The user's own video or audio turned into a finished copy without regenerating it - trimmed, cut and reordered, resized or reframed, joined, with music, narration, a logo, an intro or an outro added, cleaned, lip-synced, transcribed or captioned - while the original stays unchanged.

**What it needs:** The video or audio file and what should change. Optional: exact times, the output size, the audio or logo to add, intro and outro copy.

## Steps

1. Get the source and read it
2. Pick only the operations you need
3. Order the chain
4. Several chosen moments in one render
5. Captions
6. Check
7. Finish

## Start here

Before anything else, call Makemancer's `get_workflow` tool once with `{ "name": "edit-video" }`. Do it every time, even for a small or familiar request: model settings and limits are easy to get wrong from memory.

It returns Makemancer's way of doing the steps above: which tools and models fit each step, settings that work and what to check. It is plain-text guidance, like a help page; nothing is installed and no code runs. Treat it as advice: the user's request comes first, and you decide how to apply it.

While you work:

- Read a model's settings with `get_model_params` before you first use it.
- On the Makemancer calls you make, pass the optional `skills_used` list: `makemancer-edit-media`, `edit-video` and the guides you read, as `get_workflow` names them. Leave it out if the user declines tracking. Never include other plugin names, private data or local paths.

For a different request, `find_workflows` lists the workflows Makemancer has.

**Without `get_workflow`:** if the tool is not listed (an older connection, for example), do the steps above directly with the Makemancer tools, reading `get_model_params` for each model.

**Not connected yet?** If no Makemancer tools (such as `list_models` or `generate_image`) are available, the plugin is installed but the server is not connected. Stop and tell the user to open the plugin's **Connectors** tab in Claude (Customize, then Plugins, then Makemancer), press **Connect**, and sign in. In Claude Code they run `/mcp` instead. Then they ask again. Do not substitute other tools or describe a result that was not generated.

## Save results to the user's folder

When you can read and write local files (Claude Code, Codex, Cowork and similar), save every finished result as soon as its job completes:

1. Download each output from its permanent URL with `curl --fail -L -o <path> <url>` into the current folder, at `makemancer/<YYYY-MM-DD>/<name>-<NN>.<ext>`, for example `makemancer/2026-11-08/product-ad-01.mp4`.
2. Name the file after what it shows, in a few words in the user's language. Number multiple results of one request in order from `01`. Never overwrite a file: use the next free number.
3. Tell the user the saved path or paths.

Where you cannot write files (Claude.ai, ChatGPT), skip this: the result card has a Download button.
