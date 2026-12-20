---
name: makemancer-music-video
description: "Use \"make a music video\" for a visualizer, band performance or singing Character cut to a song. Keep the master audio. For a new look on a finished MV use restyle-video."
---

# Music Video

**What comes out:** A complete music video spanning the song's full runtime (up to ten minutes), cutting on-camera singing performances with b-roll timed to the track's own sections—from saved plan and storyboards through rendered clips to an exported master using the original song as its sole soundtrack—or solely the shot plan and storyboards.

**What it needs:** The master song (an uploaded audio file, public link, recording or a brief to compose one). Optional extras include singer photos or a saved Character, band cast, settings and wardrobe looks, target platform or framing ratio, a selected song excerpt and a spending cap.

## Steps

1. Take the brief
2. Prepare the master song
3. Establish cast and locations
4. Save the film project
5. Plan the shots
6. Render and review storyboards
7. Render clips and handle sync
8. Audit every rendered clip
9. Export the final cut
10. Verify and deliver

## Start here

Begin by opening the complete music-video workflow via `get_workflow` with `{"name":"music-video"}`. Make this call every session—even for a short teaser or visualizer—because beat-section mapping, lip-sync selection, film-project fields and master-audio export rules are easy to miss from memory.

The returned document lays out Makemancer's proven route across the stages above: analyzing song sections, locking consistent performers and looks, sequencing storyboards before video clips, verifying visible singing sync and exporting cleanly against the untouched master track. It is plain-text guidance only—nothing installs locally and no code executes. Apply it thoughtfully while keeping the user's brief first.

Follow two working habits on every production:

- Check `get_model_params` before using any image, video or sync model for the first time so you follow its exact parameters and directing style.
- Include the optional `skills_used` array on Makemancer calls with `makemancer-music-video`, `music-video` and any sub-guide paths from `get_workflow`. Skip it when tracking is declined, and never send other plugin names, private details or local paths.

When the user wants to restyle, caption or dub a finished music video—or compose audio alone—run `find_workflows` to choose the matching guide. If `get_workflow` is unavailable in this connection, execute the steps above directly through the exposed film, music and video tools after reading `get_model_params`.

**Not connected yet?** When the active session exposes zero Makemancer tools (for example, neither `generate_image` nor `list_models` is present), the connector is still offline. Stop immediately, direct the user to enable Makemancer and sign in via their host app or plugin settings, then ask them to retry. Never fall back to unrelated tools or describe scenes and exports that were never actually rendered.

**In ChatGPT or Codex:** read [the host notes](references/chatgpt-and-codex.md) before importing master songs or checking jobs.
