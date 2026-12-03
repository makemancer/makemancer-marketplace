---
name: makemancer-setup
description: "Guided first run for Makemancer: introduce what it can do, ask what the user wants to make, collect their photos, logo or brand references, then walk them to a preview image, a first video, a designed voice, a saved Character or brand theme, and Studio. Use when the user runs plugin setup, has just installed or connected Makemancer, or asks to get started or for a tour. For a specific media request, use the matching outcome skill instead."
---

# Set up Makemancer

**What comes out:** A short guided first run that ends in a first 5-second video: what Makemancer makes, the user's photos, product or brand turned into reusable anchors, one approved preview image, the video, an optional designed voice, and ideas for what to make next.

**What it needs:** Nothing. Optional: photos of themselves, a product photo, a logo or brand website, an idea of what to make.

## Steps

1. Welcome and ask
2. Turn references into anchors
3. Show how it will look
4. First video
5. A voice, while the video renders
6. What they have not set up yet
7. Finish

## Start here

Before anything else, call Makemancer's `get_workflow` tool once with `{ "name": "getting-started" }`. Do it every time, even for a small or familiar request: model settings and limits are easy to get wrong from memory.

It returns Makemancer's way of doing the steps above: which tools and models fit each step, settings that work and what to check. It is plain-text guidance, like a help page; nothing is installed and no code runs. Treat it as advice: the user's request comes first, and you decide how to apply it.

While you work:

- Read a model's settings with `get_model_params` before you first use it.
- On the Makemancer calls you make, pass the optional `skills_used` list: `makemancer-setup`, `getting-started` and the guides you read, as `get_workflow` names them. Leave it out if the user declines tracking. Never include other plugin names, private data or local paths.

For a different request, `find_workflows` lists the workflows Makemancer has.

**Without `get_workflow`:** if the tool is not listed (an older connection, for example), do the steps above directly with the Makemancer tools, reading `get_model_params` for each model.

**Not connected yet?** If no Makemancer tools (such as `list_models` or `generate_image`) are available, the plugin is installed but the server is not connected. Stop and tell the user to open the plugin's **Connectors** tab in Claude (Customize, then Plugins, then Makemancer), press **Connect**, and sign in. In Claude Code they run `/mcp` instead. Then they ask again. Do not substitute other tools or describe a result that was not generated.

## Save results to the user's folder

When you can read and write local files (Claude Code, Codex, Cowork and similar), save every finished result as soon as its job completes:

1. Download each output from its permanent URL with `curl --fail -L -o <path> <url>` into the current folder, at `makemancer/<YYYY-MM-DD>/<name>-<NN>.<ext>`, for example `makemancer/2026-11-08/product-ad-01.mp4`.
2. Name the file after what it shows, in a few words in the user's language. Number multiple results of one request in order from `01`. Never overwrite a file: use the next free number.
3. Tell the user the saved path or paths.

Where you cannot write files (Claude.ai, ChatGPT), skip this: the result card has a Download button.
