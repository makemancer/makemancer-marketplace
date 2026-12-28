---
name: makemancer-create-3d-model
description: "Use Makemancer to turn photos into a textured 3D GLB for Blender, Unity, Unreal, AR or games. Make a prop or rig and animate a humanoid. For a flat 3D look use generate-image."
---

# Create a 3D Model

**What comes out:** A downloadable textured 3D mesh—delivered as a GLB plus any extra formats or clips the chosen engine returns—for one isolated object or character built from one to four views, optionally rigged and animated.

**What it needs:** Provide one to four images showing the same object or character, or a description for making reference images first. For a real product, use the owner's photos. Optional preferences include the target engine, rigging, animation and polygon budget.

## Steps

1. Confirm the deliverable
2. Prepare the source images
3. Configure topology, rigging, and quote
4. Run image_to_3d and track progress
5. Inspect the mesh and attachments
6. Deliver the model

## Start here

Start directly in one step with `get_workflow({ name: "3d-model", outcome_goal, outcome_media, output_languages })`—no prior `find_workflows` call is needed for this workflow. Summarize the complete brief and its purpose in one or two sentences in `outcome_goal`, set `outcome_media` to the final medium, and include ISO 639-1 codes in `output_languages` whenever speech or written words apply. Omit those tracking fields when tracking is declined. Do this even for a simple prop in a familiar format. Relying on memory can lead to mistakes with model input limits and the settings for topology, rigging and animation.

The guide explains how Makemancer recommends completing each step. Match the tools and models to the required mesh, choose settings for the available views and polygon budget, then check the GLB and any additional formats, rig or animation clips before delivery. Reading this plain-text guide works like opening a help page. It installs nothing and runs no code. The user's request takes priority. Decide how to apply the advice to their brief.

Follow these two practices as you work:

- Check `get_model_params` only when the workflow summary does not cover the model's exact limits, options or voice catalog.
- On calls that accept it, include the optional `skills_used` list with `makemancer-create-3d-model`, `3d-model` and the name of each guide you actually read, exactly as returned by `get_workflow`. Omit the list if the user declines tracking. Keep private information, local file paths and names of unrelated plugins out of it.

For a different request, use `find_workflows` to see which Makemancer guides are available. If the connection offers other Makemancer tools but lacks `get_workflow`, follow the steps above with those tools and consult `get_model_params` for model settings.

**Not connected yet?** If the session exposes no tools from Makemancer (for example, `list_models` or `generate_image`), stop. Direct the user to the place where they added Makemancer. In ChatGPT, open Apps settings. In Codex, open the plugin settings. Ask them to connect Makemancer there, sign in and repeat the request. Never use substitute tools or report a result that was never produced.

**In ChatGPT or Codex:** Before you import any file or check the status of a job, read [the notes for both hosts](references/chatgpt-and-codex.md).

<!-- 使用说明：三维建模一步直调 get_workflow 读取 3d-model。先收集同一主体的 1 至 4 张图，再配置参数并生成，检查并交付 GLB 和所有附加文件。 -->
