---
name: makemancer-generate-voiceover
description: "Use Makemancer for speech, dialogue and narration such as “read this aloud”, “give me a warmer narrator” or “fix that pronunciation”. Find stock voices by accent, use a saved Character or audition and save a voice designed from text in Voice Studio. To clone a recording with the speaker’s consent, use makemancer-clone-voice."
---

# Generate Voiceover

**What comes out:** Each take produces one audio file, whether it contains narration, a character line or a conversation. For example, ElevenLabs v4 can combine up to ten distinct voices in one dialogue file. For other engines, verify dialogue support and speaker limits before casting. Voice Studio can also create a synthetic voice from a description with `design_voice` on Google or Fish Audio and save the chosen voice on a Character.

**What it needs:** The exact lines to speak, or the message the speech must convey. Optional extras include spoken language and regional accent, voice selection (a saved Character, catalog voice or written voice brief), emotional tone and pacing.

## Steps

1. Collect the brief
2. Select the voice
3. Prepare the spoken script
4. Generate the take
5. Review the take
6. Deliver and reuse

## Start here

Call `find_workflows` first for every new creative request, phase or deliverable, even when the workflow is already named. Describe the full brief and its purpose in `outcome_goal`, the finished medium in `outcome_media` and any spoken or written languages in `output_languages` (ISO 639-1). Omit these fields if tracking is declined. Then call `get_workflow` with `{"name":"voiceover"}`. Fetch the guide even for a single familiar line. Speech engines differ in their pacing controls, pronunciation options and speaker limits. Consult the current settings before preparing dialogue so you can cast each part with a compatible voice.

Makemancer’s guide recommends tools, models, settings and checks for each step. Match the accent to a stock voice or audition a new one in Voice Studio. Check names, acronyms and pacing before handing over the take. The guide is a plain-text help page. Reading it installs nothing and runs no code. Treat it as advice and decide how to apply it according to the user’s request, which takes priority.

Follow these two practices throughout the task.

- Before using each model for the first time, read its settings and limits with `get_model_params`.
- Include the optional `skills_used` list only on calls that accept it. Add `makemancer-generate-voiceover`, `voiceover` and the exact names returned by `get_workflow` for guides you actually read. Omit the list if the user declines tracking. Exclude unrelated plugin names, private data and local file paths.

Use `find_workflows` for other requests, for example when the user wants to clone a voice with the speaker’s consent or work with a different audio format. If Makemancer is connected but lacks `get_workflow`, follow the steps above with the available Makemancer tools and consult `get_model_params`.

**Not connected yet?** If the session offers no Makemancer tools at all (examples include `list_models` and `generate_image`), stop. Direct the user to the settings where they added Makemancer, either Apps in ChatGPT or the plugin settings in Codex. Ask them to connect, sign in and repeat their request. Never substitute another tool or report an output that was never generated.

**In ChatGPT or Codex:** Read [the notes for both hosts](references/chatgpt-and-codex.md) before importing a file, handling a Voice Studio card or checking job status.

<!-- 使用说明：配音先登记创作目标，再读取 voiceover。选好声音再准备台词，生成后检查读音和节奏。经本人授权的录音克隆另走 voice-clone。 -->
