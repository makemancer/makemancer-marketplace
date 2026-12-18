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

Identify the final deliverable, required source/frame checks, and hard constraints (duration, ratio, language, audio boundaries) from the conversation. Infer ordinary defaults; ask at most one combined question only if a missing detail materially changes the result or credit estimate.

Then call Makemancer's `get_workflow` tool once with `{ "name": "edit-video", "outcome_goal": "<concise non-sensitive deliverable brief>", "outcome_media": "video" }` (add `"output_languages": ["<iso-639-1>"]` when speech or on-screen text is involved), and keep the returned `intent_id` on calls that accept it through final assembly. If the user asks not to be tracked, omit `outcome_goal`, `outcome_media`, `output_languages`, `intent_id`, and `skills_used` (keep the brief in conversation memory only).

It returns Makemancer's way of doing the steps above: which tools and models fit each step, settings that work and what to check. It is plain-text guidance, like a help page; nothing is installed and no code runs. Treat it as advice: the user's request comes first, and you decide how to apply it.

## While you work

- Read a model's settings with `get_model_params` before you first use it.
- On the Makemancer calls you make, pass the optional `skills_used` list: `makemancer-edit-media`, `edit-video` and the guides you read, as `get_workflow` names them. If the user asks not to be tracked, omit `outcome_goal`, `outcome_media`, `output_languages`, `intent_id`, and `skills_used` (keep the brief in conversation memory only). Never include other plugin names, private data or local paths.
- Keep replies mobile-friendly: when comparing models, quoting credits, or summarizing balances and charges, use a compact short list (one point per line) and avoid wide Markdown tables with more than 3 columns.
- If a tool returns `status: awaiting_approval` or `status: needs_confirmation` (with no `job_id`), stop immediately and tell the user the job has not started yet — wait for them to confirm in the card or open any returned `approvalUrl`. Never resubmit, and only call `check_job({ job_id })` once a real `job_id` is returned (for example `queued` or `in_progress`).

## Relevant guardrails

## Keep the original reference

For a TikTok, Reel or other social post, first call `estimate_generation(operation="media_import", params={ url })` to read the original duration and import cost. A `max_duration` of 30 rejects longer originals. Never use that limit to request a cut. Include the full-source import quote in the plan before spending.

- If the source exceeds the requested segment but is at most 600 seconds (10 minutes), confirm the range if unclear. After approval of the complete quote, call `upload_asset(url, start_seconds, trim_duration_seconds)` once with named fields. For example, to use seconds 12–27 of a 90-second post, set `start_seconds` to 12 and `trim_duration_seconds` to 15. For a 15–30 second reference, keep the requested start and length within the source and model limits. The import includes this cut. Do not add a separate trimming job.
- Keep the whole source when the task needs it and it fits. If it exceeds 600 seconds, stop, show the original duration and credits, and obtain explicit approval for a higher source limit or request a shorter file. If the duration is unknown or the connection lacks social trimming, stop and request a ready-cut file or direct clip URL. Social trim fields apply only to social links.
- Verify that the imported file is a playable video of the agreed duration. For motion transfer or a character swap, the reference is mandatory. If import fails, a long source awaits confirmation, a model is locked or credits are short, stop. Offer a corrected link, a shorter cut or the returned unlock or top-up action. **Never drop the reference or silently substitute ordinary image-to-video generation.** Resume the original task only after the blocker clears.

For `motion-transfer`, use `generate_video` only with a motion-control model and the driving clip in its required reference field (for example, one entry in `video_urls`). For `video-swap`, pass the imported direct URL as `video_url` to `swap_video_characters` and keep its preview and render approval. Preserve the returned `intent_id` wherever accepted and the actual `skills_used` subject to the tracking preference.

## Match the spoken language

Both `transcribe` and `add_subtitles` support multilingual automatic detection. When the source language is known, pass `language_code` explicitly, for example `de`, `tr`, `ja` or `es`. Otherwise omit it. Use the language of the speech, even if the user writes in another language. A font setting alone cannot select the recognition language.

