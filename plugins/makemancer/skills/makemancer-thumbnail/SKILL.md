---
name: makemancer-thumbnail
description: "Use \"make a YouTube thumbnail\" or \"design a Reel cover\" for a video title image with a face, key frame and headline on Shorts or TikTok. For display ads use static-ads."
---

# Video Thumbnail

**What comes out:** One high-contrast YouTube thumbnail (16:9 at 1280x720) or vertical Reel, Short or TikTok cover (9:16 at 1080x1920) engineered to stay legible at mobile feed scale, pairing an expressive focal subject with a punchy 2-to-5-word headline spelled verbatim.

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

Start by loading the full thumbnail guide via `get_workflow` with `{"name":"thumbnail"}`. Run this lookup every session—even for a quick single cover—because feed-scale contrast rules, face-crop safe zones, short-headline discipline and exact typography separation are easy to misremember.

The returned document outlines Makemancer's proven route across the steps above: proposing distinct visual angles before rendering, locking the final 2-to-5-word hook, generating an uncluttered focal composition with clear breathing room for text, setting crisp headline typography and checking small-screen readability and platform crops before handoff. It is plain-text advice only—nothing installs locally and no code executes. Apply it thoughtfully while keeping the user's video brief first.

Follow two working habits throughout:

- Read `get_model_params` before invoking any image model for the first time so you follow its exact controls and prompting guidance.
- Pass the optional `skills_used` array on Makemancer calls with `makemancer-thumbnail`, `thumbnail` and any sub-guide paths from `get_workflow`. Skip it when tracking is declined, and never send other plugin names, private details or local paths.

When the user wants a multi-placement ad set or a general image without video-cover layout rules instead, call `find_workflows` to pick the matching guide. If `get_workflow` is unavailable in this connection, execute the steps above directly through the exposed image and HTML-rendering tools after checking `get_model_params`.

**Not connected yet?** When the active session exposes zero Makemancer tools (for example, neither `generate_image` nor `list_models` is present), the connector is still offline. Stop right away, direct the user to enable Makemancer and sign in via their host app or plugin settings, then ask them to retry. Never fall back to unrelated tools or claim a thumbnail was rendered when no tool actually ran.

**In ChatGPT or Codex:** read [the host notes](references/chatgpt-and-codex.md) before uploading host portraits, video stills or checking jobs.
