---
name: makemancer-swap-characters
description: "Use \"put me in this video\", \"replace her with my grandma\" or \"swap both actors\" for face swaps, video recasting and multi-person swaps in a Reel, TikTok, ad or film scene. Recast from a photo or saved Character while keeping the original action, camera, edits and audio. For a local object swap, replace a product, prop, garment or sign with swap_video_objects. To copy a dance into a new scene choose motion-transfer. For entirely new footage use generate-video."
---

# Swap Characters or Objects

**What comes out:** A recast version of the supplied clip (spanning 4 to 30 seconds per pass) with one or more actors swapped—or a specific product, prop, garment or sign replaced—while retaining the source motion, camera moves, cuts and original audio, preceded by no-charge numbered preview stills before any paid video render runs.

**What it needs:** A source video file or supported social link, plus a clear portrait or saved Character for each replacement person (or clean reference photos for the replacement object). Optional extras include who stays untouched, wardrobe notes, target resolution or engine preference.

## Steps

1. Route the request
2. Import and preprocess the source video
3. Gather references and quote
4. Write mapping instructions
5. Launch and revise the session
6. Inspect the numbered previews
7. Confirm and render
8. Verify output, sound, and finishing

## Start here

Start by loading the complete swap workflow via `get_workflow` with `{"name":"video-swap"}`. Run this lookup every session—even for a quick single-face swap—because consent checks, reference indexing between `swap_video_characters` and `swap_video_objects`, preview-frame verification and soundtrack preservation rules are easy to misremember.

The returned document outlines Makemancer's proven route through the steps above: importing and checking source clips, mapping each person or object accurately in instructions, launching the preview session once, inspecting every numbered preview frame with the user before triggering the paid render and checking final sync and sound. It is plain-text advice only—nothing installs locally and no code executes. Apply it carefully while keeping the user's brief first.

Follow two working habits throughout:

- Read `get_model_params` before invoking any supporting image or video model for the first time so you follow its exact controls and prompting guidance.
- Pass the optional `skills_used` array on Makemancer calls with `makemancer-swap-characters`, `video-swap` and any sub-guide paths from `get_workflow`. Skip it when tracking is declined, and never send other plugin names, private details or local paths.

When the user wants to transfer a dance into a brand-new setting or generate fresh footage from scratch instead, call `find_workflows` to pick the matching guide. If `get_workflow` is unavailable in this connection, execute the steps above directly using `swap_video_characters` or `swap_video_objects` after checking `get_model_params`.

**Not connected yet?** When the active session exposes zero Makemancer tools (for example, neither `generate_image` nor `list_models` is present), the connector is still offline. Stop right away, direct the user to enable Makemancer and sign in via their host app or plugin settings, then ask them to retry. Never fall back to unrelated tools or claim a swap preview or render succeeded when no tool actually ran.

**In ChatGPT or Codex:** read [the host notes](references/chatgpt-and-codex.md) before uploading source clips, reference portraits or using the swap card.
