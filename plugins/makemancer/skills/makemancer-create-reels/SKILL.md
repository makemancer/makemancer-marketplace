---
name: makemancer-create-reels
description: "For \"find the best moments\" or \"turn this interview into Shorts\", transcribe the long video. The user's chosen moments override your picks. Cut standalone social clips at speech breaks, frame to the requested ratio, add optional captions, then render and review. Use edit-media for exact trims, talking-head-reel for presenters and generate-video for new footage."
---

# Long Video to Reels

**What comes out:** Standalone short clips carved from the user's long-form recording—each holding one self-contained moment with its original soundtrack intact, framed to the requested aspect ratio (1080×1920 vertical and roughly 30 to 60 seconds by default), with captions added by default when the source has none, unless the user opts out.

**What it needs:** The long source video. Optional extras include how many highlights to cut, target clip length, output dimensions, intended audience or goal, chosen moments or timestamps and whether captions should appear.

## Steps

1. Agree on the audience
2. Review the long take
3. Time the speech
4. Shortlist complete thoughts
5. Mark in and out points
6. Frame speakers and titles
7. Produce the selects
8. Watch each excerpt
9. Label the files

Take the brief and watch the source video. Use `transcribe` to time the speech before choosing highlights. Respect the user's selections, cut between phrases, reframe and caption as needed, then render, watch and deliver each reel separately.

## Start here

Start directly in one step with `get_workflow({ name: "highlight-clips", outcome_goal, outcome_media, output_languages })`—no prior `find_workflows` call is needed for this workflow. Summarize the complete brief and its purpose in one or two sentences in `outcome_goal`, set `outcome_media` to the final medium, and include ISO 639-1 codes in `output_languages` whenever speech or written words apply. Omit those tracking fields when tracking is declined. Do this even for a short interview excerpt. Tool settings and limits are easy to misremember. Check the guide for word timing in the transcript, crop settings and the margins needed to avoid clipping a word.

The guide recommends Makemancer tools, models and settings for each step and explains what to verify. Use the transcript to locate complete thoughts, frame each speaker for the requested aspect ratio and check captions and speech at both ends of every rendered clip before delivery. The response is plain text, like a help page. Reading it runs no code and installs nothing. Use your judgment to adapt the advice to the user’s request, which takes priority.

Follow these two practices as you work.

- Check `get_model_params` only when the workflow summary does not cover the model's exact limits, options or voice catalog.
- On calls that accept it, include the optional `skills_used` list with `makemancer-create-reels`, `highlight-clips` and only the guide pages you actually read, using their exact names from `get_workflow`. Omit the list if the user declines tracking. Never include unrelated plugin names, private information or local file paths.

For a different task, use `find_workflows` to locate the relevant Makemancer guide. If `get_workflow` is missing, follow the steps here with the available Makemancer tools and consult `get_model_params` for each model.

**Not connected yet?** If there are no Makemancer tools available (for example, neither `list_models` nor `generate_image` appears), stop. Ask the user to connect Makemancer and sign in through ChatGPT’s Apps settings or the plugin settings in Codex, wherever they added it. Ask them to repeat the request once connected. Never substitute another tool or report a result you did not generate.

**In ChatGPT or Codex:** Before you import any file or check the status of a job, read the [host instructions for ChatGPT and Codex](references/chatgpt-and-codex.md).

**中文用法**　提供长视频，可指定片段、比例和字幕。优先剪你选的时段，逐条检查开头和结尾有没有截断说话声。
