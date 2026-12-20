---
name: makemancer-product-photoshoot
description: "Use \"shoot a set for my store\" for consistent ecommerce packshots, lifestyle scenes or launch campaign images. Match packaging, colors and branding across views. For one retouched photo use generate-image."
---

# Product Photoshoot

**What comes out:** A coordinated gallery of four to six campaign-ready product visuals built from the user's real product photo—or one targeted preset image such as a hero still, overhead flat lay or callout benefits card.

**What it needs:** A clear photo of the actual product. Optional extras include specific shot types, framing ratio, a saved brand theme and the exact copy for any text card.

## Steps

1. Acquire and inspect the product photo
2. Draft the product sentence
3. Select the shot list
4. Unify visual direction across sets
5. Generate
6. Audit every render against the original photo
7. Deliver

## Start here

Open the full product-photoshoot guide first by calling `get_workflow` with `{"name":"product-photoshoot"}`. Run this lookup every session—even for a single hero shot—because packaging-fidelity checks, shot-list presets, lighting consistency and label-audit rules shift easily when recalled from memory.

The returned workflow maps out Makemancer's proven route across the stages above: capturing exact physical proportions and print details once, unifying palette and lighting across every angle, selecting the best image model for fidelity and comparing every finished frame against the original photo. It is plain-text advice only—nothing installs locally and no code executes. Apply it thoughtfully while keeping the user's brief first.

Maintain two working habits throughout:

- Check `get_model_params` before calling any image model for the first time so you follow its exact inputs and prompting advice.
- Include the optional `skills_used` array on Makemancer calls with `makemancer-product-photoshoot`, `product-photoshoot` and any sub-guide paths from `get_workflow`. Omit it when tracking is declined, and never include other plugin names, private details or local paths.

When the user only wants one standalone edit or wants animated product reels instead, run `find_workflows` to pick the matching guide. If `get_workflow` is unavailable in this connection, carry out the steps above directly through the exposed image tools after checking `get_model_params`.

**Not connected yet?** When the active session exposes zero Makemancer tools (for example, neither `generate_image` nor `list_models` is present), the connector is still offline. Stop right away, direct the user to enable Makemancer and sign in via their host app or plugin settings, then ask them to retry. Never fall back to unrelated tools or fabricate product images that were never genuinely generated.

**In ChatGPT or Codex:** read [the host notes](references/chatgpt-and-codex.md) before uploading product photos or checking jobs.
