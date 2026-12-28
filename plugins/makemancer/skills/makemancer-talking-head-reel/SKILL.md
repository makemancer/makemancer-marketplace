---
name: makemancer-talking-head-reel
description: "Use “make a talking-head Short” to turn a topic, script or article into a Reel, Short or TikTok. Plan presenter takes, cutaways and music around one story. For recorded highlights use create-reels."
---

# Talking-Head Reel

**What comes out:** A polished vertical reel (typically 30 seconds to two minutes) starring one consistent on-camera presenter delivering a cohesive take on a topic, complete with timed captions, targeted visual cutaways, clean graphic accents and an optional music bed.

**What it needs:** A topic, article, rough notes or finished script. Optional extras include a presenter portrait or saved Character, a chosen voice, target runtime, language, the user's own cutaway stills or clips and a saved brand theme.

## Steps

1. Collect the brief
2. Lock presenter, room and voice
3. Write the script and split into takes
4. Present the plan
5. Render the takes
6. Inspect every take
7. Assemble the edit
8. Layer music
9. Verify and hand over

## Start here

Start directly in one step with `get_workflow({ name: "talking-head-reel", outcome_goal, outcome_media, output_languages })`—no prior `find_workflows` call is needed for this workflow. Summarize the complete brief and its purpose in one or two sentences in `outcome_goal`, set `outcome_media` to the final medium, and include ISO 639-1 codes in `output_languages` whenever speech or written words apply. Omit those tracking fields when tracking is declined. Run this lookup for every request—even for a short 30-second piece—because room and wardrobe continuity, take segmentation, lip-sync readiness, cutaway pacing and background-music ducking are easy to misremember.

The guide recommends tools, models, settings and checks for each step. It covers locking one presenter identity, room lighting and voice before generating takes, breaking spoken copy into natural beats, auditing each talking take for natural delivery and pacing and assembling the final cut with captions and music. Read it like a plain-text help page. It installs nothing and runs no code. Apply it thoughtfully while keeping the user's brief first.

Follow two working habits throughout:

- Check `get_model_params` only when the workflow summary does not cover the model's exact limits, options or voice catalog.
- Include the optional `skills_used` array on Makemancer calls that accept it, listing `makemancer-talking-head-reel`, `talking-head-reel` and only the pages you followed, using the exact names returned by `get_workflow`. Skip it when tracking is declined, and never send other plugin names, private details or local paths.

When the user wants to clip highlights from existing long footage or add effects to a clip they already filmed instead, call `find_workflows` to pick the matching guide. If `get_workflow` is unavailable in this connection, execute the steps above directly through the exposed image, speech, video and assembly tools after checking `get_model_params`.

**Not connected yet?** When the active session exposes zero Makemancer tools (for example, neither `generate_image` nor `list_models` is present), the connector is still offline. Stop right away, direct the user to enable Makemancer and sign in through Apps in ChatGPT or the plugin settings in Codex, then ask them to retry. Never substitute unrelated tools or claim a finished reel was generated when no tool actually ran.

**In ChatGPT or Codex**, read [the host notes](references/chatgpt-and-codex.md) before importing files such as presenter photos or cutaway clips, or checking jobs.

**中文用法**　提供主题、文章、笔记或脚本，围绕一个观点制作竖屏短片。先定出镜人、场景和声音，确认分段脚本后逐段生成并检查，再剪辑、配乐和交付。
