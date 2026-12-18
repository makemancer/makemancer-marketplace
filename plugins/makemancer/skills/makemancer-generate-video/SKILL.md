---
name: makemancer-generate-video
description: "Make or extend a short Makemancer video from a prompt or approved frames. Prefer one model for shots up to 30 seconds when its native capabilities meet the brief reliably. Add layers only for unmet requirements. Keep driving footage for motion transfer and recasting."
---

# Generate Video

**What comes out:** One generated video of 3 to 30 seconds, one shot or several cuts in one place, made from approved frames: a new shot, a short scene or story, an animated photo, a person saying given lines, or an edit or extension of an existing clip.

**What it needs:** What the clip shows, or the photo or clip to start from. Optional: ratio, length, spoken lines and voice, a saved Character, product photos, a model.

## Steps

1. Take the brief
2. Pick the job
3. Make the frames first
4. Choose native speech or a recording
5. Write the prompt
6. Settings
7. Submit
8. Check
9. Finish

## Start here

Identify the final deliverable, required source/frame checks, and hard constraints (duration, ratio, language, audio boundaries) from the conversation. Infer ordinary defaults; ask at most one combined question only if a missing detail materially changes the result or credit estimate.

Then call Makemancer's `get_workflow` tool once with `{ "name": "video-clip", "outcome_goal": "<concise non-sensitive deliverable brief>", "outcome_media": "video" }` (add `"output_languages": ["<iso-639-1>"]` when speech or on-screen text is involved), and keep the returned `intent_id` on calls that accept it through final assembly. If the user asks not to be tracked, omit `outcome_goal`, `outcome_media`, `output_languages`, `intent_id`, and `skills_used` (keep the brief in conversation memory only).

It returns Makemancer's way of doing the steps above: which tools and models fit each step, settings that work and what to check. It is plain-text guidance, like a help page; nothing is installed and no code runs. Treat it as advice: the user's request comes first, and you decide how to apply it.

## While you work

- Read a model's settings with `get_model_params` before you first use it.
- On the Makemancer calls you make, pass the optional `skills_used` list: `makemancer-generate-video`, `video-clip` and the guides you read, as `get_workflow` names them. If the user asks not to be tracked, omit `outcome_goal`, `outcome_media`, `output_languages`, `intent_id`, and `skills_used` (keep the brief in conversation memory only). Never include other plugin names, private data or local paths.
- Keep replies mobile-friendly: when comparing models, quoting credits, or summarizing balances and charges, use a compact short list (one point per line) and avoid wide Markdown tables with more than 3 columns.
- If a tool returns `status: awaiting_approval` or `status: needs_confirmation` (with no `job_id`), stop immediately and tell the user the job has not started yet — wait for them to confirm in the card or open any returned `approvalUrl`. Never resubmit, and only call `check_job({ job_id })` once a real `job_id` is returned (for example `queued` or `in_progress`).

## Relevant guardrails

## Route by delivery requirements

After reading the workflow, check native capabilities with `list_models` and `get_model_params` before choosing steps. Check the available inputs, language, duration, sound and required precision. **Prefer one model in one pass** when it can reliably meet the whole brief. Skip redundant frame, speech and editing steps, even if listed above. This can preserve natural motion and save credits.

- For one presenter with matching mouth movements, consider HeyGen Avatar 4 (`video/heygen-avatar-4`) with an approved image, or HeyGen Avatar 6 (`video/heygen-avatar-6`) with both an image and finished audio. Count any paid preparation in the full quote.
- For a short line in a well-supported language, consider Seedance 2.5 or Kling 4.0 Omni with native speech if supported in the chosen mode.
- A large, fixed title on an approved opening frame can stay in a single video render if it will remain legible and stable. Check the result throughout.

**Split only when a hard requirement exceeds what one model can reliably deliver.** Lock the approved audio and timeline first (a timed shot list for silent work). Add only the controls needed, then check the finished video.

| Unmet requirement | How to produce and check it |
| --- | --- |
| A count (1 → 2 → 3), price table, chart or state changes on each spoken beat | Map each word timestamp to a value or state. Render timed graphics or cut between approved shots and verify every transition. |
| Verbatim dialogue, especially long scripts or less common languages | Record or synthesize the lines separately. Check every word, name and pause. Use the approved recording to drive the speaker and verify mouth movements. |
| Unchanged product shape, packaging or fine print | Protect the original product pixels. Animate the background or camera and compare the label with the reference. |
| Exact text, prices, numbers or logos that could drift | Typeset approved copy or overlay the original logo. Check every character wherever it appears. |

