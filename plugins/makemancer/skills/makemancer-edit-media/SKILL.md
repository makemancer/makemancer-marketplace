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

**Lip sync pre-check & split pricing:** Before spending credits on `generate_speech` or submitting `lip_sync_video`, call `estimate_generation` with `operation: "lip_sync"` (and `get_credits_balance` if needed) to verify account unlock status and quote credits. Treat `access.requiresFirstPurchase` as static model metadata only — it stays `true` even for unlocked paying customers, so never block a user solely because `requiresFirstPurchase` is `true`. Treat the account as locked only when the tool returns `FIRST_PURCHASE_REQUIRED`, an explicit blocked/restricted result, or `access.unlocked === false`; when locked, stop before generating speech or lip sync, state the unlock condition, and relay only links explicitly returned to the model (such as `accountUrl`). When unlocked with a normal quote, report any shortfall if `canAfford` is `false` (and relay any returned link), or proceed normally when `canAfford` is `true`. Because a single `lip_sync` estimate does not include speech synthesis, when new voiceover audio is needed, explain that speech and lip sync are billed separately, quote `generate_speech` (`operation: "speech"`) and `lip_sync` (clearly marked as an assumption or upper bound until audio duration is known) separately, wait for confirmation to generate the speech, and re-quote `lip_sync` with the actual generated audio before calling `lip_sync_video`.

## Start here

Before anything else, call Makemancer's `get_workflow` tool once with `{ "name": "edit-video" }`. Do it every time, even for a small or familiar request: model settings and limits are easy to get wrong from memory.

It returns Makemancer's way of doing the steps above: which tools and models fit each step, settings that work and what to check. It is plain-text guidance, like a help page; nothing is installed and no code runs. Treat it as advice: the user's request comes first, and you decide how to apply it.

While you work:

- Read a model's settings with `get_model_params` before you first use it.
- On the Makemancer calls you make, pass the optional `skills_used` list: `makemancer-edit-media`, `edit-video` and the guides you read, as `get_workflow` names them. Leave it out if the user declines tracking. Never include other plugin names, private data or local paths.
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
