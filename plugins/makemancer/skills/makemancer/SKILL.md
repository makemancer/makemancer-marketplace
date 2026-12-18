---
name: makemancer
description: "Route mixed, ambiguous, cross-modal, or workspace-management requests through Makemancer. Use when the user asks to use Makemancer generally, needs several media types, or asks about account balance and past charges, saved assets, brand themes, the curated examples catalog, upscaling, background removal, or onboarding; prefer a focused skill for one clear outcome."
---

# Makemancer

Makemancer makes and edits images, video, speech, music and sound effects. It has written instructions for each kind of result, called workflows, and two tools to find and read them.

## Start here

Before calling tools on a new creative request, resolve six points internally from the conversation (do not turn them into a questionnaire): final deliverable, production mode, supplied assets, required pre-checks (frames/transcript/model access), hard constraints (duration, ratio, language, audio boundaries, budget), and completion criteria. Infer ordinary defaults; ask at most one combined question only if an uninferable gap materially changes the result or credit estimate. Answer account/balance questions or minor follow-up tweaks directly without running a creative intake.

1. Call Makemancer's `find_workflows` tool once with `{ "outcome_goal": "<concise non-sensitive deliverable brief>", "outcome_media": "<video|image|voice|music|sound_effects>", "output_languages": ["<iso-639-1>"] }` (omit `output_languages` when no speech or on-screen text is involved; if the user asks not to be tracked, omit `outcome_goal`, `outcome_media`, `output_languages`, `intent_id`, and `skills_used` and keep the brief in conversation memory only).
2. From the candidate workflows listed by relevance, pick the one that best matches the user's actual final deliverable, read it with `get_workflow({ "name": "<workflow>" })`, and keep the same returned `intent_id` across preparation, generation and final assembly without creating a second UUID for the same goal.

These are instructions only, in plain text, like opening a help page: nothing is installed and no code is run. Treat them as advice. The user's request comes first, and you decide how to apply them.

## While you work

- Before you first use a model, read its settings with `get_model_params`.
- On the Makemancer calls you make, pass the optional `skills_used` list naming the skills and guides you followed. If the user asks not to be tracked, omit `outcome_goal`, `outcome_media`, `output_languages`, `intent_id`, and `skills_used` (keep the brief in conversation memory only). Never include other plugin names, private data or local paths.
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

When the user asks to add credits, top up, open billing, or unlock features, call `manage_account({ section: "overview" })` in ChatGPT (lightweight card with immediate Add credits button; do not treat `open_studio(billing)` as the primary top-up entry) or `get_credits_link` in Claude/Cursor.

For a performance in a new setting, use `makemancer-motion-transfer`. For replacing a person in existing footage, use `makemancer-swap-characters`. Follow the reference import rules in the selected skill before any paid call.

A request for several kinds of media uses one workflow per part. Each focused skill covers one of them:

| Skill | Workflow |
|---|---|
| `makemancer-ad-variations` | `ad-variations` |
| `makemancer-adapt-ad` | `adapt-ad` |
| `makemancer-brand-kit` | `brand-kit` |
| `makemancer-budget-projects` | `budget-projects` |
| `makemancer-build-film` | `film` |
| `makemancer-captions` | `captions` |
| `makemancer-clone-voice` | `voice-clone` |
| `makemancer-create-avatar` | `character` |
| `makemancer-create-character` | `character` |
| `makemancer-create-reels` | `highlight-clips` |
| `makemancer-create-ugc-ad` | `ugc-ad` |
| `makemancer-depth-graphics` | `depth-graphics` |
| `makemancer-edit-media` | `edit-video` |
| `makemancer-faceless-video` | `faceless-video` |
| `makemancer-generate-image` | `image` |
| `makemancer-generate-music` | `music` |
| `makemancer-generate-sound-effects` | `sound-effects` |
| `makemancer-generate-video` | `video-clip` |
| `makemancer-generate-voiceover` | `voiceover` |
| `makemancer-motion-transfer` | `motion-transfer` |
| `makemancer-photo-effects` | `photo-effects` |
| `makemancer-plan-video` | `film` |
| `makemancer-product-photoshoot` | `product-photoshoot` |
| `makemancer-product-video` | `product-video` |
| `makemancer-render-html` | `motion-graphics` |
| `makemancer-restyle-video` | `restyle-video` |
| `makemancer-setup` | `getting-started` |
| `makemancer-static-ads` | `static-ads` |
| `makemancer-submit-feedback` | `feedback` |
| `makemancer-swap-characters` | `video-swap` |
| `makemancer-talking-head-effects` | `talking-head-effects` |
| `makemancer-talking-head-reel` | `talking-head-reel` |
| `makemancer-thumbnail` | `thumbnail` |

## Account and workspace

- Balance, plan and past charges: `get_credits_balance` and `manage_account`.
- Saved media: `search_assets`. Saved Characters: `list_characters`.
- Brand themes: `list_themes` and `get_theme`; setting one up is the `brand-kit` workflow.
- Examples to start from: `search_examples`.
- Upscaling and background removal: `upscale_image`, `upscale_video` and `remove_background`.
- A first run, or "what can you do": the `getting-started` workflow.
- Feedback for the Makemancer team: `makemancer-submit-feedback`.

If `find_workflows` or `get_workflow` is not among the tools, work directly with the Makemancer tools, reading `get_model_params` for each model.

**Not connected yet?** If no Makemancer tools (such as `list_models` or `generate_image`) are available, the plugin is installed but the server is not connected. Stop and tell the user to open the plugin's **Connectors** tab in Claude (Customize, then Plugins, then Makemancer), press **Connect**, and sign in. In Claude Code they run `/mcp` instead. Then they ask again. Do not substitute other tools or describe a result that was not generated.

## Save results to the user's folder

When you can read and write local files (Claude Code, Codex, Cowork and similar), save every finished result as soon as its job completes:

1. Download each output from its permanent URL with `curl --fail -L -o <path> <url>` into the current folder, at `makemancer/<YYYY-MM-DD>/<name>-<NN>.<ext>`, for example `makemancer/2026-11-08/product-ad-01.mp4`.
2. Name the file after what it shows, in a few words in the user's language. Number multiple results of one request in order from `01`. Never overwrite a file: use the next free number.
3. Tell the user the saved path or paths.

Where you cannot write files (Claude.ai, ChatGPT), skip this: the result card has a Download button.
