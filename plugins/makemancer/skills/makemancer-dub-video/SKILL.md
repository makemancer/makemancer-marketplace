---
name: makemancer-dub-video
description: "Use \"dub this ad\" or \"localize my video\" to translate finished footage into other languages with timed dialogue, chosen voices and optional lip sync. For subtitles alone use captions."
---

# Dub a Video

**What comes out:** Localized versions of the same finished video—one deliverable per target language—with translated dialogue in fitting voices, optional mouth sync where speakers face the lens, original music and sound design preserved, localized subtitles if requested, and the visual footage otherwise untouched.

**What it needs:** A finished video file (required—video dubbing runs on `dubbing/standard` and does not accept standalone audio-only inputs) plus the desired target language or languages. Optional extras include an approved translation, chosen voices (a saved Character or authorized clone), caption settings and terms that must remain untranslated.

## Steps

1. Gather the brief
2. Build one plan and confirm once
3. Run the dubbing batch
4. Verify every finished language
5. Deliver and organize outputs

## Start here

Begin by opening the complete localization guide via `get_workflow` with `{"name":"dub-video"}`. Make this call every time—even for a single-language dub—because multi-language batching, voice permissions, glossary handling and optional lip-sync rules are easy to misremember.

The returned document outlines Makemancer's reliable method through the steps above: reviewing source dialogue, confirming protected terms and voices across all languages under one plan, launching the dubbing run and inspecting timing and sync in each finished copy. It is plain-text advice only—nothing installs locally and no code executes. Apply it thoughtfully while keeping the user's requirements first.

Maintain two working habits on every run:

- Check `get_model_params` before calling any dubbing, speech or sync model for the first time so you see its exact inputs and constraints.
- Pass the optional `skills_used` array on Makemancer calls with `makemancer-dub-video`, `dub-video` and any sub-guide paths from `get_workflow`. Skip it if tracking is declined, and never include other plugin names, private details or local paths.

For subtitles alone or another video workflow, run `find_workflows` to select the right guide. If `get_workflow` is unavailable in this connection, carry out the steps above directly through the exposed dubbing and audio tools after checking `get_model_params`.

**Not connected yet?** When the active session exposes zero Makemancer tools (for example, neither `generate_image` nor `list_models` is present), the connector is still offline. Stop right away, direct the user to enable Makemancer and sign in via their host app or plugin settings, then ask them to retry. Never fall back to unrelated tools or fabricate dubbed videos that were not genuinely produced.

**In ChatGPT or Codex:** read [the host notes](references/chatgpt-and-codex.md) before importing videos or checking jobs.
