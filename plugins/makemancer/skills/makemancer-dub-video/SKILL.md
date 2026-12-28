---
name: makemancer-dub-video
description: "Use \"dub this ad\" or \"localize my video\" to adapt a finished video for other languages. Translate and time the script, select voices and optionally sync lips. For subtitles alone use captions."
---

# Dub a Video

**What comes out:** Localized versions of the same finished video—one deliverable per target language—with translated dialogue in fitting voices, optional mouth sync for speakers visible on camera, original music and sound design preserved, localized subtitles if requested, and the visual footage otherwise untouched.

**What it needs:** A finished video file (required—video dubbing runs on `dubbing/standard` and does not accept standalone audio-only inputs) plus the desired target language or languages. Optional extras include an approved translation, chosen voices (a saved Character or an authorized clone of the user’s own voice), caption settings and terms that must remain untranslated.

## Steps

1. Gather the brief
2. Build one plan and confirm once
3. Run the dubbing batch
4. Verify every finished language
5. Deliver and organize outputs

After taking the brief, review the source dialogue and choose the dubbing path. Translate the lines to fit their time slots, then select voices. Seek a single go-ahead for one plan covering every language, following the host’s approval mode. Produce one version per language, check each dub and deliver the files.

## Start here

Start directly in one step with `get_workflow({ name: "dub-video", outcome_goal, outcome_media, output_languages })`—no prior `find_workflows` call is needed for this workflow. Summarize the complete brief and its purpose in one or two sentences in `outcome_goal`, set `outcome_media` to the final medium, and include ISO 639-1 codes in `output_languages` whenever speech or written words apply. Omit those tracking fields when tracking is declined. Do this even for one familiar target language. Tool settings and limits are easy to misremember. Check the guide for the limits on timed translations, protected terms, voice selection and lip sync.

The guide recommends Makemancer tools, models and settings for each step and explains what to verify. Use it to check language support, preserve names and compare each localized version with the source for dialogue timing, mouth movement, captions and the balance of music and effects. For mouth sync on any shot where two or more people share the frame, use `model: "sync-3"` with `prompt` naming who speaks—never run PixVerse on a multi-person frame. The response is plain text, like a help page. Reading it runs no code and installs nothing. Use your judgment to adapt the advice to the user’s request, which takes priority.

Follow these two practices as you work.

- Check `get_model_params` only when the workflow summary does not cover the model's exact limits, options or voice catalog.
- On calls that accept it, include the optional `skills_used` list with `makemancer-dub-video`, `dub-video` and only the guide pages you actually read, using their exact names from `get_workflow`. Omit the list if the user declines tracking. Never include unrelated plugin names, private information or local file paths.

For a different task, use `find_workflows` to locate the relevant Makemancer guide. If `get_workflow` is missing, follow the steps here with the available Makemancer tools and consult `get_model_params` for each model.

**Not connected yet?** If there are no Makemancer tools available (for example, neither `list_models` nor `generate_image` appears), stop. Ask the user to connect Makemancer and sign in through ChatGPT’s Apps settings or the plugin settings in Codex, wherever they added it. Ask them to repeat the request once connected. Never substitute another tool or report a result you did not generate.

**In ChatGPT or Codex:** Before you import any file or check the status of a job, read the [host instructions for ChatGPT and Codex](references/chatgpt-and-codex.md).

**中文用法**　提供成片和目标语言，可附定稿译文、保留原文的词和配音偏好。各语言合并成一个方案确认，完成后逐语种检查并交付。
