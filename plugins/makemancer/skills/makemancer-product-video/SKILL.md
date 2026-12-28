---
name: makemancer-product-video
description: "Use \"spin my product\" for a listing, ad or social reveal from a product photo. Orbit the camera, float the item or add light sweeps and liquid effects. For a creator-led demo use makemancer-create-ugc-ad."
---

# Product Video

**What comes out:** A crisp 5-to-8-second wordless product clip built from one real product photo, showcasing a single focused camera path or visual effect—such as a smooth spin, push-in, floating reveal, light sweep or liquid motion.

**What it needs:** A clear photo of the actual product. Optional extras include preferred camera moves or effects, vertical or widescreen orientation and whether to include sound.

## Steps

1. Collect the photo and write the product sentence
2. Select the moves
3. Build the start frame
4. Animate the moves
5. Review each rendered clip
6. Deliver the results

## Start here

Start directly in one step with `get_workflow({ name: "product-video", outcome_goal, outcome_media, output_languages })`—no prior `find_workflows` call is needed for this workflow. Summarize the complete brief and its purpose in one or two sentences in `outcome_goal`, set `outcome_media` to the final medium, and include ISO 639-1 codes in `output_languages` whenever speech or written words apply. Omit those tracking fields when tracking is declined. Fetch the guide even for a familiar turntable shot. Check the model’s duration limits, which camera settings suit the move and how to stage the opening frame without obscuring the label. Settings and limits are easy to misremember.

Makemancer’s guide recommends tools, models, settings and checks for each step. Keep the product shape and label accurate in the opening still. Choose one move or effect, such as a push-in or liquid reveal, and inspect each clip for distortion. The guide is a plain-text help page. Reading it installs nothing and runs no code. Treat it as advice and decide how to apply it according to the user’s request, which takes priority.

Follow these two practices throughout the task.

- Check `get_model_params` only when the workflow summary does not cover the model's exact limits, options or voice catalog.
- Include the optional `skills_used` list only on calls that accept it. Add `makemancer-product-video`, `product-video` and the exact names returned by `get_workflow` for guides you actually read. Omit the list if the user declines tracking. Exclude unrelated plugin names, private data and local file paths.

Use `find_workflows` for other requests, for example when the user wants to make a creator-led demo, several hooks or a multi-shot ad. If Makemancer is connected but lacks `get_workflow`, follow the steps above with the available Makemancer tools and consult `get_model_params`.

**Not connected yet?** If the session offers no Makemancer tools at all (examples include `list_models` and `generate_image`), stop. Direct the user to the settings where they added Makemancer, either Apps in ChatGPT or the plugin settings in Codex. Ask them to connect, sign in and repeat their request. Never substitute another tool or report an output that was never generated.

**In ChatGPT or Codex:** Read [the notes for both hosts](references/chatgpt-and-codex.md) before importing any file or checking the status of a job.

<!-- 使用说明：商品视频一步直调 get_workflow 读取 product-video。根据实拍图确定外观和首帧，每条 5 至 8 秒的无台词短片只做一个运镜或特效，逐条检查变形。 -->
