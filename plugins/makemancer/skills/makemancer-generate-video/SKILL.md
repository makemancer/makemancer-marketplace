---
name: makemancer-generate-video
description: "Use \"animate this photo\", \"extend the shot\" or \"make a clip from my prompt\" for text to video, image to video or transforming a short take. Direct one scene within the chosen model’s duration, including cuts in one setting or a product spot with narration. Use product-video for a spin, build-film for several locations and render-html for motion graphics. For UGC, reference remakes and hook tests use create-ugc-ad, adapt-ad and ad-variations respectively."
---

# Generate Video

**What comes out:** One generated shot, multiple cuts in a single setting within one continuous take (up to the selected model's runtime limit), an animated still, a short narrated product clip, or a styled edit or extension of existing footage. Always verify the chosen model's constraints for target duration, aspect ratio and reference inputs.

**What it needs:** A clear summary of what happens in the clip, or the source image or footage to start from. Optional extras include framing ratio, runtime, spoken dialogue and voice direction, a saved Character, product stills or a preferred video engine.

## Steps

1. Collect the brief
2. Match the production path
3. Make the frames first
4. Prepare speech or music first
5. Author the prompt
6. Configure the video call
7. Submit and track
8. Inspect the finished clip
9. Deliver and follow up

## Start here

Load the full video-clip workflow first by calling `get_workflow` with `{"name":"video-clip"}`. Run this lookup every session—even for a brief single take—because model duration ceilings, reference handling, native audio routing and extension parameters shift frequently if recalled from memory.

The returned guide maps out Makemancer's proven route through the stages above: deciding whether to lock an opening frame first, choosing between native speech and separate voiceover, structuring camera and action prompts and inspecting motion and sound before delivery. It is plain-text advice only—nothing installs locally and no code executes. Apply it thoughtfully while prioritizing the user's creative brief.

Keep two working habits consistent throughout:

- Check `get_model_params` before calling any video or image model for the first time so you follow its exact controls and directing style.
- Pass the optional `skills_used` array on Makemancer calls with `makemancer-generate-video`, `video-clip` and any sub-guide paths returned by `get_workflow`. Omit it when tracking is declined, and never include other plugin names, private details or local paths.

When the brief calls for UGC, reference remakes, ad hook tests, product spins, multi-location films or motion graphics, call `find_workflows` to open the matching guide. If `get_workflow` is unavailable in this connection, carry out the steps above directly through the exposed video tools after reading `get_model_params`.

**Not connected yet?** When the active session exposes zero Makemancer tools (for example, neither `generate_image` nor `list_models` is present), the connector is still offline. Stop immediately, direct the user to enable Makemancer and sign in via their host app or plugin settings, then ask them to retry. Never fall back to unrelated tools or fabricate a clip outcome that was never genuinely rendered.

**In ChatGPT or Codex:** read [the host notes](references/chatgpt-and-codex.md) before uploading source media or checking jobs.
