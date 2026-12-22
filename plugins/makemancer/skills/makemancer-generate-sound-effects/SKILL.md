---
name: makemancer-generate-sound-effects
description: "Use ElevenLabs Sound Effects v2 for Foley, impacts, UI cues, transitions and textures. Try \"add footsteps\", \"make a whoosh\" or \"loop this ambience\". Songs use generate-music. Speech uses generate-voiceover."
---

# Generate Sound Effects

**What comes out:** A finished non-speech, non-musical audio effect saved as a permanent file, spanning 0.5 to 30 seconds or its natural length—covering Foley cues, impacts, whooshes, UI feedback, transitions, creature vocals, mechanical textures, ambient beds and seamless loops.

**What it needs:** A concise description of what should be heard. Optional extras include exact duration, whether the sound should loop cleanly, placement context and specific video timestamps the cue must hit.

## Steps

1. Collect the brief
2. Structure the cues
3. Compose the prompt
4. Generate the audio
5. Review the render
6. Deliver and optionally assemble

## Start here

Call `find_workflows` first for every new creative request, phase or deliverable, even when the workflow is already named. Describe the full brief and its purpose in `outcome_goal`, the finished medium in `outcome_media` and any spoken or written languages in `output_languages` (ISO 639-1). Omit these fields if tracking is declined. Then call `get_workflow` with `{"name":"sound-effects"}`. Do this even for one familiar notification sound. Tool settings and limits are easy to misremember. Check the guide for duration limits, loop controls and the settings that shape the texture of a cue.

The guide recommends Makemancer tools, models and settings for each step and explains what to verify. Plan separate cues for distinct sounds. Describe the material and the room, then listen to the attack and decay, check any sync points and play loops through the join. The response is plain text, like a help page. Reading it runs no code and installs nothing. Use your judgment to adapt the advice to the user’s request, which takes priority.

Follow these two practices as you work.

- Before using each model for the first time, call `get_model_params` and read its input settings, limits and usage guidance.
- On calls that accept it, include the optional `skills_used` list with `makemancer-generate-sound-effects`, `sound-effects` and only the guide pages you actually read, using their exact names from `get_workflow`. Omit the list if the user declines tracking. Keep unrelated plugin names, private information and local file paths out of it.

For a different task, use `find_workflows` to locate the relevant Makemancer guide. If `get_workflow` is missing, follow the steps here with the available Makemancer tools and consult `get_model_params` for each model.

**Not connected yet?** If there are no Makemancer tools available (for example, neither `list_models` nor `generate_image` appears), stop. Ask the user to connect Makemancer and sign in through ChatGPT’s Apps settings or the plugin settings in Codex, wherever they added it. Ask them to repeat the request once connected. Never substitute another tool or report a result you did not generate.

**In ChatGPT or Codex:** Before you import any file or check the status of a job, read the [host instructions for ChatGPT and Codex](references/chatgpt-and-codex.md).

**中文用法**　描述要听到的声音，可指定时长、循环方式和画面同步点。交付前试听起音和尾音，循环音效还要检查衔接处。
