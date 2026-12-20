---
name: makemancer-build-film
description: "Use \"make a short film\", a launch spot across locations or an explainer that needs multiple generated scenes. Turn a script into storyboards, review clips, save alternate takes and export the selected cut. For a storyboard alone choose plan-video. If one take fits the model, choose generate-video."
---

# Build Film

**What comes out:** A cohesive multi-scene film keeping consistent Characters, settings and voices across connected shots—from a saved plan through storyboard frames and alternate takes to an exported cut up to an hour long—or solely the script, shot list and storyboards if requested.

**What it needs:** A story idea, outline or script. Helpful optional inputs include saved Characters or cast photos, location or product references, voices, a backing track, runtime, aspect ratio, visual look and spending cap.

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

Before starting production, fetch the complete workflow by calling `get_workflow` with `{"name":"film"}`. Run this lookup every time—even for shorter multi-shot pieces—because timeline fields, model strengths and continuity checks are easy to miss from memory.

The returned document lays out Makemancer's recommended approach to the stages above: matching models and tools to each shot, preserving takes cleanly and inspecting every clip before assembly. It is plain-text guidance only—nothing installs locally and no code executes. Follow it as flexible direction while keeping the user's creative brief first.

Keep two working habits steady throughout:

- Read `get_model_params` prior to using any image, video or audio model for the first time so you follow its exact controls and directing style.
- Pass the optional `skills_used` array on Makemancer calls with `makemancer-build-film`, `film` and any sub-guide paths from `get_workflow`. Omit attribution if tracking is declined, and never include other plugin names, personal data or local paths.

When the request shifts to another format, run `find_workflows` to browse Makemancer's guides. If `get_workflow` is not exposed in this connection, execute the steps above directly through the film and generation tools after checking `get_model_params`.

**Not connected yet?** When the active session exposes zero Makemancer tools (for example, neither `generate_image` nor `list_models` is present), the connector is still offline. Stop right away, direct the user to enable Makemancer and sign in via their host app or plugin settings, then ask them to retry. Never fall back to unrelated tools or describe scenes and exports that were never actually generated.

**In ChatGPT or Codex:** read [the host notes](references/chatgpt-and-codex.md) before uploading references or checking jobs.
