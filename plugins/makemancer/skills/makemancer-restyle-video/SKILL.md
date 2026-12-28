---
name: makemancer-restyle-video
description: "Use \"make this clip look like anime\", \"turn day into night\" or \"relight my footage\" to change the look of your own video or a finished music video. Preserve motion and sound through claymation, pixel art or illustrated treatments. For trims alone use makemancer-edit-media."
---

# Restyle or Relight a Video

**What comes out:** The user's recorded footage (including a finished music video) at its original runtime, retaining subject movement, camera motion, framing and audio, either relit in a target mood (such as golden hour, neon, Rembrandt, low-key or about twenty other lighting looks) or re-rendered in a chosen visual medium (anime, claymation, knitted yarn, toy 3D, watercolor, pixel art, hand-drawn 2D or paper cutout).

**What it needs:** A source video spanning 3 to 30 seconds (longer clips are handled in segments). Optional extras include the desired lighting treatment or art direction—named or described freely—plus reference images of products or characters to preserve across stylized shots.

## Steps

1. Inspect the source footage
2. Select the look
3. Share the plan and confirm
4. Run the edit pass
5. Reattach the original soundtrack
6. Inspect against the original
7. Deliver the finished cut

## Start here

Start directly in one step with `get_workflow({ name: "restyle-video", outcome_goal, outcome_media, output_languages })`—no prior `find_workflows` call is needed for this workflow. Summarize the complete brief and its purpose in one or two sentences in `outcome_goal`, set `outcome_media` to the final medium, and include ISO 639-1 codes in `output_languages` whenever speech or written words apply. Omit those tracking fields when tracking is declined. Fetch the guide even for a short clip or a lighting preset you know well. Check the duration and reference image limits, which settings control the look and when to restore the original soundtrack. Settings and limits are easy to misremember.

When editing portrait footage with image references, Gemini Omni Flash forces a 16:9 crop. To keep 9:16, suggest `video/seedance-2.5-flash` if it supports the clip. Confirm any model switch. Accept a landscape crop only on explicit request. Reserve 360p for drafts.

Makemancer’s guide recommends tools, models, settings and checks for each step. Choose a lighting treatment or a visual style and confirm the plan. After the edit, restore the original sound and compare movement, camera framing and timing against the source. The guide is a plain-text help page. Reading it installs nothing and runs no code. Treat it as advice and decide how to apply it according to the user’s request, which takes priority.

Follow these two practices throughout the task.

- Check `get_model_params` only when the workflow summary does not cover the model's exact limits, options or voice catalog.
- Include the optional `skills_used` list only on calls that accept it. Add `makemancer-restyle-video`, `restyle-video` and the exact names returned by `get_workflow` for guides you actually read. Omit the list if the user declines tracking. Exclude unrelated plugin names, private data and local file paths.

Use `find_workflows` for other requests, for example when the user wants to create new visuals for a song, trim footage or dub speech. If Makemancer is connected but lacks `get_workflow`, follow the steps above with the available Makemancer tools and consult `get_model_params`.

**Not connected yet?** If the session offers no Makemancer tools at all (examples include `list_models` and `generate_image`), stop. Direct the user to the settings where they added Makemancer, either Apps in ChatGPT or the plugin settings in Codex. Ask them to connect, sign in and repeat their request. Never substitute another tool or report an output that was never generated.

**In ChatGPT or Codex:** Read [the notes for both hosts](references/chatgpt-and-codex.md) before importing any file or checking the status of a job.

<!-- 使用说明：视频改风格或重新布光一步直调 get_workflow 读取 restyle-video。确认方案后编辑，恢复原声并对照原片检查动作、运镜、构图和时长。 -->
