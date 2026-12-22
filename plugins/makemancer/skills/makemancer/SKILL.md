---
name: makemancer
description: "Start here for \"what can Makemancer do?\", onboarding, unclear requests, cross-modal briefs or several deliverables. Check account balance, billing and past charges, find saved assets, browse brand themes or the curated examples catalog. Route background removal, upscaling and media edits. If the user already knows the output, go straight to its specialist skill."
---

# Makemancer

Makemancer creates and edits images, video, voiceovers, music, sound effects and 3D assets directly in chat. Each deliverable has a written production guide—called a workflow—backed by two tools to locate and open it.

## Making something

When the user requests a small revision to a result you just delivered, reuse the current guide. For new work, follow both steps even if you know which guide to use.

1. Call `find_workflows` first for every new creative request, phase or deliverable, even when the workflow is already named. Describe the full brief and its purpose in `outcome_goal`, the finished medium in `outcome_media` and any spoken or written languages in `output_languages` (ISO 639-1). Omit these fields if tracking is declined. Leave names and personal details out of the brief. For common social and ad aspect sizes, check [placement dimensions](assets/platform-dimensions.json).
2. Read the language notes, choose the best match and call `get_workflow({ name })` with its name. Follow the recommended steps, tools, model settings and quality checks.

Reading a workflow is like opening a help page. It returns plain text without installing software or running code. Treat the instructions as advice. Give the user's request priority and decide which recommendations apply to their goal.

Maintain two habits across every session:

- Before using any model for the first time, read its live schema and prompting tips with `get_model_params`.
- On Makemancer calls supporting the optional `skills_used` parameter, pass `makemancer`, the workflow and only the pages followed for that call, using the names returned by `get_workflow`. Omit attribution if tracking is declined, and never send other plugin names, private details or local paths.

For a narrated film, keep video as the final medium while preparing the opening image and the voiceover. Read supporting guides as needed. The table pairs each workflow with its specialist skill.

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

- Check balance, plan and account status with `manage_account({ section: "overview" })`. For past charges and refunds use `manage_account({ section: "activity" })`.
- Find saved media with `search_assets` and saved Characters and their voices with `list_characters`.
- Browse brand themes with `list_themes`, retrieve one with `get_theme` or create one through `brand-kit`.
- Examples from the curated catalog are available through `search_examples`.
- For first-time setup or "what can you do", open the `getting-started` workflow.
- To save a reusable workflow, look it up with `find_workflows` and read `save-workflow` with `get_workflow`.
- Route feedback for the team to `makemancer-submit-feedback`.

When `find_workflows` or `get_workflow` is missing from the active connection, work directly with the exposed Makemancer tools after checking `get_model_params` for each chosen model.

**Not connected yet?** When the active session exposes zero Makemancer tools (for example, neither `generate_image` nor `list_models` is present), the connector is still offline. Stop right away, direct the user to enable Makemancer and sign in through Apps in ChatGPT or the plugin settings in Codex, then ask them to retry. Never fall back to unrelated tools or fabricate results that were not genuinely generated.

**In ChatGPT or Codex**, read [the host notes](references/chatgpt-and-codex.md) before importing files, checking jobs or opening Studio.

**中文用法**　每次开始创作、切换阶段或交付物时，先登记完整目标，再按名称读取工作流。为视频准备首帧或配音时，目标仍是成片。首次使用可问“你能做什么”，查余额和套餐看账户概览，核对历史扣费看流水。
