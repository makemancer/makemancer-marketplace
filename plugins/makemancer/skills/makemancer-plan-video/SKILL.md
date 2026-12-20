---
name: makemancer-plan-video
description: "Use \"storyboard this idea\", \"write the script\" or \"plan my shots\" to settle continuity and prepare clean reference frames before a multi-scene production. Stop at the requested plan. For rendered takes and a final cut use build-film."
---

# Plan Video

**What comes out:** A connected multi-shot film plan locking consistent Characters, locations and voices—supporting the full path from a saved project through storyboard frames and rendered takes to a final assembly lasting up to sixty minutes—or solely the approved script, shot breakdown and storyboard frames.

**What it needs:** A story concept, outline or script. Optional extras include saved Characters or cast stills, location or product photos, voice direction, a backing track, runtime, aspect ratio, visual look and a spending cap.

## Steps

1. Clarify the story and deliverables
2. Break the script into shots
3. Choose the cast, locations and voices
4. Save the shot plan for review
5. Create the storyboard frames
6. Render the selected shots
7. Review each take for continuity
8. Assemble and export the film
9. Inspect the final cut and deliver it

## Start here

Open the complete film workflow first by calling `get_workflow` with `{"name":"film"}`. Run this lookup every session—even for a brief storyboard outline—because project fields, continuity references, storyboard layout and handoff gates are easy to miss from memory.

The returned document explains Makemancer's proven route across the stages above: structuring scenes and dialogue, casting reusable Characters and settings, saving the project cleanly and generating clean reference frames before committing to video takes. It is plain-text advice only—nothing installs locally and no code executes. Apply it thoughtfully while keeping the user's brief first.

Follow two working habits on every project:

- Read `get_model_params` before using any image, video or audio model for the first time so you follow its exact controls and prompting rules.
- Include the optional `skills_used` array on Makemancer calls with `makemancer-plan-video`, `film` and any sub-guide paths from `get_workflow`. Leave it out if tracking is declined, and never send other plugin names, private details or local paths.

Because the user is asking for pre-production first—a script, shot breakdown and storyboard frames with no rendered clips yet—stop at the plan-only milestone marked in the workflow.

When the request shifts to another format or standalone clip, call `find_workflows` to pick the matching guide. If `get_workflow` is unavailable in this connection, execute the planning steps above directly through the exposed film and image tools after checking `get_model_params`.

**Not connected yet?** When the active session exposes zero Makemancer tools (for example, neither `generate_image` nor `list_models` is present), the connector is still offline. Stop right away, direct the user to enable Makemancer and sign in via their host app or plugin settings, then ask them to retry. Never fall back to unrelated tools or fabricate storyboard frames that were never genuinely generated.

**In ChatGPT or Codex:** read [the host notes](references/chatgpt-and-codex.md) before uploading references or checking jobs.
