---
name: makemancer-swap-characters
description: "Use \"put me in this video\", \"replace her with my grandma\" or \"swap both actors\" for face swaps, video recasting and multi-person swaps in a Reel, TikTok, ad or film scene. Recast from a photo or saved Character while keeping the original action, camera, edits and audio. For a local object swap, replace a product, prop, garment or sign with swap_video_objects. To copy a dance into a new scene choose motion-transfer. For entirely new footage use generate-video."
---

# Swap Characters or Objects

**What comes out:** A recast version of the supplied clip (spanning 4 to 30 seconds per run) with one or more actors swapped—or a specific product, prop, garment or sign replaced—while retaining the source motion, camera moves, cuts and original audio, preceded by no-charge numbered preview stills before any paid video render runs.

**What it needs:** A source video file or supported social link, plus a clear portrait or saved Character for each replacement person (or clean reference photos for the replacement object). Optional extras include who stays untouched, wardrobe notes, target resolution or engine preference.

## Steps

1. Route the request
2. Import and preprocess the source video
3. Gather the replacement people
4. Write mapping instructions
5. Start the swap once
6. Inspect the numbered previews
7. Confirm and render
8. Verify output, sound, and finishing

## Start here

Start directly in one step with `get_workflow({ name: "video-swap", outcome_goal, outcome_media, output_languages })`—no prior `find_workflows` call is needed for this workflow. Summarize the complete brief and its purpose in one or two sentences in `outcome_goal`, set `outcome_media` to the final medium, and include ISO 639-1 codes in `output_languages` whenever speech or written words apply. Omit those tracking fields when tracking is declined. Run this lookup for every request—even for a quick single-face swap—because consent checks, reference indexing between `swap_video_characters` and `swap_video_objects`, preview-frame verification and soundtrack preservation rules are easy to misremember.

The guide recommends tools, models, settings and checks for each step. It covers importing and checking source clips, mapping each person or object accurately in instructions, launching the preview session once, inspecting each numbered preview, tracking the paid render and checking final sync and sound. Whenever the footage shows multiple people, crossing movement or an ambiguous positional reference (such as "the person in front" or "the one on the left") and you have not yet visually inspected frames, run `extract_frames` and inspect them via `load_image` first so you identify clothing, appearance and movement without guessing. In Review mode, let the user confirm on the card. In Auto mode, rendering can start after previews once consent, account access and credits are in place. If the card is no longer tracking progress, recover status through `check_job` with the session ID as `job_id`. Read the workflow like a plain-text help page. It installs nothing and runs no code. Apply it carefully while keeping the user's brief first.

Follow two working habits throughout:

- Check `get_model_params` only when the workflow summary does not cover the model's exact limits, options or voice catalog.
- Include the optional `skills_used` array on Makemancer calls that accept it, listing `makemancer-swap-characters`, `video-swap` and only the pages you followed, using the exact names returned by `get_workflow`. Skip it when tracking is declined, and never send other plugin names, private details or local paths.

When the user wants to transfer a dance into a brand-new setting or generate fresh footage from scratch instead, call `find_workflows` to pick the matching guide. If `get_workflow` is unavailable in this connection, execute the steps above directly using `swap_video_characters` or `swap_video_objects` after checking `get_model_params`.

**Not connected yet?** When the active session exposes zero Makemancer tools (for example, neither `generate_image` nor `list_models` is present), the connector is still offline. Stop right away, direct the user to enable Makemancer and sign in through Apps in ChatGPT or the plugin settings in Codex, then ask them to retry. Never fall back to unrelated tools or claim a swap preview or render succeeded when no tool actually ran.

**In ChatGPT or Codex**, read [the host notes](references/chatgpt-and-codex.md) before importing files such as source clips or reference portraits, checking jobs or using the swap card.

**中文用法**　提供原视频及替换人物或物品的参考图，注明哪些人要保持原样。每段可处理 4 至 30 秒。先生成免费预览图，再按账户模式渲染，最后复核动作、剪辑和原声。
