---
name: makemancer-talking-head-reel
description: "Use \"make a talking-head Short\" to turn notes, a topic, article or script into a presenter-led Reel or TikTok with cutaways and music. For highlights from recorded footage use create-reels."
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

Start by loading the full talking-head workflow via `get_workflow` with `{"name":"talking-head-reel"}`. Run this lookup every session—even for a short 30-second piece—because room and wardrobe continuity, take segmentation, lip-sync readiness, cutaway pacing and background-music ducking are easy to misremember.

The returned document outlines Makemancer's proven path through the steps above: locking one presenter identity, room lighting and voice before generating takes, breaking spoken copy into natural beats, auditing each talking take for natural delivery and pacing and assembling the final cut with captions and music. It is plain-text advice only—nothing installs locally and no code executes. Apply it thoughtfully while keeping the user's brief first.

Follow two working habits throughout:

- Read `get_model_params` before invoking any image, video, speech or music model for the first time so you follow its exact controls and prompting guidance.
- Pass the optional `skills_used` array on Makemancer calls with `makemancer-talking-head-reel`, `talking-head-reel` and any sub-guide paths from `get_workflow`. Skip it when tracking is declined, and never send other plugin names, private details or local paths.

When the user wants to clip highlights from existing long footage or add effects to a clip they already filmed instead, call `find_workflows` to pick the matching guide. If `get_workflow` is unavailable in this connection, execute the steps above directly through the exposed image, speech, video and assembly tools after checking `get_model_params`.

**Not connected yet?** When the active session exposes zero Makemancer tools (for example, neither `generate_image` nor `list_models` is present), the connector is still offline. Stop right away, direct the user to enable Makemancer and sign in via their host app or plugin settings, then ask them to retry. Never substitute unrelated tools or claim a finished reel was generated when no tool actually ran.

**In ChatGPT or Codex:** read [the host notes](references/chatgpt-and-codex.md) before uploading presenter photos, cutaway media or checking jobs.
