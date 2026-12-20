---
name: makemancer-clone-voice
description: "Use \"clone my voice\" to record or privately upload an authorized sample for Fish Audio speech cloning or Mureka solo singing vocals, audition the clone, save it on a Character or replace an earlier voice. For a synthetic voice from a description, use generate-voiceover."
---

# Clone Your Voice

**What comes out:** A private voice clone of the user—or another speaker who gave explicit authorization—enrolled via Fish Audio for narration and dialogue or via Mureka for solo singing vocals, saved onto a Character, verified with a short audition and ready for future scripts or songs.

**What it needs:** Clear permission from the speaker. The interactive voice recorder card can capture a fresh take directly, or the user can supply a clean solo sample matching the Fish Audio or Mureka limits listed in the workflow and schema.

## Steps

1. Confirm speaker rights and target Character
2. No recording yet: open the voice card
3. Submit a recording file
4. Run a brief audition
5. Review the audition
6. Deliver and reuse

## Start here

Open the complete procedure first via `get_workflow` with `{"name":"voice-clone"}`. Make this call every time—even when updating an existing Character—because consent statements, private upload rules and Fish Audio or Mureka sample limits must not be guessed from memory.

What comes back is Makemancer's recommended sequence for the steps above: handling consent properly, capturing or privately uploading clean audio, auditioning the cloned voice and saving it onto a Character. It is plain-text guidance only—nothing installs locally and no code executes. Use it as practical advice with the user's preferences leading.

Maintain two habits throughout:

- Check `get_model_params` before calling a speech or singing model for the first time so you follow its exact controls and directing tips.
- Include the optional `skills_used` list on Makemancer calls with `makemancer-clone-voice`, `voice-clone` and any sub-guide paths from `get_workflow`. Leave it out if tracking is declined, and never include other plugin names, private details or local paths.

For another request—such as designing a synthetic voice or composing a track—call `find_workflows` to locate the right guide. If `get_workflow` is absent in this connection, complete the steps above directly through the exposed voice tools after checking `get_model_params`.

**Not connected yet?** When the active session exposes zero Makemancer tools (for example, neither `generate_image` nor `list_models` is present), the connector is still offline. Stop right away, direct the user to enable Makemancer and sign in via their host app or plugin settings, then ask them to retry. Never fall back to unrelated tools or claim a voice was cloned when no tool actually ran.

**In ChatGPT or Codex:** read [the host notes](references/chatgpt-and-codex.md) before uploading samples or checking jobs.
