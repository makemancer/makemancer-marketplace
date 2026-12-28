---
name: makemancer-render-html
description: "Use Makemancer only for supplied HTML, explicit requests to render HTML, CSS or HyperFrames, or motion graphics such as animated titles, kinetic type or a designed explainer. Examples include “render my HTML”, “turn this CSS layout into a PNG”, “export my HyperFrames code to video” or “animate the headline”. To edit a saved project or see a live preview use makemancer-video-box. For filmed scenes use makemancer-generate-video."
---

# Render HTML

**What comes out:** A pixel-accurate PNG produced via `render_html_image` at the requested pixel dimensions, a video rendered via `render_html_video` from supplied HTML or a HyperFrames project ZIP, or custom motion graphics authored from a brief by `run_video_box_agent`—opening in an editable live preview card that the user can export on demand.

**What it needs:** The exact on-screen wording, pixel dimensions and—for animated output—target length. Optional extras include supplied HTML or a HyperFrames project ZIP, footage, stills, audio tracks, logos, a saved brand theme or a script.

## Steps

1. Confirm this is the right route
2. Collect inputs
3. Choose the rendering tool
4. Video authored by the agent
5. Video rendered from your own HTML
6. Inspect the render
7. Wrap up

For video, pick one route at step 3. In step 4, have the agent build the project from the brief and preview it. Alternatively, use step 5 to render the supplied HTML or ZIP directly. Check the preview or rendered file in step 6. In step 7, export the editable project only on request.

## Start here

Start directly in one step with `get_workflow({ name: "motion-graphics", outcome_goal, outcome_media, output_languages })`—no prior `find_workflows` call is needed for this workflow. Summarize the complete brief and its purpose in one or two sentences in `outcome_goal`, set `outcome_media` to the final medium, and include ISO 639-1 codes in `output_languages` whenever speech or written words apply. Omit those tracking fields when tracking is declined. Fetch the guide even for a familiar title animation or a single PNG. Verify which renderer accepts the supplied files, how to package HyperFrames assets and which preview and export controls apply. Settings and limits are easy to misremember.

For `run_video_box_agent`, supply the brief as `prompt` and any supporting files as `reference_assets`. Start from a ZIP using `project_asset_id` or `project_url`. Use the returned `cloud_project_id` as `job_id` for `check_job` or as `project_id` for the next edit.

Makemancer’s guide recommends tools, models, settings and checks for each step. Respect the visual-medium division: coded renderers (`render_html_video`, `create_video_box`, `run_video_box_agent`) handle typography, data visuals, UI demos, user-supplied HTML/CSS/HyperFrames, WebGL/Three.js scenes and unillustrated `what-if-short` explainers—never use them for 3D, photorealistic, talking-head or anime character narratives, scenic storytelling or any drawn art medium (whiteboard, stick-figure, flat 2D, cut-paper, storybook, collage or custom illustration), which belong on `video-clip`, `film`, `talking-head-reel` or `faceless-video`’s `illustrated` image-and-video pipeline. Never embed a saved Character turnaround sheet in HTML `<img>` layers to fake character acting, never fake full-bleed `9:16` vertical video with blurred background fill or black bars around `16:9` media, and when credits fall short for AI video, report the shortfall clearly and pause rather than downgrading into HTML or a Draft export. Check that the exact wording, typography and dimensions survive rendering. For animation, also check the timing in the preview or exported file. The guide is a plain-text help page. Reading it installs nothing and runs no code. Treat it as advice and decide how to apply it according to the user’s request, which takes priority.

Follow these two practices throughout the task.

- Check `get_model_params` only when the workflow summary does not cover the model's exact limits, options or voice catalog.
- Include the optional `skills_used` list only on calls that accept it. Add `makemancer-render-html`, `motion-graphics` and the exact names returned by `get_workflow` for guides you actually read. Omit the list if the user declines tracking. Exclude unrelated plugin names, private data and local file paths.

Use `find_workflows` for other requests, for example when the user wants to open a named Video Box project, edit a live preview or create filmed footage. If Makemancer is connected but lacks `get_workflow`, follow the steps above with the available Makemancer tools and consult `get_model_params`.

**Not connected yet?** If the session offers no Makemancer tools at all (examples include `list_models` and `generate_image`), stop. Direct the user to the settings where they added Makemancer, either Apps in ChatGPT or the plugin settings in Codex. Ask them to connect, sign in and repeat their request. Never substitute another tool or report an output that was never generated.

**In ChatGPT or Codex:** Read [the notes for both hosts](references/chatgpt-and-codex.md) before importing any file or checking the status of a job.

<!-- 使用说明：网页渲染一步直调 get_workflow 读取 motion-graphics。静态布局导出 PNG。视频按输入二选一，由代理依简报制作并预览，或直接渲染 HTML 或 ZIP。检查后按需导出可编辑项目。 -->
