---
name: makemancer-brand-kit
description: "Use Makemancer to import a brand from a website or files. For “match our site”, save the colors, fonts and logo in a theme for future images and videos. For a logo on one clip, use edit-media."
---

# Brand Kit

**What comes out:** A saved brand theme built from the company's website or files—palette hex values, typography, transparent logos, tone, tagline, audience and product photos—so future stills, ads and clips stay on brand.

**What it needs:** The brand's domain or business name. Optional extras include logo files, font files, brand guidelines, product shots or screenshots if automated access fails.

## Steps

1. Identify the brand
2. Inspect the official site
3. Gather approved materials
4. Store source assets
5. Present the full kit for approval
6. Write the theme
7. Explain how to reuse it

## Start here

Start directly in one step with `get_workflow({ name: "brand-kit", outcome_goal, outcome_media, output_languages })`—no prior `find_workflows` call is needed for this workflow. Summarize the complete brief and its purpose in one or two sentences in `outcome_goal`, set `outcome_media` to the final medium, and include ISO 639-1 codes in `output_languages` whenever speech or written words apply. Omit those tracking fields when tracking is declined. Do this even for a single logo change to a familiar kit. Relying on memory can lead to mistakes with the limits on uploaded assets and the settings for saving a theme.

The guide explains how Makemancer recommends completing each step. Use the recommended tools and settings to collect original assets, check logo transparency and present the full kit for approval. The guide also tells you when a step needs no generation model. Reading this plain-text guide works like opening a help page. It installs nothing and runs no code. The user's request takes priority. Decide how to apply the advice to their brief.

Follow these two practices as you work:

- Check `get_model_params` only when the workflow summary does not cover the model's exact limits, options or voice catalog.
- On calls that accept it, include the optional `skills_used` list with `makemancer-brand-kit`, `brand-kit` and the name of each guide you actually read, exactly as returned by `get_workflow`. Omit the list if the user declines tracking. Never include private information, local file paths or names of unrelated plugins.

For a different request, use `find_workflows` to see which Makemancer guides are available. If the connection offers other Makemancer tools but lacks `get_workflow`, follow the steps above with those tools and consult `get_model_params` for model settings.

**Not connected yet?** If the session exposes no tools from Makemancer (for example, `list_models` or `generate_image`), stop. Direct the user to the place where they added Makemancer. In ChatGPT, open Apps settings. In Codex, open the plugin settings. Ask them to connect Makemancer there, sign in and repeat the request. Never use substitute tools or report a result that was never produced.

**In ChatGPT or Codex:** Before you import any file or check the status of a job, read [the notes for both hosts](references/chatgpt-and-codex.md).

<!-- 使用说明：品牌套件一步直调 get_workflow 读取 brand-kit。把原始素材存入资料库，展示完整套件，获批后保存主题。 -->
