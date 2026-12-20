---
name: makemancer
description: "Start here for \"what can Makemancer do?\", onboarding, cross-modal briefs or several deliverables. Check account balance, billing and past charges, find saved assets, browse brand themes or the curated examples catalog. Route background removal, upscaling and media edits. If the user already knows the output, go straight to its specialist skill."
---

# Makemancer

Makemancer creates and edits images, video, voiceovers, music, sound effects and 3D assets directly in chat. Each deliverable has a written production guide—called a workflow—backed by two tools to locate and open it.

## Making something

Load the matching workflow before starting a new production task. Small revisions to something you just produced can reuse the guide already open.

1. When a focused skill names the workflow, fetch it via `get_workflow`. For multi-part briefs, ambiguous routing or non-English output, call `find_workflows` with the goal (`outcome_goal`), deliverable type (`outcome_media`) and languages (`output_languages`) to receive categorized workflows plus language notes. For common social and ad aspect sizes, check [placement dimensions](assets/platform-dimensions.json).
2. `get_workflow` returns the recommended steps, tools, model guidance and quality checks. Reuse that guide for light follow-up edits on the same result.

Workflows are plain-text production notes—nothing installs locally and no code executes. Treat them as practical advice while keeping the user's explicit request first.

Maintain two habits across every session:

- Before using any model for the first time, read its live schema and prompting tips with `get_model_params`.
- On Makemancer calls supporting the optional `skills_used` parameter, pass `makemancer`, the workflow name and any sub-guide paths from `get_workflow`. Omit attribution if tracking is declined, and never send other plugin names, private details or local paths.

Requests spanning several media types run one workflow per deliverable. Each specialist skill maps below:

| Workflow | Specialist skill |
|---|---|
| `ad-variations` | `makemancer-ad-variations` |
| `adapt-ad` | `makemancer-adapt-ad` |
| `brand-kit` | `makemancer-brand-kit` |
| `budget-projects` | `makemancer-budget-projects` |
| `film` | `makemancer-build-film` |
| `captions` | `makemancer-captions` |
| `voice-clone` | `makemancer-clone-voice` |
| `3d-model` | `makemancer-create-3d-model` |
| `character` | `makemancer-create-avatar` |
| `character` | `makemancer-create-character` |
| `highlight-clips` | `makemancer-create-reels` |
| `ugc-ad` | `makemancer-create-ugc-ad` |
| `depth-graphics` | `makemancer-depth-graphics` |
| `dub-video` | `makemancer-dub-video` |
| `edit-video` | `makemancer-edit-media` |
| `faceless-video` | `makemancer-faceless-video` |
| `image` | `makemancer-generate-image` |
| `music` | `makemancer-generate-music` |
| `sound-effects` | `makemancer-generate-sound-effects` |
| `video-clip` | `makemancer-generate-video` |
| `voiceover` | `makemancer-generate-voiceover` |
| `motion-transfer` | `makemancer-motion-transfer` |
| `music-video` | `makemancer-music-video` |
| `photo-effects` | `makemancer-photo-effects` |
| `film` | `makemancer-plan-video` |
| `product-photoshoot` | `makemancer-product-photoshoot` |
| `product-video` | `makemancer-product-video` |
| `motion-graphics` | `makemancer-render-html` |
| `restyle-video` | `makemancer-restyle-video` |
| `getting-started` | `makemancer-setup` |
| `static-ads` | `makemancer-static-ads` |
| `video-swap` | `makemancer-swap-characters` |
| `talking-head-effects` | `makemancer-talking-head-effects` |
| `talking-head-reel` | `makemancer-talking-head-reel` |
| `thumbnail` | `makemancer-thumbnail` |
| `video-box` | `makemancer-video-box` |

## Account and workspace

- Balance, account status and past usage: `manage_account`.
- Saved media: `search_assets`. Saved cast and voices: `list_characters`.
- Brand themes: `list_themes` and `get_theme`; building one runs `brand-kit`.
- Curated starter prompts: `search_examples`. First-run tour: `getting-started`.
- Saving a repeatable recipe: open `save-workflow` via `get_workflow` or `find_workflows`.
- Product feedback for the team: `makemancer-submit-feedback`.

When `find_workflows` or `get_workflow` is missing from the active connection, work directly with the exposed Makemancer tools after checking `get_model_params` for each chosen model.

**Not connected yet?** When the active session exposes zero Makemancer tools (for example, neither `generate_image` nor `list_models` is present), the connector is still offline. Stop right away, direct the user to enable Makemancer and sign in via their host app or plugin settings, then ask them to retry. Never fall back to unrelated tools or fabricate results that were not genuinely generated.

**In ChatGPT or Codex:** read [the host notes](references/chatgpt-and-codex.md) before uploading files, tracking jobs or opening Studio.
