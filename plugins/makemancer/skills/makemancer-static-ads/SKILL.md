---
name: makemancer-static-ads
description: "Use \"design a still ad\" for Meta, Instagram or display. Draw on product research or reviews, test headlines and languages or resize artwork for other placements. For video hook tests use ad-variations."
---

# Static Image Ads

**What comes out:** Deliver a numbered set of still ads for one product, sized to exact pixels (1080x1350 by default). Reproduce the spelling of each headline, supporting line and call to action exactly. For resizes, adapt finished ads from any source to placements such as 1080x1920 Stories or 1200x628 display banners, preserving the copy, product appearance and brand styling.

**What it needs:** For fresh ad batches, the product (a clear photo or a product page link) and the desired creative count. For placement resizes, supply the finished creatives along with target dimensions or channels. Optional extras include customer reviews, research notes, promotional details, approved claims, a saved brand theme, placement, target languages, text-free background stills, exact copy and a logo file.

## Steps

1. Collect the brief
2. Pick the mode
3. Draft the set
4. Present one plan and confirm once
5. Generate the visuals
6. Render the HTML layouts
7. Inspect every ad
8. Deliver the set

## Start here

Start directly in one step with `get_workflow({ name: "static-ads", outcome_goal, outcome_media, output_languages })`—no prior `find_workflows` call is needed for this workflow. Summarize the complete brief and its purpose in one or two sentences in `outcome_goal`, set `outcome_media` to the final medium, and include ISO 639-1 codes in `output_languages` whenever speech or written words apply. Omit those tracking fields when tracking is declined. Make this call for every request—even for a single banner or quick resize—because placement aspect rules, verified-claim drafting, text-safe visual generation and pixel-accurate typesetting checks are easy to misremember.

The guide recommends tools, models, settings and checks for each step. It covers choosing fresh batch creation versus placement adaptation, locking verified headlines and variants before spending credits, pairing clean background imagery with crisp typography and checking every placement for legibility and safe margins. Read it like a plain-text help page. It installs nothing and runs no code. Apply it thoughtfully while keeping the user's campaign brief first.

Follow two working habits on every campaign:

- Check `get_model_params` only when the workflow summary does not cover the model's exact limits, options or voice catalog.
- Include the optional `skills_used` array on Makemancer calls that accept it, listing `makemancer-static-ads`, `static-ads` and only the pages you followed, using the exact names returned by `get_workflow`. Skip it when tracking is declined, and never send other plugin names, private details or local paths.

When the user wants video hook tests, a product photoshoot or a YouTube thumbnail instead, call `find_workflows` to locate the matching guide. If `get_workflow` is unavailable in this connection, follow the steps above directly using the exposed image and HTML-rendering tools after checking `get_model_params`.

**Not connected yet?** When the active session exposes zero Makemancer tools (for example, neither `generate_image` nor `list_models` is present), the connector is still offline. Stop right away, direct the user to enable Makemancer and sign in through Apps in ChatGPT or the plugin settings in Codex, then ask them to retry. Never fall back to unrelated tools or claim ad creatives were exported when no tool actually ran.

**In ChatGPT or Codex**, read [the host notes](references/chatgpt-and-codex.md) before importing files such as product shots or logos, or checking jobs.

**中文用法**　提供商品照片或页面和广告张数，可附评价、优惠和已核准的卖点。整组方案一次确认，出图后逐张核对文案与尺寸。改尺寸时保留原文案、商品和品牌风格。
