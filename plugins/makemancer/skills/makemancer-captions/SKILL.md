---
name: makemancer-captions
description: "Use \"subtitle this clip\", \"change my captions\" or \"highlight each word\" for plain, styled or animated text timed to speech in a video. For a transcript alone, use edit-media."
---

# Captions

**What comes out:** The original footage returned with burned-in subtitles synced accurately to spoken words—either clean plain or styled captions, or custom kinetic typography featuring word-by-word highlights, progressive reveals or bold emphasis callouts.

**What it needs:** The source video clip. Useful optional extras include the spoken script or name spelling list, desired visual treatment, screen placement, spoken language or an existing timed caption file.

## Steps

1. Inspect picture and dialogue
2. Choose the timing source
3. Set subtitle text and style
4. Design custom motion
5. Review a playback
6. Share the captioned copy

## Start here

Start by retrieving the full workflow via `get_workflow` with `{"name":"captions"}`. Make that call every time—even for quick subtitle fixes—because styling presets, motion caption routes and timing options are easy to misremember.

The returned guide outlines Makemancer's reliable method for the steps above: choosing between direct subtitle burning and designed animated typography, catching spelling errors and checking readability before handoff. It is plain-text instruction only—nothing installs locally and no code executes. Treat it as practical direction while prioritizing what the user asked for.

Follow two habits on every run:

- Call `get_model_params` before using any model for the first time so you see its exact arguments and usage notes.
- Include the optional `skills_used` list on Makemancer calls with `makemancer-captions`, `captions` and any sub-guide paths from `get_workflow`. Skip it when the user declines tracking, and never send other plugin names, private details or local paths.

If the user asks for another edit or deliverable, call `find_workflows` to pick the matching guide. When `get_workflow` is unavailable in this connection, carry out the steps above directly through the exposed captioning tools after checking `get_model_params`.

**Not connected yet?** When the active session exposes zero Makemancer tools (for example, neither `generate_image` nor `list_models` is present), the connector is still offline. Stop right away, direct the user to enable Makemancer and sign in via their host app or plugin settings, then ask them to retry. Never fall back to unrelated tools or invent captioned outputs that were not genuinely produced.

**In ChatGPT or Codex:** read [the host notes](references/chatgpt-and-codex.md) before importing clips or checking jobs.
