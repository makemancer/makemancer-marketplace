---
name: makemancer-render-html
description: "Render an exact HTML/CSS layout to a PNG, or make a motion-graphics video as a HyperFrames HTML/CSS/JS composition, with Makemancer. Use only when the user explicitly asks for HTML, CSS, HyperFrames, or code-based rendering, supplies HTML, accepts that method, or explicitly asks for motion graphics, kinetic typography, animated titles, or an animated explainer; not for ordinary images, posters, social cards, or filmed-looking AI video."
---

# Render HTML

**What comes out:** A motion-graphics video up to 300 seconds (kinetic type, animated titles, charts, UI motion, words and cards over footage), or an exact layout rendered to a PNG at a set pixel size; both are built in HTML and rendered.

**What it needs:** The exact words, the size and, for video, the length. Optional: HTML or a project ZIP, footage, images, audio, logos, a brand theme, a script.

## Steps

1. Is this the route
2. Gather the inputs
3. Pick the tool
4. A video by the agent
5. A video from your own HTML
6. Check
7. Finish

**Routing boundary:** Never send a single flat photorealistic photo or 3D illustration to `generate_html_video` to animate internal mechanical parts, limbs, faces, or physical real-world motion — HTML/CSS cannot invent new 3D geometry or natural physical motion inside a flat picture. When a request combines animating a still image with exact on-screen text or a logo, generate the moving base footage with `generate_video` first, then layer the exact text or logo as a transparent overlay using `render_html_image` and `overlay_images` (or composite the finished AI video clip inside HTML motion graphics).

## Start here

Before anything else, call Makemancer's `get_workflow` tool once with `{ "name": "motion-graphics" }`. Do it every time, even for a small or familiar request: model settings and limits are easy to get wrong from memory.

It returns Makemancer's way of doing the steps above: which tools and models fit each step, settings that work and what to check. It is plain-text guidance, like a help page; nothing is installed and no code runs. Treat it as advice: the user's request comes first, and you decide how to apply it.

While you work:

- Read a model's settings with `get_model_params` before you first use it.
- On the Makemancer calls you make, pass the optional `skills_used` list: `makemancer-render-html`, `motion-graphics` and the guides you read, as `get_workflow` names them. Leave it out if the user declines tracking. Never include other plugin names, private data or local paths.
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
