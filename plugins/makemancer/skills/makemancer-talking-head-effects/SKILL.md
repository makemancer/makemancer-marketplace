---
name: makemancer-talking-head-effects
description: "Use “make my talking-head reel pop” to edit a recorded clip. Time graphics to speech with keywords behind the speaker’s head, kinetic text, freeze-frame name tags and number callouts. For subtitles alone use captions."
---

# Talking-Head Effects

**What comes out:** A finished cut of the speaker's recorded clip (up to roughly 90 seconds) enhanced with speech-timed graphic accents—keywords layered behind the speaker's head, animated kinetic phrases popping in on cue, freeze-frame lower-third name tags or bold metric callouts—while keeping the underlying footage and original audio intact.

**What it needs:** A recorded clip featuring one speaker. Optional extras include preferred accent styles, exact emphasis phrases or figures, brand palette or typefaces and specific timestamps to highlight.

## Steps

1. Inspect the recorded performance
2. Mark words and effect cues
3. Approve timed placements
4. Make one cut-out for `text-behind` or `freeze-frame`
5. Composite the graphics
6. Review the accents
7. Hand over the finished clip

## Start here

Start directly in one step with `get_workflow({ name: "talking-head-effects", outcome_goal, outcome_media, output_languages })`—no prior `find_workflows` call is needed for this workflow. Summarize the complete brief and its purpose in one or two sentences in `outcome_goal`, set `outcome_media` to the final medium, and include ISO 639-1 codes in `output_languages` whenever speech or written words apply. Omit those tracking fields when tracking is declined. Run this lookup for every request—even for a brief callout run—because transcript timing alignment, foreground matte extraction for behind-head text, hand and hair edge checks and Video Box compositing parameters are easy to misremember.

The guide recommends tools, models, settings and checks for each step. It covers transcribing speech to lock exact cue timestamps, presenting the planned callout moments for sign-off, pulling a clean subject matte when graphics sit behind the presenter and inspecting every transition before delivery. Read `talking-head-effects/guides/agent-brief.md` before sending the combined brief to `run_video_box_agent`. Read it like a plain-text help page. It installs nothing and runs no code. Apply it thoughtfully while keeping the user's brief first.

Follow two working habits throughout:

- Check `get_model_params` only when the workflow summary does not cover the model's exact limits, options or voice catalog.
- Include the optional `skills_used` array on Makemancer calls that accept it, listing `makemancer-talking-head-effects`, `talking-head-effects` and only the pages you followed, using the exact names returned by `get_workflow`. Skip it when tracking is declined, and never send other plugin names, private details or local paths.

When the user wants plain subtitles, multi-layer promo titles across cuts or a brand-new AI presenter reel instead, call `find_workflows` to pick the matching guide. If `get_workflow` is unavailable in this connection, execute the steps above directly through the exposed transcription, background-removal and Video Box tools after checking `get_model_params`.

**Not connected yet?** When the active session exposes zero Makemancer tools (for example, neither `generate_image` nor `list_models` is present), the connector is still offline. Stop right away, direct the user to enable Makemancer and sign in through Apps in ChatGPT or the plugin settings in Codex, then ask them to retry. Never substitute unrelated tools or claim an accented clip was rendered when no tool actually ran.

**In ChatGPT or Codex**, read [the host notes](references/chatgpt-and-codex.md) before importing files such as speaker clips or checking the status of a job.

**中文用法**　提供单人口播原片，可指定关键词、数字和时间点。先确认特效位置，按需抠出人物，再交给视频代理合成，逐处检查遮挡和特效时机。
