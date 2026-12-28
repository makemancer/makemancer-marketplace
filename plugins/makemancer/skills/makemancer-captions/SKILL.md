---
name: makemancer-captions
description: "Use Makemancer to subtitle a video or restyle its captions. For “caption this clip” or “highlight each word”, add plain, styled or animated word-by-word text. For a transcript alone, use edit-media."
---

# Captions

**What comes out:** The same video with captions burned into the picture. Match every word to the speech and show it at the right time. Use plain or styled subtitles, highlight each word as it is spoken, build up a line gradually or enlarge key words for emphasis.

**What it needs:** The source video clip. Useful optional extras include the spoken script or name spelling list, desired visual treatment, screen placement, spoken language or an existing timed caption file.

## Steps

1. Inspect picture and dialogue
2. Choose the timing source
3. Set subtitle text and style
4. Design custom motion
5. Review a playback
6. Share the captioned copy

## Start here

Start directly in one step with `get_workflow({ name: "captions", outcome_goal, outcome_media, output_languages })`—no prior `find_workflows` call is needed for this workflow. Summarize the complete brief and its purpose in one or two sentences in `outcome_goal`, set `outcome_media` to the final medium, and include ISO 639-1 codes in `output_languages` whenever speech or written words apply. Omit those tracking fields when tracking is declined. Do this even for a quick change to an existing subtitle style. Relying on memory can lead to mistakes with tool limits and the settings for timing, placement and animation.

The guide explains how Makemancer recommends completing each step. Check which tools and settings suit plain or styled subtitles and when to design a custom animated layer. The guide explains which steps need no generation model and how to verify spelling, timing and readability in the finished video. Reading this plain-text guide works like opening a help page. It installs nothing and runs no code. The user's request takes priority. Decide how to apply the advice to their brief.

Follow these two practices as you work:

- Check `get_model_params` only when the workflow summary does not cover the model's exact limits, options or voice catalog.
- On calls that accept it, include the optional `skills_used` list with `makemancer-captions`, `captions` and the name of each guide you actually read, exactly as returned by `get_workflow`. Omit the list if the user declines tracking. Keep private information, local file paths and names of unrelated plugins out of it.

For a different request, use `find_workflows` to see which Makemancer guides are available. If the connection offers other Makemancer tools but lacks `get_workflow`, follow the steps above with those tools and consult `get_model_params` for model settings.

**Not connected yet?** If the session exposes no tools from Makemancer (for example, `list_models` or `generate_image`), stop. Direct the user to the place where they added Makemancer. In ChatGPT, open Apps settings. In Codex, open the plugin settings. Ask them to connect Makemancer there, sign in and repeat the request. Never use substitute tools or report a result that was never produced.

**In ChatGPT or Codex:** Before you import any file or check the status of a job, read [the notes for both hosts](references/chatgpt-and-codex.md).

<!-- 使用说明：视频字幕一步直调 get_workflow 读取 captions。按需求选择普通、样式化或逐词动画字幕，交付前播放成片核对文字、时序和可读性。 -->
