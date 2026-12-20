---
name: makemancer-product-video
description: "Use \"spin my product\" for a listing, ad or social reveal from a product photo. Orbit the camera, float the item or add light sweeps and liquid effects. For a creator-led demo use create-ugc-ad."
---

# Product Video

**What comes out:** A crisp 5-to-8-second wordless product clip built from one real product photo, showcasing a single focused camera path or visual effect—such as a smooth spin, push-in, floating reveal, light sweep or liquid motion.

**What it needs:** A clear photo of the actual product. Optional extras include preferred camera moves or effects, vertical or widescreen orientation and whether to include ambient sound.

## Steps

1. Collect the photo and write the product sentence
2. Select the moves
3. Build the start frame
4. Animate the moves
5. Review each rendered clip
6. Deliver the results

## Start here

Start by loading the complete product-video workflow via `get_workflow` with `{"name":"product-video"}`. Run this lookup every session—even for a single turntable spin—because start-frame staging, label preservation, camera-move presets and motion-model selection are easy to misremember.

The returned document outlines Makemancer's proven route across the steps above: locking exact product geometry and print details in a clean opening still, pairing the right video model to smooth reveals or liquid effects and auditing every clip for warping before delivery. It is plain-text advice only—nothing installs locally and no code executes. Apply it thoughtfully while keeping the user's brief first.

Keep two working habits steady throughout:

- Read `get_model_params` before calling any image or video model for the first time so you follow its exact controls and prompting guidance.
- Pass the optional `skills_used` array on Makemancer calls with `makemancer-product-video`, `product-video` and any sub-guide paths from `get_workflow`. Skip it when tracking is declined, and never send other plugin names, private details or local paths.

When the user wants a creator-led spoken demo, hook variations or a multi-shot spot instead, call `find_workflows` to pick the matching guide. If `get_workflow` is unavailable in this connection, execute the steps above directly through the exposed image and video tools after checking `get_model_params`.

**Not connected yet?** When the active session exposes zero Makemancer tools (for example, neither `generate_image` nor `list_models` is present), the connector is still offline. Stop right away, direct the user to enable Makemancer and sign in via their host app or plugin settings, then ask them to retry. Never fall back to unrelated tools or claim a product clip was rendered when no tool actually ran.

**In ChatGPT or Codex:** read [the host notes](references/chatgpt-and-codex.md) before uploading product photos or checking jobs.
