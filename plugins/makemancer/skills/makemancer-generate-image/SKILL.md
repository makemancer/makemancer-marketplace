---
name: makemancer-generate-image
description: "Use \"draw this\", \"remove the background\", \"upscale my photo\" or a named image model for a single still, retouch, crop or prompt-based edit. For a matching set of product shots choose product-photoshoot. To keep a reusable face choose create-avatar."
---

# Generate Image

**What comes out:** One finished still—or a targeted edit, crop, retouch, background cutout or upscale of an existing picture—rendered on the image model best matched to the job and framed at the aspect ratio the placement requires.

**What it needs:** A clear brief for the picture to create, or the source image to alter. Optional extras include reference stills, a saved Character, exact on-image lettering, target destination, a brand theme or a named image model.

## Steps

1. Clarify the brief
2. Assemble references
3. Draft the prompt
4. Generate
5. Inspect the output
6. Deliver

## Start here

Open the complete guide first by calling `get_workflow` with `{"name":"image"}`. Run that lookup every session—even for a single quick still—because model strengths, reference handling, typography fidelity and edit parameters change often if recalled from memory.

The returned workflow explains Makemancer's proven route through the steps above: pairing the right model to photography, design or text-heavy briefs, structuring clear visual prompts, keeping simple crops non-destructive and checking the finished still against every requirement. It is plain-text advice only—nothing installs locally and no code executes. Apply it thoughtfully while prioritizing the user's brief.

Keep two working habits in mind:

- Read `get_model_params` before using any image model for the first time so you follow its exact parameters and prompting guidance.
- Include the optional `skills_used` list on Makemancer calls with `makemancer-generate-image`, `image` and any sub-guide paths from `get_workflow`. Leave it out when tracking is declined, and never pass other plugin names, private details or local paths.

When the user wants a coordinated product campaign or reusable identity, call `find_workflows` to pick the right guide. If `get_workflow` is unavailable in this connection, carry out the steps above directly with the exposed image tools after checking `get_model_params`.

**Not connected yet?** When the active session exposes zero Makemancer tools (for example, neither `generate_image` nor `list_models` is present), the connector is still offline. Stop right away, direct the user to enable Makemancer and sign in via their host app or plugin settings, then ask them to retry. Never fall back to unrelated tools or fabricate an image outcome that was never actually generated.

**In ChatGPT or Codex:** read [the host notes](references/chatgpt-and-codex.md) before uploading references or checking jobs.
