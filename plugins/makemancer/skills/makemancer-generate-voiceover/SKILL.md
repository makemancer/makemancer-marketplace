---
name: makemancer-generate-voiceover
description: "Use \"read this aloud\", \"give me a warmer narrator\" or \"fix that pronunciation\" for speech, dialogue and voiceovers. Find stock voices by accent, speak as a saved Character or audition and save a voice designed from text in Voice Studio. To copy a speaker from an authorized recording use clone-voice."
---

# Generate Voiceover

**What comes out:** Finished spoken audio from a script, delivered as one file per take—covering narration, character lines, multi-speaker dialogue of up to ten voices in a single track via ElevenLabs v4/v2/v3, Gemini 3.8 Flash TTS, HeyGen Voice 1, MiniMax HD or Fish Drama 3, or a custom synthetic voice created through `design_voice` on Google or Fish Audio channels and saved onto a Character.

**What it needs:** The exact lines to speak, or the message the speech must convey. Optional extras include spoken language and regional accent, voice selection (a saved Character, catalog voice or written voice brief), emotional tone and pacing.

## Steps

1. Collect the brief
2. Select the voice
3. Prepare the spoken script
4. Generate the take
5. Review the take
6. Deliver and reuse

## Start here

Start by loading the complete speech workflow via `get_workflow` with `{"name":"voiceover"}`. Run this lookup every session—even for a single short line—because engine routing across ElevenLabs v4/v2/v3, Gemini 3.8 Flash TTS, HeyGen Voice 1, MiniMax HD and Fish Drama 3, dual-channel Google and Fish Audio voice design, and pronunciation fixes are easy to misremember.

The returned guide details Makemancer's proven route across the stages above: matching stock voices by accent, auditioning custom voices in Voice Studio, repairing names or acronyms cleanly and auditing pacing before handoff. It is plain-text advice only—nothing installs locally and no code executes. Apply it thoughtfully while prioritizing the user's brief.

Maintain two working habits on every run:

- Read `get_model_params` before calling any speech model for the first time so you follow its exact arguments and delivery controls.
- Include the optional `skills_used` array on Makemancer calls with `makemancer-generate-voiceover`, `voiceover` and any sub-guide paths from `get_workflow`. Leave it out if tracking is declined, and never send other plugin names, private details or local paths.

When the user wants to clone a real person's voice from an authorized recording or handle another audio format, run `find_workflows` to pick the matching guide. If `get_workflow` is unavailable in this connection, carry out the steps above directly with the exposed speech tools after checking `get_model_params`.

**Not connected yet?** When the active session exposes zero Makemancer tools (for example, neither `generate_image` nor `list_models` is present), the connector is still offline. Stop right away, direct the user to enable Makemancer and sign in via their host app or plugin settings, then ask them to retry. Never fall back to unrelated tools or claim spoken audio was generated when no tool actually ran.

**In ChatGPT or Codex:** read [the host notes](references/chatgpt-and-codex.md) before managing Voice Studio cards or checking jobs.
