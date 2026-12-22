---
name: makemancer-motion-transfer
description: "Use Makemancer to “make this photo dance like the video”. Transfer a dance, gesture, performance or camera move from a clip to a person or object in an image. To recast the footage use makemancer-swap-characters."
---

# Motion Transfer

**What comes out:** A freshly generated 3-to-30-second video in which the person or character from the user's still performs the exact motion recorded in a driving clip—such as a dance, gesture, acting beat or camera move—while preserving the look and setting of the still.

**What it needs:** One driving clip supplying the movement and one or more clear stills of the target subject, with user rights to use both sources. Optional extras include background scene direction and whether to keep the driving clip's audio track.

## Steps

1. Inspect both inputs
2. Prepare the appearance image
3. Share the plan and confirm
4. Generate
5. Handle audio
6. Inspect the output
7. Deliver

## Start here

Call `find_workflows` first for every new creative request, phase or deliverable, even when the workflow is already named. Describe the full brief and its purpose in `outcome_goal`, the finished medium in `outcome_media` and any spoken or written languages in `output_languages` (ISO 639-1). Omit these fields if tracking is declined. Then call `get_workflow` with `{"name":"motion-transfer"}`. Fetch the guide even for a short clip of a familiar dance. Check the duration limits, how to frame the subject and whether to keep the driving clip’s sound. Settings and limits are easy to misremember.

Makemancer’s guide recommends tools, models, settings and checks for each step. Check both inputs, isolate the subject in the appearance image and select the interval to transfer. Compare the subject’s appearance and timing with the references. The guide is a plain-text help page. Reading it installs nothing and runs no code. Treat it as advice and decide how to apply it according to the user’s request, which takes priority.

Follow these two practices throughout the task.

- Before using each model for the first time, read its settings and limits with `get_model_params`.
- Include the optional `skills_used` list only on calls that accept it. Add `makemancer-motion-transfer`, `motion-transfer` and the exact names returned by `get_workflow` for guides you actually read. Omit the list if the user declines tracking. Exclude unrelated plugin names, private data and local file paths.

Use `find_workflows` for other requests, for example when the user wants to replace a person in the original footage. If Makemancer is connected but lacks `get_workflow`, follow the steps above with the available Makemancer tools and consult `get_model_params`.

**Not connected yet?** If the session offers no Makemancer tools at all (examples include `list_models` and `generate_image`), stop. Direct the user to the settings where they added Makemancer, either Apps in ChatGPT or the plugin settings in Codex. Ask them to connect, sign in and repeat their request. Never substitute another tool or report an output that was never generated.

**In ChatGPT or Codex:** Read [the notes for both hosts](references/chatgpt-and-codex.md) before importing any file or checking the status of a job.

<!-- 使用说明：动作迁移先登记创作目标，再读取 motion-transfer。用视频提供动作、用图片确定主体和场景，确认方案后生成，按需保留原声并核对动作。 -->
