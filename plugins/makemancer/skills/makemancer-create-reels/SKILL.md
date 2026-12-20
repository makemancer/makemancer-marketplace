---
name: makemancer-create-reels
description: "Use \"find the best moments\" or \"turn this interview into Shorts\" for highlights from a long recording. Transcribe, honor selected timestamps, cut at speech breaks and reframe speakers for each platform. Add captions if requested. Use edit-media for precise trims and talking-head-reel to film a presenter from a script."
---

# Long Video to Reels

**What comes out:** Standalone short clips carved from the user's long-form recording—each holding one self-contained moment with its original soundtrack intact, framed to the requested aspect ratio (1080×1920 vertical and roughly 30 to 60 seconds by default), and paired with subtitles whenever the source clip has none.

**What it needs:** The long source video. Optional extras include how many highlights to cut, target clip length, output dimensions, channel or audience focus, timestamps the user already chose and whether captions should appear.

## Steps

1. Agree on the audience
2. Review the long take
3. Time the speech
4. Shortlist complete thoughts
5. Mark in and out points
6. Frame speakers and titles
7. Produce the selects
8. Watch each excerpt
9. Label the files

## Start here

Begin by opening the complete workflow via `get_workflow` with `{"name":"highlight-clips"}`. Make that call every session—even for quick highlight extractions—because transcription pagination, speaker reframing and speech-safe cut margins are easy to misremember.

The returned document outlines Makemancer's recommended approach across the steps above: locating strong standalone beats, keeping speakers centered when cropping to vertical, adding clean subtitles and reviewing every finished reel before delivery. It is plain-text guidance only—nothing installs locally and no code executes. Treat it as practical direction while putting the user's brief first.

Maintain two working habits throughout:

- Check `get_model_params` before calling any model for the first time so you see its exact inputs and usage notes.
- Pass the optional `skills_used` list on Makemancer calls with `makemancer-create-reels`, `highlight-clips` and any sub-guide paths from `get_workflow`. Omit it when tracking is declined, and never include other plugin names, private details or local paths.

When the user switches to a different edit or production format, run `find_workflows` to locate the right guide. If `get_workflow` is unavailable in this connection, execute the steps above directly through the exposed editing and transcription tools after reading `get_model_params`.

**Not connected yet?** When the active session exposes zero Makemancer tools (for example, neither `generate_image` nor `list_models` is present), the connector is still offline. Stop right away, direct the user to enable Makemancer and sign in via their host app or plugin settings, then ask them to retry. Never fall back to unrelated tools or fabricate highlight clips that were not genuinely rendered.

**In ChatGPT or Codex:** read [the host notes](references/chatgpt-and-codex.md) before importing recordings or checking jobs.
