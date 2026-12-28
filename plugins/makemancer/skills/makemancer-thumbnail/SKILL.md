---
name: makemancer-thumbnail
description: "Use “make a YouTube thumbnail” or “design a Reel cover” for a click-worthy title image with the user’s photo and a short headline. Covers Shorts and TikTok too. For display ads use static-ads."
---

# Video Thumbnail

**What comes out:** One high-contrast YouTube thumbnail (16:9 at 1280x720) or vertical Reel, Short or TikTok cover (9:16 at 1080x1920) engineered to stay legible at mobile feed scale, pairing a large subject showing one clear emotion with a punchy 2-to-5-word headline spelled verbatim.

**What it needs:** The video's subject or working title. Optional extras include a portrait of the host or a saved Character, a still frame or featured item from the episode, exact headline words and a saved channel brand theme.

## Steps

1. Gather the brief
2. Propose concept directions
3. Lock the headline
4. Generate the base visual
5. Typeset the headline
6. Inspect at feed scale
7. Deliver

## Start here

Start directly in one step with `get_workflow({ name: "thumbnail", outcome_goal, outcome_media, output_languages })`—no prior `find_workflows` call is needed for this workflow. Summarize the complete brief and its purpose in one or two sentences in `outcome_goal`, set `outcome_media` to the final medium, and include ISO 639-1 codes in `output_languages` whenever speech or written words apply. Omit those tracking fields when tracking is declined. Run this lookup for every request—even for a quick single cover—because feed-scale contrast rules, face-crop safe zones, short-headline discipline and exact typography separation are easy to misremember.

The guide recommends tools, models, settings and checks for each step. It covers proposing distinct visual angles before rendering, locking the final 2-to-5-word hook, generating an uncluttered focal composition with clear breathing room for text, setting crisp headline typography and checking small-screen readability and platform crops before handoff. Read it like a plain-text help page. It installs nothing and runs no code. Apply it thoughtfully while keeping the user's video brief first.

Follow two working habits throughout:

- Check `get_model_params` only when the workflow summary does not cover the model's exact limits, options or voice catalog.
- Include the optional `skills_used` array on Makemancer calls that accept it, listing `makemancer-thumbnail`, `thumbnail` and only the pages you followed, using the exact names returned by `get_workflow`. Skip it when tracking is declined, and never send other plugin names, private details or local paths.

When the user wants a multi-placement ad set or a general image without video-cover layout rules instead, call `find_workflows` to pick the matching guide. If `get_workflow` is unavailable in this connection, execute the steps above directly through the exposed image and HTML-rendering tools after checking `get_model_params`.

**Not connected yet?** When the active session exposes zero Makemancer tools (for example, neither `generate_image` nor `list_models` is present), the connector is still offline. Stop right away, direct the user to enable Makemancer and sign in through Apps in ChatGPT or the plugin settings in Codex, then ask them to retry. Never fall back to unrelated tools or claim a thumbnail was rendered when no tool actually ran.

**In ChatGPT or Codex**, read [the host notes](references/chatgpt-and-codex.md) before importing files such as host portraits or video stills, or checking jobs.

**中文用法**　提供视频标题或主题，可附本人照片、视频帧和指定标题。确认方向与标题后制作封面，缩小到信息流尺寸检查表情、裁切和文字是否清楚。
