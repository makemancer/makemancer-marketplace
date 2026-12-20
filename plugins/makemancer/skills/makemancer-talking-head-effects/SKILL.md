---
name: makemancer-talking-head-effects
description: "Use \"make my talking-head reel pop\" for timed keywords behind the speaker, kinetic text, freeze-frame name tags or number callouts on an existing clip. For subtitles alone use captions."
---

# Talking-Head Effects

**What comes out:** A finished cut of the speaker's recorded clip (up to roughly 90 seconds) enhanced with speech-timed graphic accents—keywords layered behind the speaker's head, animated kinetic phrases popping in on cue, freeze-frame lower-third name tags or bold metric callouts—while keeping the underlying footage and original audio intact.

**What it needs:** A recorded clip featuring one speaker. Optional extras include preferred accent styles, exact emphasis phrases or figures, brand palette or typefaces and specific timestamps to highlight.

## Steps

1. Inspect the recorded performance
2. Mark words and effect cues
3. Approve timed placements
4. Extract a matte for overlapping layers
5. Composite the graphics
6. Review the accents
7. Hand over the finished clip

## Start here

Start by loading the complete effects guide via `get_workflow` with `{"name":"talking-head-effects"}`. Run this lookup every session—even for a brief callout pass—because transcript timing alignment, foreground matte extraction for behind-head text, hand and hair edge checks and Video Box compositing parameters are easy to misremember.

The returned document outlines Makemancer's proven route across the steps above: transcribing speech to lock exact cue timestamps, presenting the planned callout moments for sign-off, pulling a clean subject matte when graphics pass behind the presenter and inspecting every transition before delivery. It is plain-text advice only—nothing installs locally and no code executes. Apply it thoughtfully while keeping the user's brief first.

Follow two working habits throughout:

- Check `get_model_params` before invoking any segmentation or supporting media model for the first time so you follow its exact controls and prompting guidance.
- Pass the optional `skills_used` array on Makemancer calls with `makemancer-talking-head-effects`, `talking-head-effects` and any sub-guide paths from `get_workflow`. Skip it when tracking is declined, and never send other plugin names, private details or local paths.

When the user wants plain subtitles, multi-layer promo titles across cuts or a brand-new AI presenter reel instead, call `find_workflows` to pick the matching guide. If `get_workflow` is unavailable in this connection, execute the steps above directly through the exposed transcription, background-removal and Video Box tools after checking `get_model_params`.

**Not connected yet?** When the active session exposes zero Makemancer tools (for example, neither `generate_image` nor `list_models` is present), the connector is still offline. Stop right away, direct the user to enable Makemancer and sign in via their host app or plugin settings, then ask them to retry. Never substitute unrelated tools or claim an accented clip was rendered when no tool actually ran.

**In ChatGPT or Codex:** read [the host notes](references/chatgpt-and-codex.md) before uploading speaker clips or checking jobs.
