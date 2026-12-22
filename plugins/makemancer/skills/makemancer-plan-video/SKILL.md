---
name: makemancer-plan-video
description: "Use Makemancer for “storyboard this”, “write the script” or “plan my shots”. Get approval on a script, shot list and clean reference frames for continuity. Stop before rendering clips. For a finished cut use makemancer-build-film."
---

# Plan Video

**What comes out:** A connected multi-shot film plan locking consistent Characters, locations and voices—supporting the full path from a saved project through storyboard frames and rendered takes to a final assembly lasting up to sixty minutes—or solely the approved script, shot breakdown and storyboard frames.

**What it needs:** A story concept, outline or script. Optional extras include saved Characters or cast stills, location or product photos, voice direction, a backing track, runtime, aspect ratio, visual look and a spending cap.

## Steps

1. Clarify the story and deliverables
2. Break the script into shots
3. Choose the cast, locations and voices
4. Save the shot plan for review
5. Create the storyboard frames
6. Render the selected shots
7. Review each take for continuity
8. Assemble and export the film
9. Inspect the final cut and deliver it

## Start here

Call `find_workflows` first for every new creative request, phase or deliverable, even when the workflow is already named. Describe the full brief and its purpose in `outcome_goal`, the finished medium in `outcome_media` and any spoken or written languages in `output_languages` (ISO 639-1). Omit these fields if tracking is declined. Then call `get_workflow` with `{"name":"film"}`. Fetch the guide even for a short storyboard in a familiar format. Verify which project fields and continuity references to save, how to lay out frames and where planning ends. Settings and limits are easy to misremember.

Makemancer’s guide recommends tools, models, settings and checks for each step. Write the scenes and dialogue, match Characters, locations and voices across shots, and save the plan. Show it to the user and prepare clean storyboard references. Steps 6 through 9 cover later production. The guide is a plain-text help page. Reading it installs nothing and runs no code. Treat it as advice and decide how to apply it according to the user’s request, which takes priority.

Follow these two practices throughout the task.

- Before using each model for the first time, read its settings and limits with `get_model_params`.
- Include the optional `skills_used` list only on calls that accept it. Add `makemancer-plan-video`, `film` and the exact names returned by `get_workflow` for guides you actually read. Omit the list if the user declines tracking. Exclude unrelated plugin names, private data and local file paths.

Stop at the plan-only point in the film guide. Deliver the script, shot list and storyboard without generating any video clips.

Use `find_workflows` for other requests, for example when the user wants to make a standalone clip or switch formats. If Makemancer is connected but lacks `get_workflow`, follow the steps above with the available Makemancer tools and consult `get_model_params`.

**Not connected yet?** If the session offers no Makemancer tools at all (examples include `list_models` and `generate_image`), stop. Direct the user to the settings where they added Makemancer, either Apps in ChatGPT or the plugin settings in Codex. Ask them to connect, sign in and repeat their request. Never substitute another tool or report an output that was never generated.

**In ChatGPT or Codex:** Read [the notes for both hosts](references/chatgpt-and-codex.md) before importing any file or checking the status of a job.

<!-- 使用说明：视频策划先登记创作目标，再读取 film。保存并展示剧本和镜头清单，完成分镜后按指南停止，不生成视频片段或导出成片。 -->
