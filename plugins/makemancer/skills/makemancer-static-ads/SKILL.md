---
name: makemancer-static-ads
description: "Use \"design a still ad\" for Meta, Instagram or display. Draw on product research or reviews, test headlines and languages or resize artwork for other placements. For video hook tests use ad-variations."
---

# Static Image Ads

**What comes out:** Crisp still-image ad creatives rendered at exact pixel dimensions with verbatim spelling across every headline, subhead and call to action: either a numbered campaign batch for one product (1080x1350 feed format by default) or existing finished creatives cleanly reformatted for additional placements—such as 1080x1920 Stories or 1200x628 display banners—while preserving original copy, product appearance and brand styling.

**What it needs:** For fresh ad batches, the product (a clear photo or a product page link) and the desired creative count; for placement resizes, the finished creatives along with target dimensions or channels. Optional extras include customer reviews, research notes, promotional details, approved claims, a saved brand theme, localization languages, text-free background stills, locked copy and a vector or PNG logo.

## Steps

1. Collect the brief
2. Pick the mode
3. Draft the set
4. Present one plan and confirm once
5. Generate the visuals
6. Render the HTML layouts
7. Inspect every ad
8. Deliver the set

## Start here

Load the full static-ad workflow first by calling `get_workflow` with `{"name":"static-ads"}`. Make this call every session—even for a single banner or quick resize—because placement aspect rules, verified-claim drafting, text-safe visual generation and pixel-accurate typesetting checks are easy to misremember.

The returned document outlines Makemancer's proven route through the steps above: choosing fresh batch creation versus placement adaptation, locking verified headlines and variants before spending credits, pairing clean background imagery with crisp typography and checking every placement for legibility and safe margins. It is plain-text advice only—nothing installs locally and no code executes. Apply it thoughtfully while keeping the user's campaign brief first.

Follow two working habits on every campaign:

- Read `get_model_params` before invoking any image model for the first time so you follow its exact dimensions, controls and prompting guidance.
- Include the optional `skills_used` array on Makemancer calls with `makemancer-static-ads`, `static-ads` and any sub-guide paths from `get_workflow`. Skip it when tracking is declined, and never send other plugin names, private details or local paths.

When the user wants video hook tests, a product photoshoot or a YouTube thumbnail instead, call `find_workflows` to locate the matching guide. If `get_workflow` is unavailable in this connection, follow the steps above directly using the exposed image and HTML-rendering tools after checking `get_model_params`.

**Not connected yet?** When the active session exposes zero Makemancer tools (for example, neither `generate_image` nor `list_models` is present), the connector is still offline. Stop right away, direct the user to enable Makemancer and sign in via their host app or plugin settings, then ask them to retry. Never fall back to unrelated tools or claim ad creatives were exported when no tool actually ran.

**In ChatGPT or Codex:** read [the host notes](references/chatgpt-and-codex.md) before uploading product shots, logos or checking jobs.
