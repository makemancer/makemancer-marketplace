---
name: makemancer-build-film
description: "Use Makemancer for “make a short film”, stories, launch ads or explainers spanning locations or needing several clips. Review a shot plan, build storyboards, generate clips, save takes and export the cut. For storyboards alone choose makemancer-plan-video. Use makemancer-generate-video when one take or scene fits the model."
---

# Build Film

**What comes out:** A cohesive multi-scene film keeping consistent Characters, settings and voices across connected shots—from a saved plan through storyboard frames and alternate takes to an exported cut up to an hour long—or solely the script, shot list and storyboards if requested.

**What it needs:** A story idea, outline or script. Helpful optional inputs include saved Characters or cast photos, location or product references, voices, a backing track, runtime, aspect ratio, visual look and spending cap.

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

Call `find_workflows` first for every new creative request, phase or deliverable, even when the workflow is already named. Describe the full brief and its purpose in `outcome_goal`, the finished medium in `outcome_media` and any spoken or written languages in `output_languages` (ISO 639-1). Omit these fields if tracking is declined. Then call `get_workflow` with `{"name":"film"}` for this request. Do this even for a short sequence in a familiar setting. Relying on memory can lead to mistakes with model limits, shot settings and timeline controls.

The guide explains how Makemancer recommends completing each step. Choose tools, models and settings for each shot, save the takes and check every clip against the storyboard for continuity of cast, place and voice. Review the exported cut before delivery. Reading this plain-text guide works like opening a help page. It installs nothing and runs no code. The user's request takes priority. Decide how to apply the advice to their brief.

Follow these two practices as you work:

- Before using each model for the first time, call `get_model_params` to read its current settings and limits.
- On calls that accept it, include the optional `skills_used` list with `makemancer-build-film`, `film` and the name of each guide you actually read, exactly as returned by `get_workflow`. Omit the list if the user declines tracking. Keep private information, local file paths and names of unrelated plugins out of it.

For a different request, use `find_workflows` to see which Makemancer guides are available. If the connection offers other Makemancer tools but lacks `get_workflow`, follow the steps above with those tools and consult `get_model_params` for model settings.

**Not connected yet?** If the session exposes no tools from Makemancer (for example, `list_models` or `generate_image`), stop. Direct the user to the place where they added Makemancer. In ChatGPT, open Apps settings. In Codex, open the plugin settings. Ask them to connect Makemancer there, sign in and repeat the request. Never use substitute tools or report a result that was never produced.

**In ChatGPT or Codex:** Before you import any file or check the status of a job, read [the notes for both hosts](references/chatgpt-and-codex.md).

<!-- 使用说明：多镜头影片先登记创作目标，再读取 film。保存并展示计划，再做分镜、生成和逐条检查镜头，导出后复核。仅需分镜时在该阶段结束。 -->
