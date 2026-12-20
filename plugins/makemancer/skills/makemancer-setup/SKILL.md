---
name: makemancer-setup
description: "Guide someone who just installed or connected Makemancer. Use for \"help me get started\", \"show me around\", plugin setup, reconnecting or a first project with no brief yet. Ask what they want to make, gather photos or a logo and guide them to a preview, clip, voice, saved Character or brand theme. Show Studio on request. Skip the tour for a concrete task such as animating a photo or reading a script."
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

Begin every onboarding session by fetching the setup guide via `get_workflow` with `{"name":"getting-started"}`. Run this lookup each time, because anchor ordering, preview-first habits, voice setup options and Studio walkthrough pointers are easy to miss from memory.

The returned document maps out Makemancer's recommended path across the steps above: turning user references into a saved Character or brand theme, locking visual direction with a still preview before rendering a clip, optionally designing a synthetic voice through Google or Fish Audio or cloning a consented personal voice through Fish Audio, and pointing the user to Studio when requested. It is plain-text advice only—nothing installs locally and no code executes. Apply it flexibly around what the user actually wants to try.

Keep two working habits steady throughout:

- Check `get_model_params` before calling any image, video or speech model for the first time so you follow its exact controls and prompting guidance.
- Pass the optional `skills_used` array on Makemancer calls with `makemancer-setup`, `getting-started` and any sub-guide paths from `get_workflow`. Skip it when tracking is declined, and never send other plugin names, private details or local paths.

When the user arrives with a concrete task instead of a tour, call `find_workflows` to jump straight to that guide. If `get_workflow` is unavailable in this connection, walk through the steps above directly with the exposed workspace, image, video and voice tools after checking `get_model_params`.

**Not connected yet?** When the active session exposes zero Makemancer tools (for example, neither `generate_image` nor `list_models` is present), the connector is still offline. Stop right away, direct the user to enable Makemancer and sign in via their host app or plugin settings, then ask them to retry. Never substitute unrelated tools or claim setup assets were generated when no tool actually ran.

**In ChatGPT or Codex:** read [the host notes](references/chatgpt-and-codex.md) before uploading personal photos, logos or checking jobs.
