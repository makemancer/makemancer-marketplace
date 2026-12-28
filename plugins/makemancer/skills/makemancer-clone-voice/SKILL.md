---
name: makemancer-clone-voice
description: "Use \"clone my voice\" to record or privately upload a sample with the speaker's consent. Audition the Fish Audio clone, save it on a Makemancer Character and reuse it for narration. You can also audition or replace an existing clone. For a synthetic voice described in words, use makemancer-generate-voiceover."
---

# Clone a speaker’s voice with consent

**What comes out:** A private Fish Audio clone of the user's voice or that of another speaker who explicitly authorized cloning. Save it on a Character and check a short audition before reusing the voice for narration or dialogue. For Mureka singing vocals, use `singing-voice`.

**What it needs:** Clear permission from the speaker. The interactive voice recorder card can capture a fresh take directly, or the user can supply a clean solo sample that meets the provider's requirements in the workflow and current tool schema.

## Steps

1. Confirm speaker rights and target Character
2. Open the voice card when there is no recording
3. Submit a recording file
4. Run a brief audition
5. Review the audition
6. Deliver and reuse

## Start here

Start directly in one step with `get_workflow({ name: "voice-clone", outcome_goal, outcome_media, output_languages })`—no prior `find_workflows` call is needed for this workflow. Summarize the complete brief and its purpose in one or two sentences in `outcome_goal`, set `outcome_media` to the final medium, and include ISO 639-1 codes in `output_languages` whenever speech or written words apply. Omit those tracking fields when tracking is declined. Do this even for a short audition of an existing voice. Relying on memory can lead to mistakes with the consent requirements, private upload settings and sample limits.

The guide explains how Makemancer recommends completing each step. Check which tools, models and settings support private recording or upload, how to verify consent and how to audition the voice saved on a Character. Follow the separate singing workflow for Mureka vocals. Reading this plain-text guide works like opening a help page. It installs nothing and runs no code. The user's request takes priority. Decide how to apply the advice to their brief.

Follow these two practices as you work:

- Check `get_model_params` only when the workflow summary does not cover the model's exact limits, options or voice catalog.
- On calls that accept it, include the optional `skills_used` list with `makemancer-clone-voice`, `voice-clone` and the name of each guide you actually read, exactly as returned by `get_workflow`. Omit the list if the user declines tracking. Keep private information, local file paths and names of unrelated plugins out of it.

For a different request, use `find_workflows` to see which Makemancer guides are available. If the connection offers other Makemancer tools but lacks `get_workflow`, follow the steps above with those tools and consult `get_model_params` for model settings.

**Not connected yet?** If the session exposes no tools from Makemancer (for example, `list_models` or `generate_image`), stop. Direct the user to the place where they added Makemancer. In ChatGPT, open Apps settings. In Codex, open the plugin settings. Ask them to connect Makemancer there, sign in and repeat the request. Never use substitute tools or report a result that was never produced.

**In ChatGPT or Codex:** Before you import any file or check the status of a job, read [the notes for both hosts](references/chatgpt-and-codex.md).

<!-- 使用说明：语音克隆一步直调 get_workflow 读取 voice-clone，取得说话人明确授权后私密录音或上传，试听后复用。歌声另走 singing-voice。 -->
