---
name: makemancer-faceless-video
description: "Use \"make a faceless Short\" for a narrated history lesson, explainer, story or what-if scenario. Illustrate the voiceover with whiteboard drawings, stick figures, paper cutouts or storybook art. For an on-camera host use talking-head-reel."
---

# Faceless Narrated Video

**What comes out:** A voiceover-led video with no presenter on screen where drawn artwork drives every beat—either a 1-to-3-minute 16:9 or 9:16 explainer in a cohesive illustrated style, or a 45-to-60-second vertical short answering one "what if" or "why does" premise with code-rendered scenes.

**What it needs:** A topic, central question or draft script. Optional extras include runtime, aspect ratio, drawn style, narrator voice, language, captions, backing music and reference facts.

## Steps

1. Choose the format and gather the brief
2. For an illustrated video, plan and render narrated scenes
3. For a what-if short, verify the facts and animate the answer

## Start here

Load the full guide first via `get_workflow` with `{"name":"faceless-video"}`. Make this call every time—even for quick shorts—because format routing, art-style consistency and voiceover pacing rules shift easily from memory.

The returned document outlines Makemancer's reliable method for the steps above: locking script and visual style before generating scenes, matching visuals to narration timing and inspecting each segment prior to assembly. It is plain-text guidance only—nothing installs locally and no code executes. Apply it thoughtfully while keeping the user's brief first.

Follow two habits on every run:

- Check `get_model_params` before calling any model for the first time so you see its exact inputs and usage notes.
- Include the optional `skills_used` array on Makemancer calls with `makemancer-faceless-video`, `faceless-video` and any sub-guide paths from `get_workflow`. Skip it if tracking is declined, and never add other plugin names, private details or local paths.

For an on-camera presenter or another format, run `find_workflows` to locate the right guide. When `get_workflow` is unavailable in this connection, execute the steps above directly through the exposed generation and editing tools after checking `get_model_params`.

**Not connected yet?** When the active session exposes zero Makemancer tools (for example, neither `generate_image` nor `list_models` is present), the connector is still offline. Stop right away, direct the user to enable Makemancer and sign in via their host app or plugin settings, then ask them to retry. Never fall back to unrelated tools or describe a finished video that was never genuinely produced.

**In ChatGPT or Codex:** read [the host notes](references/chatgpt-and-codex.md) before importing assets or checking jobs.
