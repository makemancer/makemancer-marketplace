---
name: makemancer-create-ugc-ad
description: "Use \"make a UGC ad\" for a scripted vertical testimonial, creator demo, unboxing or problem-solution story. Show a creator using and discussing the product across several shots in a social video. For a product-only reveal use product-video."
---

# Create UGC Ad

**What comes out:** A vertical creator-style product spot, running 8 to 45 seconds, showing a relatable host demonstrating and talking through the product in their own space, as a customer might film it on a phone.

**What it needs:** A clear product photo or product link. Optional additions include a presenter photo or saved Character, a draft script, approved product claims, desired runtime and spoken language.

## Steps

1. Collect the brief
2. Select the format
3. Lock the product and creator
4. Structure clip lengths
5. Draft the script
6. Build storyboard strips
7. Render the clips
8. Verify every clip
9. Assemble and deliver

## Start here

Start directly in one step with `get_workflow({ name: "ugc-ad", outcome_goal, outcome_media, output_languages })`—no prior `find_workflows` call is needed for this workflow. Summarize the complete brief and its purpose in one or two sentences in `outcome_goal`, set `outcome_media` to the final medium, and include ISO 639-1 codes in `output_languages` whenever speech or written words apply. Omit those tracking fields when tracking is declined. Do this even for a familiar unboxing format. Tool settings and limits are easy to misremember. Check the guide for clip length limits, storyboard timing and how much dialogue each shot can accommodate.

The guide recommends Makemancer tools, models and settings for each step and explains what to verify. Keep the product and creator consistent. Draw a storyboard strip for each clip, fit its lines to the available time, then generate and check each clip before assembling the ad. The response is plain text, like a help page. Reading it runs no code and installs nothing. Use your judgment to adapt the advice to the user’s request, which takes priority.

Follow these two practices as you work.

- Check `get_model_params` only when the workflow summary does not cover the model's exact limits, options or voice catalog.
- On calls that accept it, include the optional `skills_used` list with `makemancer-create-ugc-ad`, `ugc-ad` and only the guide pages you actually read, using their exact names from `get_workflow`. Omit the list if the user declines tracking. Never include unrelated plugin names, private information or local file paths.

For a different task, use `find_workflows` to locate the relevant Makemancer guide. If `get_workflow` is missing, follow the steps here with the available Makemancer tools and consult `get_model_params` for each model.

**Not connected yet?** If there are no Makemancer tools available (for example, neither `list_models` nor `generate_image` appears), stop. Ask the user to connect Makemancer and sign in through ChatGPT’s Apps settings or the plugin settings in Codex, wherever they added it. Ask them to repeat the request once connected. Never substitute another tool or report a result you did not generate.

**In ChatGPT or Codex:** Before you import any file or check the status of a job, read the [host instructions for ChatGPT and Codex](references/chatgpt-and-codex.md).

**中文用法**　提供商品图或链接，可附出镜人照片、脚本和已核准的卖点。每段先画分镜，逐段生成、检查后再合成竖屏广告。
