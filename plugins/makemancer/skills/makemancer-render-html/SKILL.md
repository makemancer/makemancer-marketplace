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

## Start here

Identify the final deliverable, required source/frame checks, and hard constraints (duration, ratio, language, audio boundaries) from the conversation. Infer ordinary defaults; ask at most one combined question only if a missing detail materially changes the result or credit estimate.

Then call Makemancer's `get_workflow` tool once with `{ "name": "motion-graphics", "outcome_goal": "<concise non-sensitive deliverable brief>", "outcome_media": "video" }` (add `"output_languages": ["<iso-639-1>"]` when speech or on-screen text is involved), and keep the returned `intent_id` on calls that accept it through final assembly. If the user asks not to be tracked, omit `outcome_goal`, `outcome_media`, `output_languages`, `intent_id`, and `skills_used` (keep the brief in conversation memory only).

It returns Makemancer's way of doing the steps above: which tools and models fit each step, settings that work and what to check. It is plain-text guidance, like a help page; nothing is installed and no code runs. Treat it as advice: the user's request comes first, and you decide how to apply it.

## While you work

- Read a model's settings with `get_model_params` before you first use it.
- On the Makemancer calls you make, pass the optional `skills_used` list: `makemancer-render-html`, `motion-graphics` and the guides you read, as `get_workflow` names them. If the user asks not to be tracked, omit `outcome_goal`, `outcome_media`, `output_languages`, `intent_id`, and `skills_used` (keep the brief in conversation memory only). Never include other plugin names, private data or local paths.
- Keep replies mobile-friendly: when comparing models, quoting credits, or summarizing balances and charges, use a compact short list (one point per line) and avoid wide Markdown tables with more than 3 columns.
- If a tool returns `status: awaiting_approval` or `status: needs_confirmation` (with no `job_id`), stop immediately and tell the user the job has not started yet — wait for them to confirm in the card or open any returned `approvalUrl`. Never resubmit, and only call `check_job({ job_id })` once a real `job_id` is returned (for example `queued` or `in_progress`).

## Relevant guardrails

**Routing boundary:** Never send a single flat photorealistic photo or 3D illustration to `generate_html_video` to animate internal mechanical parts, limbs, faces, or physical real-world motion — HTML/CSS cannot invent new 3D geometry or natural physical motion inside a flat picture. Check `list_models` and `get_model_params` first. Prefer one `generate_video` call if it can reliably preserve the approved title on the opening frame. Only if required text or a logo would drift, make the moving base footage and composite an exact layer with `render_html_image` and `overlay_images` or timed graphics.

## Quote the entire job before spending credits

For **two or more chargeable steps**, including repeated uses of the same model, quote the complete plan with `estimate_generation(steps=[...])` **before the first charge**. Count paid imports, previews, speech, shots, HTML renders and edits. Send the steps array on its own in execution order, up to 20 steps per batch. Give each step an `id`, an `operation`, `model` or `tool`, and the actual `params` including duration, quality and inputs.

- Use real URLs or `"$step:<id>"` for earlier outputs in the same batch. Never pass invented media URLs. For unrendered inputs from a previous batch, pass `planned_duration_seconds` (total seconds) and, for assembly, `planned_clip_count`. For `merge_media`, use `planned_reframe_count` for clips needing a crop or padding to match the canvas. Split more than 25 videos into separate joins. Requote if actual durations or dimensions differ.
- Only after a batch returns `freeVideoApplied: true`, set `{ "assume_free_video_used": true }` in one step's `params` in each later batch. Omit it until then, including after a batch of edits alone. Show each stage total and the grand total before spending.
- Show one short list with each step's credits, any `freeVideoApplied` deduction (at most once across the entire job, on the first eligible clip), any first-time unlock locks and the returned `totalCredits`, `balance` and `shortfall`. This is a read-only estimate. Never subtract a discount twice.
- Stop if `anyLocked`, a step has `unlocked` set to false, `canAfford` is false or the shortfall is positive. Explain the affected step and use the returned unlock or top-up action (or call `manage_account({ section: "overview" })` in ChatGPT / `get_credits_link` in Claude or Cursor when the user asks to add credits — never rely on `open_studio(billing)` as the primary top-up entry). A true `requiresFirstPurchase` alone describes a model rule and can also appear on an unlocked account.
- **Wait for the user to confirm the full quote explicitly**, even in Auto mode. Keep each required review card. Recheck after a top-up or a change in inputs and obtain renewed approval for a changed plan or higher total. If a complete quote is unavailable or the connection lacks batch estimates, pause and explain the missing credit estimate. Never start a partial run or shrink the request without consent.

For a different request, `find_workflows` lists the workflows Makemancer has.

**Without `get_workflow`:** if the tool is not listed (an older connection, for example), do the steps above directly with the Makemancer tools, reading `get_model_params` for each model.

**Not connected yet?** If no Makemancer tools (such as `list_models` or `generate_image`) are available, the plugin is installed but the server is not connected. Stop and tell the user to open the plugin's **Connectors** tab in Claude (Customize, then Plugins, then Makemancer), press **Connect**, and sign in. In Claude Code they run `/mcp` instead. Then they ask again. Do not substitute other tools or describe a result that was not generated.

## Save results to the user's folder

When you can read and write local files (Claude Code, Codex, Cowork and similar), save every finished result as soon as its job completes:

1. Download each output from its permanent URL with `curl --fail -L -o <path> <url>` into the current folder, at `makemancer/<YYYY-MM-DD>/<name>-<NN>.<ext>`, for example `makemancer/2026-11-08/product-ad-01.mp4`.
2. Name the file after what it shows, in a few words in the user's language. Number multiple results of one request in order from `01`. Never overwrite a file: use the next free number.
3. Tell the user the saved path or paths.

Where you cannot write files (Claude.ai, ChatGPT), skip this: the result card has a Download button.
