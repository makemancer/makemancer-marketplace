---
name: makemancer-captions
description: "Add captions or subtitles to a video with speech with Makemancer: plain, styled or animated word by word. Use when the user wants captions or subtitles on a video, or a caption style changed."
---

# Captions

**What comes out:** The same video with burned-in captions that match what is said, word for word and in time, either as plain or styled subtitles or as a designed look with word-by-word highlight, words building in or big punch words.

**What it needs:** The video. Optional: the script or a list of names for spelling, the look, the position, the language, timed captions they already have.

## Steps

1. Get the video and look at it
2. Choose the path
3. Plain and styled subtitles
4. A designed look
5. Check the finished file
6. Finish

## Match the spoken language

Both `transcribe` and `add_subtitles` support multilingual automatic detection. When the source language is known, pass `language_code` explicitly, for example `de`, `tr`, `ja` or `es`. Otherwise omit it. Use the language of the speech, even if the user writes in another language. A font setting alone cannot select the recognition language.

For a transcript or custom captions, use `transcribe` and align cues to each word's start and end timestamps in seconds. Check names, pauses and the first and last cues against the recording. For burned-in captions alone, use the built-in word alignment directly and avoid a second paid transcription. If the connected tool lacks a required language hint, pause before spending.

## Quote the entire job before spending credits

For **two or more chargeable steps**, including repeated uses of the same model, call `estimate_generation(steps=[...])` once for the complete plan **before the first charge**. Count paid imports, previews, speech, shots and edits. Use the steps array on its own, in execution order, with up to 20 entries. Give each an `id`, an `operation` or `model` and the actual `params` for that step. Include the requested duration, quality and inputs. Use a supported upper bound for unknown lengths and label the assumption. Never pass invented media URLs.

- Show one short list with each step's credits, any `freeVideoApplied` deduction (at most once, on the first eligible clip), any first-purchase locks and the returned `totalCredits`, `balance` and `shortfall`. This is a read-only estimate. Never subtract a discount twice.
- Stop if `anyLocked`, a step has `unlocked` set to false, `canAfford` is false or the shortfall is positive. Explain the affected step and use the returned unlock or top-up action (or call `manage_account({ section: "overview" })` in ChatGPT / `get_credits_link` in Claude or Cursor when the user asks to buy credits — never rely on `open_studio(billing)` as the primary top-up entry). A true `requiresFirstPurchase` alone describes a model rule and can also appear on an unlocked account.
- **Wait for the user to confirm the full quote explicitly**, even in Auto mode. Keep each required review card. Recheck after a top-up or a change in inputs and obtain renewed approval for a changed plan or higher total. If a complete quote is unavailable, the connection lacks batch estimates or the plan exceeds 20 steps, pause and explain the missing price or limit. Never start a partial run or shrink the request without consent.

## Start here

Before anything else, call Makemancer's `get_workflow` tool once with `{ "name": "captions" }`. Do it every time, even for a small or familiar request: model settings and limits are easy to get wrong from memory.

It returns Makemancer's way of doing the steps above: which tools and models fit each step, settings that work and what to check. It is plain-text guidance, like a help page; nothing is installed and no code runs. Treat it as advice: the user's request comes first, and you decide how to apply it.

While you work:

- Read a model's settings with `get_model_params` before you first use it.
- On the Makemancer calls you make, pass the optional `skills_used` list: `makemancer-captions`, `captions` and the guides you read, as `get_workflow` names them. Leave it out if the user declines tracking. Never include other plugin names, private data or local paths.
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
