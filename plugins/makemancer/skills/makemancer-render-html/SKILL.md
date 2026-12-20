---
name: makemancer-render-html
description: "Use for explicit requests such as \"render my HTML\", \"turn this CSS layout into a PNG\", \"export my HyperFrames code to video\" or \"animate the headline\". Deliver exact layouts, motion graphics, kinetic typography, title sequences or a designed explainer from a brief. For a saved composition, editable timeline or live preview choose video-box. Use generate-video for a filmed scene."
---

# Render HTML

**What comes out:** A pixel-accurate PNG produced via `render_html_image` at the requested pixel dimensions, a video rendered via `render_html_video` from supplied HTML or a HyperFrames project ZIP, or custom motion graphics authored from a brief by `run_video_box_agent`—opening in an editable live preview card that the user can export on demand.

**What it needs:** The exact on-screen wording, pixel dimensions and—for animated output—target length. Optional extras include supplied HTML or a HyperFrames project ZIP, footage, stills, audio tracks, logos, a saved brand theme or timed voiceover copy.

## Steps

1. Confirm this is the right route
2. Collect inputs
3. Choose the rendering tool
4. Video authored by the agent
5. Video rendered from your own HTML
6. Inspect the render
7. Wrap up

## Start here

Load the full motion-graphics workflow first by calling `get_workflow` with `{"name":"motion-graphics"}`. Run this lookup every session—even for a single static PNG or short animated title—because tool routing across `render_html_image`, `render_html_video` and `run_video_box_agent`, HyperFrames asset bundling and preview-export rules shift easily when recalled from memory.

The returned document lays out Makemancer's proven route through the steps above: confirming whether code-based rendering fits the request, choosing between direct HTML/ZIP rendering and the Video Box agent, checking typography and timing in the preview or file and exporting editable compositions when asked. It is plain-text advice only—nothing installs locally and no code executes. Apply it thoughtfully while keeping the user's brief first.

Follow two working habits on every job:

- Check `get_model_params` before invoking any supporting generation model for the first time so you follow its exact parameters and prompting guidance.
- Include the optional `skills_used` array on Makemancer calls with `makemancer-render-html`, `motion-graphics` and any sub-guide paths from `get_workflow`. Omit it when tracking is declined, and never send other plugin names, private details or local paths.

When the user wants a named editable Video Box workspace or filmed AI footage instead, call `find_workflows` to pick the matching guide. If `get_workflow` is unavailable in this connection, execute the steps above directly with `render_html_image`, `render_html_video` or `run_video_box_agent` after checking `get_model_params`.

**Not connected yet?** When the active session exposes zero Makemancer tools (for example, neither `generate_image` nor `list_models` is present), the connector is still offline. Stop right away, direct the user to enable Makemancer and sign in via their host app or plugin settings, then ask them to retry. Never fall back to unrelated tools or fabricate a rendered layout or motion-graphics video that never actually ran.

**In ChatGPT or Codex:** read [the host notes](references/chatgpt-and-codex.md) before uploading archives, logos or media assets or checking jobs.
