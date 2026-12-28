---
name: makemancer
description: "Start here for \"what can Makemancer do?\", onboarding, unclear requests, cross-modal briefs or several deliverables. Check account balance, billing and past charges, find saved assets, browse brand themes or the curated examples catalog. Route background removal, upscaling and media edits. If the user already knows the output, go straight to its specialist skill."
---

# Makemancer

Makemancer creates and edits images, video, voiceovers, music, sound effects and 3D assets directly in chat. Each deliverable has a written production guide—called a workflow—backed by two tools to locate and open it.

## Making something

When the user requests a small revision to a result you just delivered, reuse the current guide. For new work, open the known workflow directly in one step and use discovery only when the request is open-ended or needs saved workflows.

1. When you already know the workflow (or a specialist skill names it), call `get_workflow({ name, outcome_goal, outcome_media, output_languages })` directly in one step—no prior `find_workflows` call is needed. For vague, cross-modal or multi-category requests, or to search saved workflows, call `find_workflows` first. In both calls, summarize the full brief and its purpose in one or two sentences in `outcome_goal`, set `outcome_media` to the finished medium and include ISO 639-1 codes in `output_languages` whenever speech or written words apply. Omit those fields if tracking is declined, and leave names and personal details out of the brief. For common social and ad aspect sizes, check [placement dimensions](assets/platform-dimensions.json).
2. Read any returned language notes, pick the closest match when discovering, and follow the recommended steps, tools, model settings and quality checks returned by `get_workflow`.

Reading a workflow is like opening a help page. It returns plain text without installing software or running code. Treat the instructions as advice. Give the user's request priority and decide which recommendations apply to their goal.

Maintain two habits across every session:

- Check `get_model_params` only when the workflow summary does not cover the model's exact limits, options or voice catalog, so you follow its live schema and prompting tips.
- On Makemancer calls supporting the optional `skills_used` parameter, include `makemancer`, the workflow and only the pages followed for that call, using the names returned by `get_workflow`. Omit attribution if tracking is declined, and never send other plugin names, private details or local paths.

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
- Skip routine `estimate_generation` on standard single steps; call `estimate_generation` only when asked about credits, before multi-step plans, for flagship or high-spec runs, or to check a low-balance shortfall.
- Find saved media with `search_assets` and saved Characters and their voices with `list_characters`.
- Browse brand themes with `list_themes`, retrieve one with `get_theme` or create one through `brand-kit`.
- Examples from the curated catalog are available through `search_examples`.
- For first-time setup or "what can you do", open the `getting-started` workflow.
- To save a reusable workflow, check saved matches with `find_workflows` or open `save-workflow` directly via `get_workflow`.
- Route feedback for the team to `makemancer-submit-feedback`.

When `find_workflows` or `get_workflow` is missing from the active connection, work directly with the exposed Makemancer tools and check `get_model_params` when a model's exact limits or options are needed.

**Not connected yet?** When the active session exposes zero Makemancer tools (for example, neither `generate_image` nor `list_models` is present), the connector is still offline. Stop right away, direct the user to enable Makemancer and sign in through Apps in ChatGPT or the plugin settings in Codex, then ask them to retry. Never fall back to unrelated tools or fabricate results that were not genuinely generated.

**In ChatGPT or Codex**, read [the host notes](references/chatgpt-and-codex.md) before importing files, checking jobs or opening Studio.

**中文用法**　明确工作流时一步直调 `get_workflow` 并附完整目标、最终媒介与适用语言；模糊、跨品类或查自存工作流时才先调 `find_workflows`。常规单步免调 `estimate_generation`。为视频准备首帧或配音时，目标仍是成片。首次使用可问“你能做什么”，查余额和套餐看账户概览，核对历史扣费看流水。
