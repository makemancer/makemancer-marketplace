---
name: makemancer-generate-music
description: "Use \"write a song\" for lyrics, vocals, a jingle, instrumental or timed score. Follow a style reference, remix a track, split stems or revise a verse. For visuals set to an existing song use music-video."
---

# Generate Music

**What comes out:** A finished track saved as a permanent audio file. It can be as short as a three-second logo sting or as long as a complete vocal song. Create a score, backing track, jingle, theme or instrumental, or set the user's lyrics or model-written words to music. Existing songs can be remixed, split into stems or revised with corrected lyrics, new vocals or a replacement backing track.

**What it needs:** The musical mood, genre or intended use. Optional extras include target duration, custom lyrics, vocal or instrumental direction, reference audio or imagery for style matching, a video it must underscore, an authorized singing Character or an existing track to alter.

## Steps

1. Collect the brief
2. Fresh composition, or editing an existing track
3. Craft the prompt
4. Generate
5. Review the track
6. Deliver

## Start here

Call `find_workflows` first for every new creative request, phase or deliverable, even when the workflow is already named. Describe the full brief and its purpose in `outcome_goal`, the finished medium in `outcome_media` and any spoken or written languages in `output_languages` (ISO 639-1). Omit these fields if tracking is declined. Then call `get_workflow` with `{"name":"music"}`. Do this even for a short background cue. Tool settings and limits are easy to misremember. Check the guide for track length limits, lyric settings and how each model handles reference material.

The guide recommends Makemancer tools, models and settings for each step and explains what to verify. Choose a new composition or an edit, then check which features Lyria, Mureka, ElevenLabs Music and MiniMax Music support. Check the lyrics and timing, confirm consent before using a cloned singing voice with Mureka and listen for mix problems before handing over the track. The response is plain text, like a help page. Reading it runs no code and installs nothing. Use your judgment to adapt the advice to the user’s request, which takes priority.

Follow these two practices as you work.

- Before using each model for the first time, call `get_model_params` and read its input settings, limits and usage guidance.
- On calls that accept it, include the optional `skills_used` list with `makemancer-generate-music`, `music` and only the guide pages you actually read, using their exact names from `get_workflow`. Omit the list if the user declines tracking. Keep unrelated plugin names, private information and local file paths out of it.

For a different task, use `find_workflows` to locate the relevant Makemancer guide. If `get_workflow` is missing, follow the steps here with the available Makemancer tools and consult `get_model_params` for each model.

**Not connected yet?** If there are no Makemancer tools available (for example, neither `list_models` nor `generate_image` appears), stop. Ask the user to connect Makemancer and sign in through ChatGPT’s Apps settings or the plugin settings in Codex, wherever they added it. Ask them to repeat the request once connected. Never substitute another tool or report a result you did not generate.

**In ChatGPT or Codex:** Before you import any file or check the status of a job, read the [host instructions for ChatGPT and Codex](references/chatgpt-and-codex.md).

**中文用法**　说明音乐用途或风格，可指定时长、歌词和参考曲。新歌可用自备歌词或由模型作词，修改已有歌曲时请提供原曲。
