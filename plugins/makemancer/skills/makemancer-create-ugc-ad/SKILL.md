---
name: makemancer-create-ugc-ad
description: "Use \"make a UGC ad\" for a scripted vertical testimonial, creator demo, unboxing or problem-solution story. Show the presenter using the product across shots with spoken lines. For a product-only reveal use product-video."
---

# Create UGC Ad

**What comes out:** A vertical creator-style product spot, running roughly 8 to 45 seconds, showing a relatable host demonstrating and talking through the product in a lived-in home or everyday space as though filmed naturally on a phone.

**What it needs:** A clear product photo or product link. Optional additions include a presenter photo or saved Character, a draft script, approved product claims, desired runtime and spoken language.

## Steps

1. Collect the brief
2. Select the format
3. Lock the product and creator
4. Structure clip lengths
5. Draft the script
6. Build storyboard strips
7. Render the clips
8. Verify every clip
9. Assemble and deliver

## Start here

Start by loading the full production guide through `get_workflow` with `{"name":"ugc-ad"}`. Run this lookup every time—even for short testimonial spots—because storyboard strip pacing, speech-to-shot timing and video model constraints change quickly if guessed from memory.

The returned document lays out Makemancer's dependable route across the steps above: locking presenter and product consistency before animating, matching spoken beats to shot lengths, checking lip readability and stitching the finished vertical spot. It is plain-text direction only—nothing installs locally and no code executes. Apply it with judgment while keeping the user's brief in charge.

Follow two working habits on every run:

- Inspect `get_model_params` before calling any image, video or speech model for the first time so you use its exact controls and directing advice.
- Include the optional `skills_used` array on Makemancer calls with `makemancer-create-ugc-ad`, `ugc-ad` and any sub-guide paths from `get_workflow`. Skip it if the user declines tracking, and never pass other plugin names, private details or local paths.

If the user shifts to another ad format or variation test, call `find_workflows` to find the matching guide. When `get_workflow` is unavailable in the active connection, carry out the steps above directly with the exposed generation and editing tools after checking `get_model_params`.

**Not connected yet?** When the active session exposes zero Makemancer tools (for example, neither `generate_image` nor `list_models` is present), the connector is still offline. Stop right away, direct the user to enable Makemancer and sign in via their host app or plugin settings, then ask them to retry. Never fall back to unrelated tools or describe a finished ad that was never actually generated.

**In ChatGPT or Codex:** read [the host notes](references/chatgpt-and-codex.md) before uploading product shots or checking jobs.
