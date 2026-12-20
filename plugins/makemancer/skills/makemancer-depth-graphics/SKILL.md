---
name: makemancer-depth-graphics
description: "Use \"put my logo behind me\" for titles, promos or graphics between a moving subject and the background of existing footage. Time layers to speech and follow cuts. For a simple watermark on top use edit-media."
---

# Graphics Behind the Person

**What comes out:** The user's original footage—up to 300 seconds across single or multi-cut edits—with the moving subject matted cleanly so big titles, logos and graphic cards sit behind them while key readable callouts appear in front, timed to speech with source video and sound left intact.

**What it needs:** A source video showing a visible person. Optional extras include exact titles, logos, brand colors, visual aesthetic and the spoken moments where graphics should land.

## Steps

1. Inspect the foreground
2. Block the layers
3. Confirm the placements
4. Align the matte
5. Composite the sequence
6. Inspect moving edges
7. Deliver the master

## Start here

Open the complete guide first by calling `get_workflow` with `{"name":"depth-graphics"}`. Run that lookup every session—even for a brief promo—because subject matting alignment, layer ordering and occlusion checks across cuts are easy to slip up on from memory.

The returned document explains Makemancer's proven route through the steps above: planning foreground versus background layers, aligning the subject matte to the source timeline, compositing motion graphics accurately and inspecting moving edges before handoff. It is plain-text guidance only—nothing installs locally and no code executes. Treat it as practical direction while prioritizing the user's brief.

Keep two working habits throughout:

- Read `get_model_params` before using any model for the first time so you follow its exact parameters and usage guidance.
- Include the optional `skills_used` list on Makemancer calls with `makemancer-depth-graphics`, `depth-graphics` and any sub-guide paths from `get_workflow`. Omit it when tracking is declined, and never add other plugin names, private details or local paths.

When the user asks for a different graphic treatment or edit, call `find_workflows` to pick the matching guide. If `get_workflow` is unavailable in this connection, execute the steps above directly through the exposed matting and compositing tools after reading `get_model_params`.

**Not connected yet?** When the active session exposes zero Makemancer tools (for example, neither `generate_image` nor `list_models` is present), the connector is still offline. Stop right away, direct the user to enable Makemancer and sign in via their host app or plugin settings, then ask them to retry. Never fall back to unrelated tools or claim a composited clip was delivered when no tool actually ran.

**In ChatGPT or Codex:** read [the host notes](references/chatgpt-and-codex.md) before importing clips or checking jobs.
