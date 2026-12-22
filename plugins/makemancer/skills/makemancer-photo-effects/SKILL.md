---
name: makemancer-photo-effects
description: "Use Makemancer for a short video effect from a photo, like “put me in a snow globe” or “add northern lights”. Choose a holiday, New Year or filter preset. For custom camera moves use makemancer-generate-video."
---

# Photo Effect Video

**What comes out:** A short vertical 6-to-8-second effect clip crafted from one portrait of a person, placing them inside a seasonal, holiday or fantasy setting while an animated transformation unfolds around them—including an eight-preset winter holiday collection.

**What it needs:** One clear portrait of an adult—either the user themselves or someone who gave consent. Optional extras include the desired preset name, clip length and whether to keep silence or add ambient audio.

## Steps

1. Check the portrait
2. Create the start frame
3. Render the video
4. Inspect and deliver

Compare the face in the opening frame with the portrait before animating it.

## Start here

Call `find_workflows` first for every new creative request, phase or deliverable, even when the workflow is already named. Describe the full brief and its purpose in `outcome_goal`, the finished medium in `outcome_media` and any spoken or written languages in `output_languages` (ISO 639-1). Omit these fields if tracking is declined. Then call `get_workflow` with `{"name":"photo-effects"}`. Fetch the guide even for a single holiday filter you know well. Check the limits on clip length, the preset’s image and motion settings and the likeness of the face in the starting frame. Settings and limits are easy to misremember.

Makemancer’s guide recommends tools, models, settings and checks for each step. Check consent and portrait clarity, then compare the face in the opening frame with the photo. Animate the selected effect and check that the person remains recognizable throughout the clip. The guide is a plain-text help page. Reading it installs nothing and runs no code. Treat it as advice and decide how to apply it according to the user’s request, which takes priority.

Follow these two practices throughout the task.

- Before using each model for the first time, read its settings and limits with `get_model_params`.
- Include the optional `skills_used` list only on calls that accept it. Add `makemancer-photo-effects`, `photo-effects` and the exact names returned by `get_workflow` for guides you actually read. Omit the list if the user declines tracking. Exclude unrelated plugin names, private data and local file paths.

Use `find_workflows` for other requests, for example when the user wants to direct a custom camera move or stage a scene beyond the portrait presets. If Makemancer is connected but lacks `get_workflow`, follow the steps above with the available Makemancer tools and consult `get_model_params`.

**Not connected yet?** If the session offers no Makemancer tools at all (examples include `list_models` and `generate_image`), stop. Direct the user to the settings where they added Makemancer, either Apps in ChatGPT or the plugin settings in Codex. Ask them to connect, sign in and repeat their request. Never substitute another tool or report an output that was never generated.

**In ChatGPT or Codex:** Read [the notes for both hosts](references/chatgpt-and-codex.md) before importing any file or checking the status of a job.

<!-- 使用说明：照片特效先登记创作目标，再读取 photo-effects。只用本人或已同意的成年人的清晰照片，首帧核对相貌后再生成 6 至 8 秒竖屏视频。 -->
