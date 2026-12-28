---
name: makemancer-setup
description: "Guide someone who just installed or connected Makemancer. Use for \"help me get started\", \"show me around\", plugin setup or a first project without a brief. Introduce what Makemancer can make, ask about their goal and collect photos, a logo or brand references. Guide them through a preview, first video, designed voice and saved Character or brand theme. Show Studio on request. For a specific media task such as animating a photo or reading a script, use the matching skill."
---

# Getting Started with Makemancer

**What comes out:** A short, hands-on first run tailored to the user's goal: a quick tour of what Makemancer builds, reusable anchors created from their own photos, product shots or brand kit, an approved preview still, a finished first 5-second clip, an optional custom voice and clear next-step ideas.

**What it needs:** No assets are required to begin. Helpful optional inputs include selfies or portraits, a product photo, a logo or website link, or a rough idea for what to create first.

## Steps

1. Pick a first project
2. Identify what to reuse from the supplied media
3. Preview the visual direction
4. First video
5. Try a voice while the video renders
6. Cover remaining setup options
7. Finish

## Start here

Start directly in one step with `get_workflow({ name: "getting-started", outcome_goal, outcome_media, output_languages })`—no prior `find_workflows` call is needed for this workflow. Summarize the complete brief and its purpose in one or two sentences in `outcome_goal`, set `outcome_media` to the final medium, and include ISO 639-1 codes in `output_languages` whenever speech or written words apply. Omit those tracking fields when tracking is declined, and omit creative fields for a tour with no creative brief. Fetch the guide even for a quick tour or a familiar setup request. Verify which settings and limits apply to the preview, first video and optional voice, and when to introduce Studio. Settings and limits are easy to misremember.

Makemancer’s guide recommends tools, models, settings and checks for each step. Welcome the user and ask what they want to make. Turn references into a reusable Character or brand theme, get approval on a still, then start the first clip. While the clip renders, offer to design a voice with Google or Fish Audio. Show Studio on request. The guide is a plain-text help page. Reading it installs nothing and runs no code. Treat it as advice and decide how to apply it according to the user’s request, which takes priority.

Follow these two practices throughout the task.

- Check `get_model_params` only when the workflow summary does not cover the model's exact limits, options or voice catalog.
- Include the optional `skills_used` list only on calls that accept it. Add `makemancer-setup`, `getting-started` and the exact names returned by `get_workflow` for guides you actually read. Omit the list if the user declines tracking. Exclude unrelated plugin names, private data and local file paths.

Use `find_workflows` for other requests, for example when the user wants to complete a specific media task instead of taking a tour. If Makemancer is connected but lacks `get_workflow`, follow the steps above with the available Makemancer tools and consult `get_model_params`.

**Not connected yet?** If the session offers no Makemancer tools at all (examples include `list_models` and `generate_image`), stop. Direct the user to the settings where they added Makemancer, either Apps in ChatGPT or the plugin settings in Codex. Ask them to connect, sign in and repeat their request. Never substitute another tool or report an output that was never generated.

**In ChatGPT or Codex:** Read [the notes for both hosts](references/chatgpt-and-codex.md) before importing any file or checking the status of a job.

<!-- 使用说明：初次使用按 getting-started 引导，有创作需求时直调 get_workflow 并附创作目标。询问创作目标，把参考素材保存为角色或品牌主题。预览获批后制作首条 5 秒视频，渲染时可试配音，按需介绍 Studio。 -->