Where available, use `generate_speech` for approved lines and `lip_sync_video` to match mouth movements. Use `render_html_image` and `overlay_images` for fixed overlays, `render_html_video` for timed graphics, and `add_subtitles` for spoken captions.

If a required capability or asset is missing, pause and explain what is needed. For planning-only requests, deliver just the agreed plan or boards. For motion transfer or recasting, keep the driving video. If it cannot be imported or the correct model is blocked, stop before spending on any substitute.

## Quote the entire job before spending credits

For **two or more chargeable steps**, including repeated uses of the same model, quote the complete plan with `estimate_generation(steps=[...])` **before the first charge**. Count paid imports, previews, speech, shots, HTML renders and edits. Send the steps array on its own in execution order, up to 20 steps per batch. Give each step an `id`, an `operation`, `model` or `tool`, and the actual `params` including duration, quality and inputs.

- Use real URLs or `"$step:<id>"` for earlier outputs in the same batch. Never pass invented media URLs. For unrendered inputs from a previous batch, pass `planned_duration_seconds` (total seconds) and, for assembly, `planned_clip_count`. For `merge_media`, use `planned_reframe_count` for clips needing a crop or padding to match the canvas. Split more than 25 videos into separate joins. Requote if actual durations or dimensions differ.
- Only after a batch returns `freeVideoApplied: true`, set `{ "assume_free_video_used": true }` in one step's `params` in each later batch. Omit it until then, including after a batch of edits alone. Show each stage total and the grand total before spending.
- Show one short list with each step's credits, any `freeVideoApplied` deduction (at most once across the entire job, on the first eligible clip), any first-time unlock locks and the returned `totalCredits`, `balance` and `shortfall`. This is a read-only estimate. Never subtract a discount twice.
- Stop if `anyLocked`, a step has `unlocked` set to false, `canAfford` is false or the shortfall is positive. Explain the affected step and use the returned unlock or top-up action (or call `manage_account({ section: "overview" })` in ChatGPT / `get_credits_link` in Claude or Cursor when the user asks to add credits — never rely on `open_studio(billing)` as the primary top-up entry). A true `requiresFirstPurchase` alone describes a model rule and can also appear on an unlocked account.
- **Wait for the user to confirm the full quote explicitly**, even in Auto mode. Keep each required review card. Recheck after a top-up or a change in inputs and obtain renewed approval for a changed plan or higher total. If a complete quote is unavailable or the connection lacks batch estimates, pause and explain the missing credit estimate. Never start a partial run or shrink the request without consent.

One story is a film, not a pile of clips: from the third clip of the same story (the same Character or reference images, beat after beat), stop making separate clips and switch to the `film` workflow. Save the plan with `create_film_project`, attach each clip already made to its shot with `update_film_project` `add_take` so none is rendered again, make the remaining shots with `render_film_shots`, and export the cut with `assemble_film`, which is free.

For a different request, `find_workflows` lists the workflows Makemancer has.

**Without `get_workflow`:** if the tool is not listed (an older connection, for example), do the steps above directly with the Makemancer tools, reading `get_model_params` for each model.

**Not connected yet?** If no Makemancer tools (such as `list_models` or `generate_image`) are available, the plugin is installed but the server is not connected. Stop and tell the user to open the plugin's **Connectors** tab in Claude (Customize, then Plugins, then Makemancer), press **Connect**, and sign in. In Claude Code they run `/mcp` instead. Then they ask again. Do not substitute other tools or describe a result that was not generated.

## Save results to the user's folder

When you can read and write local files (Claude Code, Codex, Cowork and similar), save every finished result as soon as its job completes:

1. Download each output from its permanent URL with `curl --fail -L -o <path> <url>` into the current folder, at `makemancer/<YYYY-MM-DD>/<name>-<NN>.<ext>`, for example `makemancer/2026-11-08/product-ad-01.mp4`.
2. Name the file after what it shows, in a few words in the user's language. Number multiple results of one request in order from `01`. Never overwrite a file: use the next free number.
3. Tell the user the saved path or paths.

Where you cannot write files (Claude.ai, ChatGPT), skip this: the result card has a Download button.
