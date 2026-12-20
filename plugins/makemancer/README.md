# Makemancer

Makemancer creates images, films, music, voiceovers and 3D models. Translate dialogue, revise a composition or save your own production workflow.

## Install

In Claude Code:

```
/plugin marketplace add makemancer/makemancer-marketplace
/plugin install makemancer@makemancer-marketplace
```

In Claude, open **Plugins**, choose **Add**, then **Add marketplace**, add `makemancer/makemancer-marketplace`, then add Makemancer and press **Finish setup** to sign in. If the marketplace cannot be added, upload the plugin ZIP from https://makemancer.com/connect#claude under **Plugins**, **Add**, **Upload plugin**.

In OpenClaw, install the plugin from ClawHub for the skills, then add the server and sign in (a plugin's own MCP entry cannot sign in with OAuth):

```
openclaw plugins install clawhub:@makemancer/plugin --accept-capabilities
openclaw plugins enable makemancer
openclaw mcp add makemancer --url https://makemancer.com/api/mcp --transport streamable-http --auth oauth
openclaw mcp login makemancer
```

Cursor, Grok Bot, Hermes Agent, VS Code and other MCP apps: see https://makemancer.com/connect.

## How it works

This plugin bundles skills (workflow instructions for the agent) and connects to the Makemancer remote MCP server at `https://makemancer.com/api/mcp`. You sign in with OAuth when you first connect. The plugin contains no local code; every generation runs on the Makemancer service.

## What data leaves your machine

When the agent calls a Makemancer tool, it sends the request to the Makemancer server: your prompts and settings, any media you upload or link, and the names of the skills it followed (the optional `skills_used` field, which you can decline). The server forwards generation requests to the model providers that run the selected model, stores the results in your Makemancer media library, and charges credits to your account. See the [privacy policy](https://makemancer.com/privacy) and [terms](https://makemancer.com/terms).

## Skills

- `makemancer`
- `makemancer-ad-variations`
- `makemancer-adapt-ad`
- `makemancer-brand-kit`
- `makemancer-budget-projects`
- `makemancer-build-film`
- `makemancer-captions`
- `makemancer-clone-voice`
- `makemancer-create-3d-model`
- `makemancer-create-avatar`
- `makemancer-create-character`
- `makemancer-create-reels`
- `makemancer-create-ugc-ad`
- `makemancer-depth-graphics`
- `makemancer-dub-video`
- `makemancer-edit-media`
- `makemancer-faceless-video`
- `makemancer-generate-image`
- `makemancer-generate-music`
- `makemancer-generate-sound-effects`
- `makemancer-generate-video`
- `makemancer-generate-voiceover`
- `makemancer-motion-transfer`
- `makemancer-music-video`
- `makemancer-photo-effects`
- `makemancer-plan-video`
- `makemancer-product-photoshoot`
- `makemancer-product-video`
- `makemancer-render-html`
- `makemancer-restyle-video`
- `makemancer-setup`
- `makemancer-static-ads`
- `makemancer-submit-feedback`
- `makemancer-swap-characters`
- `makemancer-talking-head-effects`
- `makemancer-talking-head-reel`
- `makemancer-thumbnail`
- `makemancer-video-box`

## Support

https://makemancer.com/help · support@makemancer.com

Skills adapted from an Apache-2.0 project; see NOTICE in the repository.
