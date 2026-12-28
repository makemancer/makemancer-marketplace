---
name: makemancer-faceless-video
description: "Use \"make a faceless Short\" for a narrated history video, explainer, story or what-if scenario. Illustrate the voiceover with whiteboard drawings, stick figures, paper cutouts or storybook art. For an on-camera host use talking-head-reel."
---

# Faceless Narrated Video

**What comes out:** A narrator tells the story through drawings, with no presenter on screen. Keep a consistent illustration style for one to three minutes in 16:9 or 9:16. Alternatively, answer a single "what if…" or "why does…" question in a vertical short lasting 45 to 60 seconds, drawing every frame in code.

**What it needs:** A topic, central question or finished script. Optional extras include runtime, aspect ratio, drawn style, narrator voice, language, captions, backing music and facts or sources to draw on.

## Steps

1. Choose the format and gather the brief

## Start here

Start directly in one step with `get_workflow({ name: "faceless-video", outcome_goal, outcome_media, output_languages })`—no prior `find_workflows` call is needed for this workflow. Summarize the complete brief and its purpose in one or two sentences in `outcome_goal`, set `outcome_media` to the final medium, and include ISO 639-1 codes in `output_languages` whenever speech or written words apply. Omit those tracking fields when tracking is declined. Do this even for a single short question. Tool settings and limits are easy to misremember. Check the guide for the differences in format, timing limits and narration settings between the two styles.

The guide recommends Makemancer tools, models and settings for each step and explains what to verify. Follow the visual-medium boundary: anything involving characters, concrete scenes, or a drawn or handcrafted art style—from whiteboard, stick-figure and flat 2D to cut-paper, storybook, collage or a custom look—runs on the `illustrated` image-and-video pipeline (`generate_image` + `generate_video`); never route illustrated or character narratives to coded renderers (`render_html_video`, `create_video_box` or `run_video_box_agent`). Reserve coded motion strictly for typography, charts, UI demos or unillustrated `what-if-short` curiosity explainers, verifying facts and syncing visuals to the voiceover. The response is plain text, like a help page. Reading it runs no code and installs nothing. Use your judgment to adapt the advice to the user’s request, which takes priority.

Follow these two practices as you work.

- Check `get_model_params` only when the workflow summary does not cover the model's exact limits, options or voice catalog.
- On calls that accept it, include the optional `skills_used` list with `makemancer-faceless-video`, `faceless-video` and only the guide pages you actually read, using their exact names from `get_workflow`. Omit the list if the user declines tracking. Never include unrelated plugin names, private information or local file paths.

For a different task, use `find_workflows` to locate the relevant Makemancer guide. If `get_workflow` is missing, follow the steps here with the available Makemancer tools and consult `get_model_params` for each model.

**Not connected yet?** If there are no Makemancer tools available (for example, neither `list_models` nor `generate_image` appears), stop. Ask the user to connect Makemancer and sign in through ChatGPT’s Apps settings or the plugin settings in Codex, wherever they added it. Ask them to repeat the request once connected. Never substitute another tool or report a result you did not generate.

**In ChatGPT or Codex:** Before you import any file or check the status of a job, read the [host instructions for ChatGPT and Codex](references/chatgpt-and-codex.md).

**中文用法**　提供主题、问题或完整脚本。长版用统一画风配旁白，竖屏短版围绕一个问题核实答案，再用代码绘制每一帧。