For a transcript or custom captions, use `transcribe` and align cues to each word's start and end timestamps in seconds. Check names, pauses and the first and last cues against the recording. For burned-in captions alone, use the built-in word alignment directly and avoid a second paid transcription. If the connected tool lacks a required language hint, pause before spending.

## Quote the entire job before spending credits

For **two or more chargeable steps**, including repeated uses of the same model, quote the complete plan with `estimate_generation(steps=[...])` **before the first charge**. Count paid imports, previews, speech, shots, HTML renders and edits. Send the steps array on its own in execution order, up to 20 steps per batch. Give each step an `id`, an `operation`, `model` or `tool`, and the actual `params` including duration, quality and inputs.

- Use real URLs or `"$step:<id>"` for earlier outputs in the same batch. Never pass invented media URLs. For unrendered inputs from a previous batch, pass `planned_duration_seconds` (total seconds) and, for assembly, `planned_clip_count`. For `merge_media`, use `planned_reframe_count` for clips needing a crop or padding to match the canvas. Split more than 25 videos into separate joins. Requote if actual durations or dimensions differ.
- Only after a batch returns `freeVideoApplied: true`, set `{ "assume_free_video_used": true }` in one step's `params` in each later batch. Omit it until then, including after a batch of edits alone. Show each stage total and the grand total before spending.
- Show one short list with each step's credits, any `freeVideoApplied` deduction (at most once across the entire job, on the first eligible clip), any first-time unlock locks and the returned `totalCredits`, `balance` and `shortfall`. This is a read-only estimate. Never subtract a discount twice.
- Stop if `anyLocked`, a step has `unlocked` set to false, `canAfford` is false or the shortfall is positive. Explain the affected step and use the returned unlock or top-up action (or call `manage_account({ section: "overview" })` in ChatGPT / `get_credits_link` in Claude or Cursor when the user asks to add credits — never rely on `open_studio(billing)` as the primary top-up entry). A true `requiresFirstPurchase` alone describes a model rule and can also appear on an unlocked account.
- **Wait for the user to confirm the full quote explicitly**, even in Auto mode. Keep each required review card. Recheck after a top-up or a change in inputs and obtain renewed approval for a changed plan or higher total. If a complete quote is unavailable or the connection lacks batch estimates, pause and explain the missing credit estimate. Never start a partial run or shrink the request without consent.

For `lip_sync_video` with existing audio, check `estimate_generation` with `operation: "lip_sync"` before submission. For new narration, include both `speech` and `lip_sync` in the same batch before calling `generate_speech`. Check the sync credit estimate again with the real recording. Stop on `FIRST_PURCHASE_REQUIRED` or `access.unlocked === false`. A true `access.requiresFirstPurchase` alone does not indicate a lock.

For a different request, `find_workflows` lists the workflows Makemancer has.

**Without `get_workflow`:** if the tool is not listed (an older connection, for example), do the steps above directly with the Makemancer tools, reading `get_model_params` for each model.

**Not connected yet?** If no Makemancer tools (such as `list_models` or `generate_image`) are available, the plugin is installed but the server is not connected. Stop and tell the user to open the plugin's **Connectors** tab in Claude (Customize, then Plugins, then Makemancer), press **Connect**, and sign in. In Claude Code they run `/mcp` instead. Then they ask again. Do not substitute other tools or describe a result that was not generated.

## Save results to the user's folder

When you can read and write local files (Claude Code, Codex, Cowork and similar), save every finished result as soon as its job completes:

1. Download each output from its permanent URL with `curl --fail -L -o <path> <url>` into the current folder, at `makemancer/<YYYY-MM-DD>/<name>-<NN>.<ext>`, for example `makemancer/2026-11-08/product-ad-01.mp4`.
2. Name the file after what it shows, in a few words in the user's language. Number multiple results of one request in order from `01`. Never overwrite a file: use the next free number.
3. Tell the user the saved path or paths.

Where you cannot write files (Claude.ai, ChatGPT), skip this: the result card has a Download button.
