---
name: makemancer-restyle-video
description: "Use \"make this clip look like anime\", \"turn day into night\" or \"relight my footage\" to change the look of a video or finished MV. Preserve motion and sound through claymation, pixel art or illustrated treatments. For trims alone use edit-media."
---

# Restyle or Relight a Video

**What comes out:** The user's recorded footage (including a finished music video) at its original runtime, retaining source movement, camera framing and audio, either relit in a target mood (such as golden hour, neon, Rembrandt, low-key or dozens of studio lighting presets) or re-rendered in a chosen visual medium (anime, claymation, knitted yarn, toy 3D, watercolor, pixel art, hand-drawn 2D or paper cutout).

**What it needs:** A source video spanning 3 to 30 seconds (longer clips are handled in segments). Optional extras include the desired lighting treatment or art direction—named or described freely—plus reference images of products or characters to preserve across stylized shots.

## Steps

1. Inspect the source footage
2. Select the look
3. Share the plan and confirm
4. Run the edit pass
5. Reattach the original soundtrack
6. Inspect against the original
7. Deliver the finished cut

## Start here

Begin every session by fetching the full restyling guide via `get_workflow` with `{"name":"restyle-video"}`. Make this call even on familiar jobs, since duration boundaries, reference-image limits, style-transfer presets and soundtrack restoration steps drift easily when recalled from memory.

The returned document outlines Makemancer's proven path across the steps above: verifying a still frame before transforming motion, choosing the right relighting or video-style model, putting the untouched soundtrack back and auditing motion fidelity against the original footage. It is plain-text advice only—nothing installs locally and no code executes. Apply it thoughtfully while keeping the user's creative brief first.

Keep two working habits steady throughout:

- Check `get_model_params` before invoking any image or video model for the first time so you follow its exact controls and prompting guidance.
- Pass the optional `skills_used` array on Makemancer calls with `makemancer-restyle-video`, `restyle-video` and any sub-guide paths from `get_workflow`. Skip it when tracking is declined, and never send other plugin names, private details or local paths.

When the user asks for fresh visuals built to a song, simple trims or speech dubbing instead, call `find_workflows` to pick the matching guide. If `get_workflow` is unavailable in this connection, execute the steps above directly through the exposed image, video and audio tools after checking `get_model_params`.

**Not connected yet?** When the active session exposes zero Makemancer tools (for example, neither `generate_image` nor `list_models` is present), the connector is still offline. Stop right away, direct the user to enable Makemancer and sign in via their host app or plugin settings, then ask them to retry. Never fall back to unrelated tools or claim a restyled cut was rendered when no tool actually ran.

**In ChatGPT or Codex:** read [the host notes](references/chatgpt-and-codex.md) before uploading source footage or checking jobs.
