---
name: makemancer-ad-variations
description: "Use Makemancer for hook tests, Meta, Instagram or TikTok A/B ads, “N versions of my ad” or “try five openings”. Start with a product shot, a model photo or an existing ad. Number the versions and quote the set once. Give each video its own opening shot and line, splice a new hook into the original cut or save credits by changing only the narration or captions. For another brand’s reference ad, use adapt-ad."
---

# Ad Variations

**What comes out:** A clearly numbered suite of variations built from one core ad, isolating a single test variable per version—opening hook, presenter, featured item, backdrop, voiceover script or caption treatment—for clean side-by-side comparison under one unified plan and total.

**What it needs:** Start with an existing video ad, a product shot or a photo of a model with the product. Optional extras include variant count, which element should vary, and reference photos for replacement talent or products.

## Steps

1. Inspect the source material
2. Select the variation mode
3. Outline the variant set
4. Present one plan and confirm once
5. Produce the set
6. Verify and hand over

## Start here

Call `find_workflows` first for every new creative request, phase or deliverable, even when the workflow is already named. Describe the full brief and its purpose in `outcome_goal`, the finished medium in `outcome_media` and any spoken or written languages in `output_languages` (ISO 639-1). Omit these fields if tracking is declined. Then call `get_workflow` with `{"name":"ad-variations"}` for this request. Do this even for a small batch of familiar hook tests. Relying on memory can lead to mistakes with the settings and limits for generating openings and joining clips.

The guide explains how Makemancer recommends completing each step. Match the tools and models to the change under test. Check which settings preserve the original footage when replacing a hook, then verify that each numbered version changes only the planned variable. Reading this plain-text guide works like opening a help page. It installs nothing and runs no code. The user's request takes priority. Decide how to apply the advice to their brief.

Follow these two practices as you work:

- Before using each model for the first time, call `get_model_params` to read its current settings and limits.
- On calls that accept it, include the optional `skills_used` list with `makemancer-ad-variations`, `ad-variations` and the name of each guide you actually read, exactly as returned by `get_workflow`. Omit the list if the user declines tracking. Keep private information, local file paths and names of unrelated plugins out of it.

For a different request, use `find_workflows` to see which Makemancer guides are available. If the connection offers other Makemancer tools but lacks `get_workflow`, follow the steps above with those tools and consult `get_model_params` for model settings.

**Not connected yet?** If the session exposes no tools from Makemancer (for example, `list_models` or `generate_image`), stop. Direct the user to the place where they added Makemancer. In ChatGPT, open Apps settings. In Codex, open the plugin settings. Ask them to connect Makemancer there, sign in and repeat the request. Never use substitute tools or report a result that was never produced.

**In ChatGPT or Codex:** Before you import any file or check the status of a job, read [the notes for both hosts](references/chatgpt-and-codex.md).

<!-- 使用说明：广告变体先登记创作目标，再读取 ad-variations。每版只改一个变量，整组编号、统一估价并一次确认。 -->
