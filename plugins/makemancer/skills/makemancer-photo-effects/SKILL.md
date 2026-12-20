---
name: makemancer-photo-effects
description: "Use \"put me in a snow globe\" or \"add northern lights\" for a short preset effect video from a portrait, including holiday and New Year filters. For custom camera movement use generate-video."
---

# Photo Effect Video

**What comes out:** A short vertical 6-to-8-second effect clip crafted from one portrait of a person, placing them inside a seasonal, holiday or fantasy setting while an animated transformation unfolds around them—including an eight-preset winter holiday collection.

**What it needs:** One clear portrait of an adult—either the user themselves or someone who gave consent. Optional extras include the desired preset name, clip length and whether to keep silence or add ambient audio.

## Steps

1. Check the portrait
2. Create the start frame
3. Render the video
4. Inspect and deliver

Approve likeness in the opening frame before generating motion.

## Start here

Load the full photo-effects workflow first by calling `get_workflow` with `{"name":"photo-effects"}`. Run this lookup every session—even for a single holiday filter—because preset recipes, likeness-preservation prompts, start-frame checks and animation settings are easy to misremember.

The returned document outlines Makemancer's proven route across the stages above: inspecting portrait clarity and consent, locking a faithful opening frame inside the chosen scene, driving smooth seasonal motion and reviewing identity fidelity before delivery. It is plain-text advice only—nothing installs locally and no code executes. Apply it thoughtfully while prioritizing the user's brief.

Maintain two working habits throughout:

- Read `get_model_params` before calling any image or video model for the first time so you follow its exact controls and prompting tips.
- Pass the optional `skills_used` array on Makemancer calls with `makemancer-photo-effects`, `photo-effects` and any sub-guide paths from `get_workflow`. Omit it when tracking is declined, and never send other plugin names, private details or local paths.

When the user wants custom camera choreography or a broader scene instead of a portrait effect preset, call `find_workflows` to pick the matching guide. If `get_workflow` is unavailable in this connection, execute the steps above directly through the exposed image and video tools after checking `get_model_params`.

**Not connected yet?** When the active session exposes zero Makemancer tools (for example, neither `generate_image` nor `list_models` is present), the connector is still offline. Stop right away, direct the user to enable Makemancer and sign in via their host app or plugin settings, then ask them to retry. Never fall back to unrelated tools or claim an effect clip was rendered when no tool actually ran.

**In ChatGPT or Codex:** read [the host notes](references/chatgpt-and-codex.md) before uploading portraits or checking jobs.
