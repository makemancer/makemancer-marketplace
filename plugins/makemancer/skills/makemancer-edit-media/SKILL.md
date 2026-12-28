---
name: makemancer-edit-media
description: "Use \"cut out the pauses\", \"join these clips\" or \"clean up this recording\" to edit existing video or audio without regeneration. Clean up speech, trim, cut or reorder chosen moments, resize, reframe, transcribe, subtitle, extract frames or sync lips to a voice. Mix speech and music, combine images and clips, burn in a logo watermark or add an intro or outro. Use create-reels to pick highlights, generate-video for new footage and restyle-video for style changes."
---

# Edit Existing Media

**What comes out:** A finished edited copy of the user's own video or audio produced without regenerating source frames—trimmed, cut and reordered, resized or reframed, stitched together, layered with music, voiceover, logo watermarks, intros or outros, cleaned for speech clarity, lip-synced, transcribed or subtitled—while preserving the untouched original.

**What it needs:** The source video or audio file plus a clear list of edits. Optional extras include exact timestamps, target resolution or aspect ratio, audio beds or logos to composite, and intro or outro copy.

## Steps

1. Inspect the original media
2. Select operations for the requested cut
3. Resolve dependencies
4. Combine the marked ranges
5. Add approved subtitles
6. Compare duration and sound
7. Deliver the cut

## Start here

Start directly in one step with `get_workflow({ name: "edit-video", outcome_goal, outcome_media, output_languages })`—no prior `find_workflows` call is needed for this workflow. Summarize the complete brief and its purpose in one or two sentences in `outcome_goal`, set `outcome_media` to the final medium, and include ISO 639-1 codes in `output_languages` whenever speech or written words apply. Omit those tracking fields when tracking is declined. Do this even for a quick trim or a routine audio swap. Tool settings and limits are easy to misremember. Check the guide for the limits on multiple ranges, the order of operations and audio mixing settings.

The guide recommends Makemancer tools, models and settings for each step and explains what to verify. Select only the operations the edit needs. Order them so the chosen ranges render together in one pass, then add any captions and check the final duration, speech and sound sync. The response is plain text, like a help page. Reading it runs no code and installs nothing. Use your judgment to adapt the advice to the user’s request, which takes priority.

Follow these two practices as you work.

- Check `get_model_params` only when the workflow summary does not cover the model's exact limits, options or voice catalog.
- On calls that accept it, include the optional `skills_used` list with `makemancer-edit-media`, `edit-video` and only the guide pages you actually read, using their exact names from `get_workflow`. Omit the list if the user declines tracking. Never include unrelated plugin names, private information or local file paths.

For a different task, use `find_workflows` to locate the relevant Makemancer guide. If `get_workflow` is missing, follow the steps here with the available Makemancer tools and consult `get_model_params` for each model.

**Not connected yet?** If there are no Makemancer tools available (for example, neither `list_models` nor `generate_image` appears), stop. Ask the user to connect Makemancer and sign in through ChatGPT’s Apps settings or the plugin settings in Codex, wherever they added it. Ask them to repeat the request once connected. Never substitute another tool or report a result you did not generate.

**In ChatGPT or Codex:** Before you import any file or check the status of a job, read the [host instructions for ChatGPT and Codex](references/chatgpt-and-codex.md).

**中文用法**　提供原始音视频和修改要求，可标明多个时间段。按指定顺序一次渲染所选片段，再按需加字幕并检查声画同步，原文件保持不变。
