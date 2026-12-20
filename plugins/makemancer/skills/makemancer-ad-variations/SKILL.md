---
name: makemancer-ad-variations
description: "Run hook tests or make A/B ad variants for Meta, Instagram and TikTok. Use for \"N versions of my ad\", \"try five openings\" or different pitches with the same product or model. Generate distinct first shots and lines, splice hooks onto an existing cut or keep the footage and vary captions or narration. Quote the set together. For a remake of another brand’s spot, use adapt-ad."
---

# Ad Variations

**What comes out:** A clearly numbered suite of variations built from one core ad, isolating a single test variable per version—opening hook, presenter, featured item, backdrop, voiceover script or caption treatment—for clean side-by-side comparison under one unified plan and total.

**What it needs:** One starting anchor: an existing ad clip, a product still or a presenter photo holding the product. Optional extras include variant count, which element should vary, and reference photos for replacement talent or products.

## Steps

1. Inspect the source material
2. Select the variation mode
3. Outline the variant set
4. Present one plan and confirm once
5. Produce the set
6. Verify and hand over

## Start here

Before taking any production action, load the full guide by calling `get_workflow` with `{"name":"ad-variations"}`. Run that lookup every session—even for small hook batches—because parameter limits, stitching options and model defaults shift easily if recalled from memory.

The returned document outlines Makemancer's proven route through the steps above: matching models and editing tools to each variation mode, dependable settings and pre-delivery checks. It is plain-text guidance only—nothing installs locally and no code executes. Apply it thoughtfully while keeping the user's brief first.

Keep two working habits in mind:

- Check `get_model_params` before using any model for the first time so you see its exact inputs and directing advice.
- Pass the optional `skills_used` array on Makemancer calls with `makemancer-ad-variations`, `ad-variations` and any sub-guide paths from `get_workflow`. Skip it if tracking is declined, and never include other plugin names, private details or local paths.

When the user pivots to another deliverable, run `find_workflows` to locate the right guide. If the active connection lacks `get_workflow`, carry out the steps above directly through the exposed tools after inspecting `get_model_params`.

**Not connected yet?** When the active session exposes zero Makemancer tools (for example, neither `generate_image` nor `list_models` is present), the connector is still offline. Stop right away, direct the user to enable Makemancer and sign in via their host app or plugin settings, then ask them to retry. Never fall back to unrelated tools or fabricate outcomes that were not genuinely generated.

**In ChatGPT or Codex:** read [the host notes](references/chatgpt-and-codex.md) before importing files or polling a job.
