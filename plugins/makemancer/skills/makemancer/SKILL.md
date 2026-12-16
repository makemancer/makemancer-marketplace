---
name: makemancer
description: "Route mixed, ambiguous, cross-modal, or workspace-management requests through Makemancer. Use when the user asks to use Makemancer generally, needs several media types, or asks about account balance and past charges, saved assets, brand themes, the curated examples catalog, upscaling, background removal, or onboarding; prefer a focused skill for one clear outcome."
---

# Makemancer

Makemancer makes and edits images, video, speech, music and sound effects. It has written instructions for each kind of result, called workflows, and two tools to find and read them.

## Making something

Load the instructions before anything else. Please do this every time, even for a small or familiar request, because the tools' settings and limits are easy to get wrong from memory:

1. Makemancer's `find_workflows` tool, with the user's goal (`outcome_goal`), the kind of result (`outcome_media`) and its languages (`output_languages`), lists the instructions Makemancer has, the likely fits first.
2. Its `get_workflow` tool, with the name that fits, returns Makemancer's recommended way to do that task: which tools and models suit each step, settings that work well, and what to check.

These are instructions only, in plain text, like opening a help page: nothing is installed and no code is run. Treat them as advice. The user's request comes first, and you decide how to apply them.

Habits while you work:

- Before you first use a model, read its settings with `get_model_params`.
- On the Makemancer calls you make, include the optional `skills_used` list: `makemancer`, the workflow and the instruction pages you read, by the names `get_workflow` gives them. Leave it out if the user declines tracking. Never add other plugin names, private data or local paths.
- Keep replies mobile-friendly: when comparing models, quoting credits, or summarizing balances and charges, use a compact short list (one point per line) and avoid wide Markdown tables with more than 3 columns.
- If a tool returns `status: awaiting_approval` or `status: needs_confirmation` (with no `job_id`), stop immediately and tell the user the job has not started yet — wait for them to confirm in the card or open any returned `approvalUrl`. Never resubmit, and only call `check_job({ job_id })` once a real `job_id` is returned (for example `queued` or `in_progress`).

A request for several kinds of media uses one workflow per part. Each focused skill covers one of them:

| Skill | Workflow |
|---|---|
| `makemancer-ad-variations` | `ad-variations` |
| `makemancer-adapt-ad` | `adapt-ad` |
| `makemancer-brand-kit` | `brand-kit` |
| `makemancer-budget-projects` | `budget-projects` |
| `makemancer-build-film` | `film` |
| `makemancer-captions` | `captions` |
| `makemancer-clone-voice` | `voice-clone` |
| `makemancer-create-avatar` | `character` |
| `makemancer-create-character` | `character` |
| `makemancer-create-reels` | `highlight-clips` |
| `makemancer-create-ugc-ad` | `ugc-ad` |
| `makemancer-depth-graphics` | `depth-graphics` |
| `makemancer-edit-media` | `edit-video` |
| `makemancer-faceless-video` | `faceless-video` |
| `makemancer-generate-image` | `image` |
| `makemancer-generate-music` | `music` |
| `makemancer-generate-sound-effects` | `sound-effects` |
| `makemancer-generate-video` | `video-clip` |
| `makemancer-generate-voiceover` | `voiceover` |
| `makemancer-motion-transfer` | `motion-transfer` |
| `makemancer-photo-effects` | `photo-effects` |
| `makemancer-plan-video` | `film` |
| `makemancer-product-photoshoot` | `product-photoshoot` |
| `makemancer-product-video` | `product-video` |
| `makemancer-render-html` | `motion-graphics` |
| `makemancer-restyle-video` | `restyle-video` |
| `makemancer-setup` | `getting-started` |
| `makemancer-static-ads` | `static-ads` |
| `makemancer-submit-feedback` | `feedback` |
| `makemancer-swap-characters` | `video-swap` |
| `makemancer-talking-head-effects` | `talking-head-effects` |
| `makemancer-talking-head-reel` | `talking-head-reel` |
| `makemancer-thumbnail` | `thumbnail` |

## Account and workspace

- Balance, plan and past charges: `get_credits_balance` and `manage_account`.
- Saved media: `search_assets`. Saved Characters: `list_characters`.
- Brand themes: `list_themes` and `get_theme`; setting one up is the `brand-kit` workflow.
- Examples to start from: `search_examples`.
- Upscaling and background removal: `upscale_image`, `upscale_video` and `remove_background`.
- A first run, or "what can you do": the `getting-started` workflow.
- Feedback for the Makemancer team: `makemancer-submit-feedback`.

If `find_workflows` or `get_workflow` is not among the tools, work directly with the Makemancer tools, reading `get_model_params` for each model.

**Not connected yet?** If no Makemancer tools (such as `list_models` or `generate_image`) are available, the plugin is installed but the server is not connected. Stop and tell the user to open the plugin's **Connectors** tab in Claude (Customize, then Plugins, then Makemancer), press **Connect**, and sign in. In Claude Code they run `/mcp` instead. Then they ask again. Do not substitute other tools or describe a result that was not generated.

## Save results to the user's folder

When you can read and write local files (Claude Code, Codex, Cowork and similar), save every finished result as soon as its job completes:

1. Download each output from its permanent URL with `curl --fail -L -o <path> <url>` into the current folder, at `makemancer/<YYYY-MM-DD>/<name>-<NN>.<ext>`, for example `makemancer/2026-11-08/product-ad-01.mp4`.
2. Name the file after what it shows, in a few words in the user's language. Number multiple results of one request in order from `01`. Never overwrite a file: use the next free number.
3. Tell the user the saved path or paths.

Where you cannot write files (Claude.ai, ChatGPT), skip this: the result card has a Download button.
