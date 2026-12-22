---
name: makemancer-product-photoshoot
description: "Use \"shoot a set for my store\" for consistent ecommerce packshots, lifestyle scenes or launch campaign images. Match packaging, colors and branding across views. For a single retouch use makemancer-generate-image."
---

# Product Photoshoot

**What comes out:** A coordinated gallery of four to six campaign-ready product visuals built from the user's real product photo—or one targeted preset image such as a hero still, overhead flat lay or callout benefits card.

**What it needs:** A clear photo of the actual product. Optional extras include specific shot types, framing ratio, a saved brand theme and the exact copy for any text card.

## Steps

1. Acquire and inspect the product photo
2. Draft the product sentence
3. Select the shot list
4. Unify visual direction across sets
5. Generate
6. Audit every render against the original photo
7. Deliver

## Start here

Call `find_workflows` first for every new creative request, phase or deliverable, even when the workflow is already named. Describe the full brief and its purpose in `outcome_goal`, the finished medium in `outcome_media` and any spoken or written languages in `output_languages` (ISO 639-1). Omit these fields if tracking is declined. Then call `get_workflow` with `{"name":"product-photoshoot"}`. Fetch the guide even for one familiar hero shot. Verify which shot presets to use, how to keep lighting consistent and what to check on the packaging and label. Settings and limits are easy to misremember.

Makemancer’s guide recommends tools, models, settings and checks for each step. Describe the product’s proportions and printed details once. Choose the views, use one palette and lighting setup across the set, then compare each image with the product photo. The guide is a plain-text help page. Reading it installs nothing and runs no code. Treat it as advice and decide how to apply it according to the user’s request, which takes priority.

Follow these two practices throughout the task.

- Before using each model for the first time, read its settings and limits with `get_model_params`.
- Include the optional `skills_used` list only on calls that accept it. Add `makemancer-product-photoshoot`, `product-photoshoot` and the exact names returned by `get_workflow` for guides you actually read. Omit the list if the user declines tracking. Exclude unrelated plugin names, private data and local file paths.

Use `find_workflows` for other requests, for example when the user wants to retouch a single image or animate a product reel. If Makemancer is connected but lacks `get_workflow`, follow the steps above with the available Makemancer tools and consult `get_model_params`.

**Not connected yet?** If the session offers no Makemancer tools at all (examples include `list_models` and `generate_image`), stop. Direct the user to the settings where they added Makemancer, either Apps in ChatGPT or the plugin settings in Codex. Ask them to connect, sign in and repeat their request. Never substitute another tool or report an output that was never generated.

**In ChatGPT or Codex:** Read [the notes for both hosts](references/chatgpt-and-codex.md) before importing any file or checking the status of a job.

<!-- 使用说明：商品组图先登记创作目标，再读取 product-photoshoot。根据实拍图写出商品描述，统一配色和布光，逐张核对包装及标签。可选单张预设或 4 至 6 张组图。 -->
