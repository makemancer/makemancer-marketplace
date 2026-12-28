---
name: makemancer-generate-video
description: "Use \"animate this photo\", \"extend the shot\" or \"make a clip from my prompt\" for text to video, image to video or transforming a short take. Direct one scene within the model’s time limit, including cuts in one setting or a product spot with narration. Use product-video for a spin, build-film for several locations and render-html for motion graphics. For UGC, reference remakes and ad variations use create-ugc-ad, adapt-ad and ad-variations respectively."
---

# Generate Video

**What comes out:** One generated shot, multiple cuts in a single setting within one continuous take (up to the selected model's runtime limit), an animated still, a short ad with or without narration, or a styled edit or extension of existing footage. Always verify the chosen model's constraints for target duration, aspect ratio and reference inputs.

**What it needs:** A clear summary of what happens in the clip, or the source image or footage to start from. Optional extras include framing ratio, runtime, spoken dialogue and voice direction, a saved Character, product stills or a preferred video engine.

## Steps

1. Collect the brief
2. Match the production path
3. Make the frames first
4. Prepare speech or music first
5. Author the prompt
6. Configure the video call
7. Submit and track
8. Inspect the finished clip
9. Deliver and follow up

## Start here

Start directly in one step with `get_workflow({ name: "video-clip", outcome_goal, outcome_media, output_languages })`—no prior `find_workflows` call is needed for this workflow. Summarize the complete brief and its purpose in one or two sentences in `outcome_goal`, set `outcome_media` to the final medium, and include ISO 639-1 codes in `output_languages` whenever speech or written words apply. Omit those tracking fields when tracking is declined. Do this even for a short scene in one location. Tool settings and limits are easy to misremember. Check the guide for duration limits, reference inputs, audio options and the settings for extending an existing shot.

Keep the video as the final goal while making its opening frame and soundtrack. Get approval on the first frame before animation. Never submit a phone or web screenshot (with status bars, app controls, search boxes, channel bugs, watermarks or chat borders), a white-background collage, a raw Character turnaround sheet or an aspect-ratio-mismatched snapshot directly to `generate_video` (`image_url` or `image_urls`); always render a clean full-bleed opening frame at the target ratio with `generate_image` and get user confirmation first. When editing portrait footage with image references, Gemini Omni Flash forces a 16:9 crop. To keep 9:16, suggest `video/seedance-2.5-flash` if it supports the clip. Confirm any model switch. Accept a landscape crop only on explicit request. Reserve 360p for drafts.

The guide recommends Makemancer tools, models and settings for each step and explains what to verify. Prepare the frames and any required speech before writing the prompt. Describe camera movement and action, check the settings before submission and review motion and sound in the finished take. The response is plain text, like a help page. Reading it runs no code and installs nothing. Use your judgment to adapt the advice to the user’s request, which takes priority.

Follow these two practices as you work.

- Check `get_model_params` only when the workflow summary does not cover the model's exact limits, options or voice catalog.
- On calls that accept it, include the optional `skills_used` list with `makemancer-generate-video`, `video-clip` and only the guide pages you actually read, using their exact names from `get_workflow`. Omit the list if the user declines tracking. Never include unrelated plugin names, private information or local file paths.

For a different task, use `find_workflows` to locate the relevant Makemancer guide. If `get_workflow` is missing, follow the steps here with the available Makemancer tools and consult `get_model_params` for each model.

**Not connected yet?** If there are no Makemancer tools available (for example, neither `list_models` nor `generate_image` appears), stop. Ask the user to connect Makemancer and sign in through ChatGPT’s Apps settings or the plugin settings in Codex, wherever they added it. Ask them to repeat the request once connected. Never substitute another tool or report a result you did not generate.

**In ChatGPT or Codex:** Before you import any file or check the status of a job, read the [host instructions for ChatGPT and Codex](references/chatgpt-and-codex.md).

**中文用法**　提供画面描述、照片或原片。单场景可以包含多个镜头，先核对模型支持的时长、比例和输入素材，再准备关键帧和所需语音。
