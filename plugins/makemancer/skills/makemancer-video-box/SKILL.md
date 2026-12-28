---
name: makemancer-video-box
description: "Use Makemancer Video Box to create, reopen, edit, remix or export a project. For “open my Video Box”, “remix this” or “edit the timeline”, revise a HyperFrames video with live preview or build from footage, supplied HTML or a project ZIP. For a one-off code render use makemancer-render-html."
---

# Video Box

**What comes out:** A saved HyperFrames project the user can keep editing. The live preview card lets them inspect scenes, listen to audio and export a draft or finished video.

**What it needs:** A creative brief, footage, supplied HTML, a project ZIP or a saved project. Ask about dimensions, runtime or extra media only if the answer changes the composition.

## Steps

1. Start, copy or restore the project
2. Bring media assets in
3. Author the composition
4. Check frames and audio tracks
5. Preview live in chat
6. Export and verify
7. Deliver

## Start here

Start directly in one step with `get_workflow({ name: "video-box", outcome_goal, outcome_media, output_languages })`—no prior `find_workflows` call is needed for this workflow. Summarize the complete brief and its purpose in one or two sentences in `outcome_goal`, set `outcome_media` to the final medium, and include ISO 639-1 codes in `output_languages` whenever speech or written words apply. Omit those tracking fields when tracking is declined. Use the returned guide for instructions on finding saved projects, editing the timeline, previewing changes and exporting from the card. If the video agent should build or revise a composition from a brief, read `motion-graphics` before calling `run_video_box_agent`. Choose `makemancer-render-html` when the user wants their HTML or zipped project rendered exactly as supplied.

For `run_video_box_agent`, supply the brief as `prompt` and any supporting files as `reference_assets`. Start from a ZIP using `project_asset_id` or `project_url`. Use the returned `cloud_project_id` as `job_id` for `check_job` or as `project_id` for the next edit. Keep the visual-medium boundary: Video Box and coded motion tools serve typography, charts, UI walkthroughs, supplied HTML/CSS/HyperFrames, WebGL/Three.js scenes and unillustrated `what-if-short` pieces—never send 3D, photorealistic, talking-head, anime or illustrated character narratives (hand-drawn, whiteboard, stick-figure, flat 2D, cut-paper, storybook or custom visual media) into `render_html_video`, `create_video_box` or `run_video_box_agent`; route those to `video-clip`, `film`, `talking-head-reel` or `faceless-video` (`illustrated` pipeline). Never paste a saved Character turnaround sheet into HTML `<img>` elements to fake character motion, never fake full-bleed `9:16` vertical video with blurred bands or letterbox bars around `16:9` stills, and if credits fall short for an AI video, report the exact required credits and shortfall and pause instead of downgrading into Video Box or a Draft export.

- Check `get_model_params` only when the workflow summary does not cover the model's exact limits, options or voice catalog.
- When a call accepts `skills_used`, include `makemancer-video-box`, the `video-box` workflow and the guides actually followed for that call. Leave out the field if the user declines tracking.
- If the desired outcome changes, use `find_workflows` to locate the new workflow.

If `get_workflow` is unavailable, follow the steps here with the available Video Box tools. Find saved projects with `list_video_boxes` and open one with `create_video_box` using its `project_id`. Add `copy: true` to preserve an approved cut. Use `create_video_box({ restore: true })` for the most recent deletion within seven days or include `project_id` to recover a specific deleted project.

For read-only access to `index.html`, supply `project_id` to `video_box_exec` and set `command` to `list`, `inspect` or `read`. Shell commands, builds and installs are unavailable. Review the full composition with `review_video_box` before showing the saved revision with `show_video_box`. Reuse a finished export from the card to avoid rendering it twice.

**Not connected yet?** If the session has no Makemancer tools, including `list_models` and `generate_image`, stop and ask the user to connect Makemancer. Have them sign in through the Apps settings in ChatGPT or the plugin settings in Codex, wherever they added it, and repeat their request. Never substitute another service or claim a preview or export exists without a real result.

**In ChatGPT or Codex**, read [the host notes](references/chatgpt-and-codex.md) before importing any file, including archives and footage, or checking a job.

**中文用法**　可从素材、HTML、项目 ZIP 或已保存的项目开始。要保留原版，先复制再改。检查时间线和声画后展示实时预览，用户要求导出时再交付草稿或成片。
