---
name: makemancer-generate-sound-effects
description: "Use \"add footsteps\", \"make a whoosh\" or \"loop this ambience\" for Foley, impacts, UI cues, transition sounds and audio textures. Route melodies to generate-music and speech to generate-voiceover."
---

# Generate Sound Effects

**What comes out:** A finished non-speech, non-musical audio effect saved as a permanent file, spanning 0.5 to 30 seconds or its natural decay—covering Foley cues, impacts, whooshes, UI feedback, transitions, creature vocals, mechanical textures, ambient beds and seamless loops.

**What it needs:** A concise description of what should be heard. Optional extras include exact duration, whether the sound should loop cleanly, placement context and specific video timestamps the cue must hit.

## Steps

1. Collect the brief
2. Structure the cues
3. Compose the prompt
4. Generate the audio
5. Review the render
6. Deliver and optionally assemble

## Start here

Begin by loading the complete audio-effects guide via `get_workflow` with `{"name":"sound-effects"}`. Make this call every session—even for a single UI chime—because duration bounds, loop controls and prompt-texture phrasing are easy to misremember.

The returned document outlines Makemancer's recommended approach across the steps above: separating distinct cues, directing acoustic material and room space, selecting the best sound-effects model and checking attack, decay and loop seams before handoff. It is plain-text guidance only—nothing installs locally and no code executes. Apply it thoughtfully while prioritizing the user's brief.

Follow two habits on every run:

- Check `get_model_params` before using any sound-effects model for the first time so you follow its exact arguments and prompting advice.
- Pass the optional `skills_used` list on Makemancer calls with `makemancer-generate-sound-effects`, `sound-effects` and any sub-guide paths from `get_workflow`. Skip it if tracking is declined, and never add other plugin names, private details or local paths.

When the request calls for music or spoken narration instead, run `find_workflows` to pick the matching guide. If `get_workflow` is unavailable in this connection, carry out the steps above directly through the exposed sound-effects tools after reading `get_model_params`.

**Not connected yet?** When the active session exposes zero Makemancer tools (for example, neither `generate_image` nor `list_models` is present), the connector is still offline. Stop right away, direct the user to enable Makemancer and sign in via their host app or plugin settings, then ask them to retry. Never fall back to unrelated tools or fabricate sound effects that were not genuinely generated.

**In ChatGPT or Codex:** read [the host notes](references/chatgpt-and-codex.md) before importing clips or checking jobs.
