---
name: makemancer-adapt-ad
description: "Use Makemancer for \"this but for my product\" or \"copy the pacing of this spot\". Take a reference ad file or a TikTok, Instagram or YouTube link, identify each beat and rebuild the structure around the user's product. To test several openings on your own cut, use ad-variations."
---

# Adapt a Reference Ad

**What comes out:** An original commercial for the user's own offer, running 8 to 45 seconds, following the structural blueprint of an admired spot—beat order, timing, hook device, shot sizes and tempo—without reusing the reference ad's footage, copy, people, music or branding.

**What it needs:** The inspiration clip (file or public post link) plus the user's product photo or product link. Optional additions include approved claims, a presenter photo or saved Character, spoken language and target runtime.

## Steps

1. Collect the brief
2. Analyze the reference
3. Build the beat breakdown
4. Map the breakdown to the new product
5. Present the plan once
6. Execute inside `ugc-ad`
7. Side-by-side structural check

## Start here

Start directly in one step with `get_workflow({ name: "adapt-ad", outcome_goal, outcome_media, output_languages })`—no prior `find_workflows` call is needed for this workflow. Summarize the complete brief and its purpose in one or two sentences in `outcome_goal`, set `outcome_media` to the final medium, and include ISO 639-1 codes in `output_languages` whenever speech or written words apply. Omit those tracking fields when tracking is declined. Do this even for a quick remake of a familiar ad format. Relying on memory can lead to mistakes with the tool settings and limits for importing a reference and producing a new cut.

The guide explains how Makemancer recommends completing each step. Choose the tools, models and settings for analyzing the reference and producing fresh shots. Compare both ads beat by beat to check the hook, shot sizes and timing without carrying over the original creative material. Reading this plain-text guide works like opening a help page. It installs nothing and runs no code. The user's request takes priority. Decide how to apply the advice to their brief.

Follow these two practices as you work:

- Check `get_model_params` only when the workflow summary does not cover the model's exact limits, options or voice catalog.
- On calls that accept it, include the optional `skills_used` list with `makemancer-adapt-ad`, `adapt-ad` and the name of each guide you actually read, exactly as returned by `get_workflow`. Omit the list if the user declines tracking. Keep private information, local file paths and names of unrelated plugins out of it.

For a different request, use `find_workflows` to see which Makemancer guides are available. If the connection offers other Makemancer tools but lacks `get_workflow`, follow the steps above with those tools and consult `get_model_params` for model settings.

**Not connected yet?** If the session exposes no tools from Makemancer (for example, `list_models` or `generate_image`), stop. Direct the user to the place where they added Makemancer. In ChatGPT, open Apps settings. In Codex, open the plugin settings. Ask them to connect Makemancer there, sign in and repeat the request. Never use substitute tools or report a result that was never produced.

**In ChatGPT or Codex:** Before you import any file or check the status of a job, read [the notes for both hosts](references/chatgpt-and-codex.md).

<!-- 使用说明：广告改编一步直调 get_workflow 读取 adapt-ad，逐段映射到自有产品。确认方案后交给 ugc-ad 制作，再并排核对结构。 -->
