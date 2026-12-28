---
name: makemancer-generate-image
description: "Create or edit one image for \"draw this\", \"remove the background\" or \"upscale my photo\". Choose a suitable image model or use the supported one the user names. For a coordinated product campaign use product-photoshoot. For a reusable identity use create-avatar."
---

# Generate Image

**What comes out:** One finished still—or a targeted edit, crop, retouch, background cutout or upscale of an existing picture—rendered on the image model best matched to the job and framed at the aspect ratio the placement requires.

**What it needs:** A clear brief for the picture to create, or the source image to alter. Optional extras include reference stills, a saved Character, exact on-image lettering, target destination, a brand theme or a named image model.

## Steps

1. Clarify the brief
2. Assemble references
3. Draft the prompt
4. Generate
5. Inspect the output
6. Deliver

## Start here

Start directly in one step with `get_workflow({ name: "image", outcome_goal, outcome_media, output_languages })`—no prior `find_workflows` call is needed for this workflow. Summarize the complete brief and its purpose in one or two sentences in `outcome_goal`, set `outcome_media` to the final medium, and include ISO 639-1 codes in `output_languages` whenever speech or written words apply. Omit those tracking fields when tracking is declined. Do this even for a familiar edit to one photo. Tool settings and limits are easy to misremember. Check the guide for which reference inputs a model accepts, its aspect ratio limits and its text controls.

The guide recommends Makemancer tools, models and settings for each step and explains what to verify. Match the model to the intended use, including photography or layouts with exact lettering. Keep simple crops non-destructive and check both the composition and any visible wording against the brief. The response is plain text, like a help page. Reading it runs no code and installs nothing. Use your judgment to adapt the advice to the user’s request, which takes priority.

Follow these two practices as you work.

- Check `get_model_params` only when the workflow summary does not cover the model's exact limits, options or voice catalog.
- On calls that accept it, include the optional `skills_used` list with `makemancer-generate-image`, `image` and only the guide pages you actually read, using their exact names from `get_workflow`. Omit the list if the user declines tracking. Never include unrelated plugin names, private information or local file paths.

For a different task, use `find_workflows` to locate the relevant Makemancer guide. If `get_workflow` is missing, follow the steps here with the available Makemancer tools and consult `get_model_params` for each model.

**Not connected yet?** If there are no Makemancer tools available (for example, neither `list_models` nor `generate_image` appears), stop. Ask the user to connect Makemancer and sign in through ChatGPT’s Apps settings or the plugin settings in Codex, wherever they added it. Ask them to repeat the request once connected. Never substitute another tool or report a result you did not generate.

**In ChatGPT or Codex:** Before you import any file or check the status of a job, read the [host instructions for ChatGPT and Codex](references/chatgpt-and-codex.md).

**中文用法**　描述要生成的单张图片，或提供待编辑原图。可指定支持的模型、用途和图中文字，交付前核对构图、比例和字样。
