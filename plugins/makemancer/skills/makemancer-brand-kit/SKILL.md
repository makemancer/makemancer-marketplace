---
name: makemancer-brand-kit
description: "Use \"import my brand\" or \"match our website\" to save a brand theme with logo files, fonts and colors for future images and videos. For a logo overlay on one clip, use edit-media."
---

# Brand Kit

**What comes out:** A saved brand theme built from the company's website or files—palette hex values, typography, transparent logos, tone, tagline, audience and product photos—so future stills, ads and clips stay on brand.

**What it needs:** The brand's domain or business name. Optional extras include logo files, font files, brand guidelines, product shots or screenshots if automated access fails.

## Steps

1. Identify the brand
2. Inspect the official site
3. Gather approved materials
4. Store source assets
5. Confirm colours and logos
6. Write the theme
7. Explain how to reuse it

## Start here

Start by loading the full guide via `get_workflow` with `{"name":"brand-kit"}` before taking any other step. Run this lookup every time, even if setting up a kit feels familiar, because theme schema fields, asset checks and storage rules change easily when guessed from memory.

The returned workflow details Makemancer's recommended sequence for the steps above: gathering clean original assets, checking logo transparency, structuring theme fields and confirming details before saving. It is plain-text documentation only—nothing installs locally and no code executes. Use it as practical guidance while keeping the user's preferences first.

Maintain two habits across your calls:

- Read `get_model_params` before using any generation or cleanup model for the first time so you follow its exact options and guidance.
- Attach the optional `skills_used` list on Makemancer calls with `makemancer-brand-kit`, `brand-kit` and any sub-guide paths from `get_workflow`. Leave tracking out when declined, and never pass other plugin names, sensitive data or local paths.

Should the task shift into creating an ad or editing footage, call `find_workflows` to pick the matching guide. If `get_workflow` is unavailable in the active connection, perform the steps above directly through the exposed theme and asset tools after checking `get_model_params`.

**Not connected yet?** When the active session exposes zero Makemancer tools (for example, neither `generate_image` nor `list_models` is present), the connector is still offline. Stop right away, direct the user to enable Makemancer and sign in via their host app or plugin settings, then ask them to retry. Never fall back to unrelated tools or fabricate a saved kit or media result that was not genuinely created.

**In ChatGPT or Codex:** read [the host notes](references/chatgpt-and-codex.md) before uploading files or checking jobs.
