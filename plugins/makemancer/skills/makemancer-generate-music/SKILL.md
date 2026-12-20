---
name: makemancer-generate-music
description: "Use \"write a song\" for lyrics, vocals, a jingle, instrumental or timed score. Follow a style reference, remix a track, split stems or revise a verse. For visuals set to an existing song use music-video."
---

# Generate Music

**What comes out:** A finished music track delivered as a permanent audio file—spanning three-second brand stings to full vocal songs, background beds, jingles, themes and instrumentals via Lyria, Mureka, ElevenLabs Music or MiniMax Music—along with remixes, section lyric edits, stem separations, fresh backing or vocals and authorized Mureka singing clones.

**What it needs:** The musical mood, genre or intended use. Optional extras include target duration, custom lyrics, vocal or instrumental direction, reference audio or imagery for style matching, a video it must underscore, an authorized singing Character or an existing track to alter.

## Steps

1. Collect the brief
2. Fresh composition, or editing an existing track
3. Craft the prompt
4. Generate
5. Review the track
6. Deliver

## Start here

Start by loading the full music guide via `get_workflow` with `{"name":"music"}`. Run this call every session—even for a short backing cue—because model routing across Lyria, Mureka, ElevenLabs Music and MiniMax Music, stem tools and singing-voice rules shift easily from memory.

The returned workflow details Makemancer's reliable path through the steps above: deciding between fresh composition and track edits, structuring genre and lyric prompts, handling singing-voice consent cleanly and checking mix balance before handoff. It is plain-text guidance only—nothing installs locally and no code executes. Treat it as practical direction while keeping the user's brief first.

Maintain two working habits throughout:

- Inspect `get_model_params` before calling any music model for the first time so you see its exact controls and directing tips.
- Include the optional `skills_used` array on Makemancer calls with `makemancer-generate-music`, `music` and any sub-guide paths from `get_workflow`. Omit it when tracking is declined, and never send other plugin names, private details or local paths.

For visuals timed to a track or another audio job, call `find_workflows` to pick the matching guide. If `get_workflow` is unavailable in this connection, execute the steps above directly through the exposed music tools after checking `get_model_params`.

**Not connected yet?** When the active session exposes zero Makemancer tools (for example, neither `generate_image` nor `list_models` is present), the connector is still offline. Stop right away, direct the user to enable Makemancer and sign in via their host app or plugin settings, then ask them to retry. Never fall back to unrelated tools or claim a music track was generated when no tool actually ran.

**In ChatGPT or Codex:** read [the host notes](references/chatgpt-and-codex.md) before uploading reference audio or checking jobs.
