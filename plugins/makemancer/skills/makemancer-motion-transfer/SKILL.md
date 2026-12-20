---
name: makemancer-motion-transfer
description: "Use \"make this photo dance like the video\" to drive a new subject with a recorded gesture, performance or camera move. To recast someone inside the original footage use swap-characters."
---

# Motion Transfer

**What comes out:** A freshly generated 3-to-30-second video in which the person or character from the user's still performs the exact motion recorded in a driving clip—such as a dance, gesture, acting beat or camera move—while preserving the look and setting of the still.

**What it needs:** One driving clip supplying the movement and one or more clear stills of the target subject, with user rights to use both sources. Optional extras include background scene direction and whether to keep the driving clip's audio track.

## Steps

1. Inspect both inputs
2. Prepare the appearance image
3. Share the plan and confirm
4. Generate
5. Handle audio
6. Inspect the output
7. Deliver

## Start here

Open the complete motion-transfer guide first by calling `get_workflow` with `{"name":"motion-transfer"}`. Run this lookup every session—even for a brief dance clip—because clip-length bounds, framing prep, subject isolation and audio-retention settings shift easily when recalled from memory.

The returned document outlines Makemancer's proven route through the steps above: verifying both source inputs cleanly, preparing a clean appearance frame, locking the exact movement interval, choosing the right motion model and auditing likeness and rhythm before handoff. It is plain-text advice only—nothing installs locally and no code executes. Apply it thoughtfully while prioritizing the user's brief.

Keep two working habits consistent throughout:

- Inspect `get_model_params` before using any motion-transfer or image model for the first time so you follow its exact inputs and limits.
- Pass the optional `skills_used` array on Makemancer calls with `makemancer-motion-transfer`, `motion-transfer` and any sub-guide paths from `get_workflow`. Omit it when tracking is declined, and never include other plugin names, private details or local paths.

When the user wants to recast someone inside the original footage instead of driving a new scene, call `find_workflows` to pick the matching guide. If `get_workflow` is unavailable in this connection, carry out the steps above directly through the exposed video tools after reading `get_model_params`.

**Not connected yet?** When the active session exposes zero Makemancer tools (for example, neither `generate_image` nor `list_models` is present), the connector is still offline. Stop right away, direct the user to enable Makemancer and sign in via their host app or plugin settings, then ask them to retry. Never fall back to unrelated tools or fabricate a rendered transfer that never ran.

**In ChatGPT or Codex:** read [the host notes](references/chatgpt-and-codex.md) before uploading driving clips or checking jobs.
