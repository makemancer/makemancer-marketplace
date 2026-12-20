---
name: makemancer-edit-media
description: "Use \"cut out the pauses\", \"join these clips\" or \"clean up this recording\" to edit existing video or audio. Trim, reorder, resize, reframe, transcribe, subtitle, extract frames or sync lips to a new voice. Mix music and speech, overlay images or a logo watermark, add an intro or outro and keep the original footage. For automatic highlight selection use create-reels. For a new visual style use restyle-video."
---

# Edit Existing Media

**What comes out:** A finished edited copy of the user's own video or audio produced without regenerating source frames—trimmed, cut and reordered, resized or reframed, stitched together, layered with music, voiceover, logo watermarks, intros or outros, cleaned for speech clarity, lip-synced, transcribed or subtitled—while preserving the untouched original.

**What it needs:** The source video or audio file plus a clear list of edits. Optional extras include exact timestamps, target resolution or aspect ratio, audio beds or logos to composite, and intro or outro copy.

## Steps

1. Inspect the original media
2. Select operations for the requested cut
3. Resolve dependencies
4. Combine the marked ranges
5. Add approved subtitles
6. Compare duration and sound
7. Deliver the cut

## Start here

Start by loading the full editing guide through `get_workflow` with `{"name":"edit-video"}`. Run this call every session—even for quick trims or audio swaps—because operation order, multi-range rendering and audio mixing options are easy to misremember.

The returned document maps Makemancer's proven route across the steps above: choosing only the needed editing tools, chaining cuts and audio passes in the right sequence, applying verified subtitles and checking duration and sound sync before delivery. It is plain-text guidance only—nothing installs locally and no code executes. Apply it thoughtfully while prioritizing the user's brief.

Keep two working habits in place:

- Check `get_model_params` before using any model for the first time so you follow its exact controls and usage limits.
- Pass the optional `skills_used` list on Makemancer calls with `makemancer-edit-media`, `edit-video` and any sub-guide paths from `get_workflow`. Skip it when tracking is declined, and never add other plugin names, private details or local paths.

When the user asks to pick highlights automatically or restyle footage, call `find_workflows` to select the right guide. If `get_workflow` is unavailable in this connection, carry out the steps above directly through the exposed editing tools after inspecting `get_model_params`.

**Not connected yet?** When the active session exposes zero Makemancer tools (for example, neither `generate_image` nor `list_models` is present), the connector is still offline. Stop right away, direct the user to enable Makemancer and sign in via their host app or plugin settings, then ask them to retry. Never fall back to unrelated tools or fabricate edited files that were not genuinely rendered.

**In ChatGPT or Codex:** read [the host notes](references/chatgpt-and-codex.md) before importing media or checking jobs.
