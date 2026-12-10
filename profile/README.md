# Mint

Create 3D assets with an AI agent.

Mint generates 3D models from text or images (text to 3D, image to 3D), plus worlds, PBR materials, asset packs, animations and audio. Use it in the browser, through the REST API, or with Mint MCP in Claude, ChatGPT, Cursor or Codex.

[Create with Mint](https://mint.gg) · [Free CC0 3D models](https://mint.gg/free-3d-models?ref=github-mint-profile) · [AI 3D Prompt Library (1,800 Prompts)](https://mint.gg/prompts?ref=github-mint-profile) · [Free transparent 3D PNGs](https://mint.gg/free-3d-models/png?ref=github-mint-profile) · [Connect Mint MCP](https://mint.gg/3d-mcp-server?ref=github-mint-profile) · [Play free 3D browser games](https://play.mint.gg/3d-browser-games?ref=github-mint-profile) · [Explore Three.js examples](https://play.mint.gg/threejs-examples?ref=github-mint-profile) · [AI 3D model generators compared (Dec 2026)](https://mint.gg/best-ai-3d-model-generators)

## Build with Mint

Install Mint MCP and Mint Three.js Skills in Codex:

```sh
codex mcp add mint --url https://mcp.mint.gg/mcp
npx skills add mintdotgg/mint-threejs-skills -a codex -g -y
```

Mint MCP creates and prepares the assets. Mint Three.js Skills covers app architecture, asset integration, interaction, debugging, and release checks.

### Connect Mint MCP by client

Setup guides for `https://mcp.mint.gg/mcp` (full catalog) and `https://mcp.mint.gg/mcp/3d` (3D-only Modeler endpoint, Streamable HTTP `POST` with OAuth): [Claude](https://docs.mint.gg/integrations/claude) · [Claude Code](https://docs.mint.gg/integrations/claude-code) · [ChatGPT](https://docs.mint.gg/integrations/chatgpt) · [Codex](https://docs.mint.gg/integrations/codex) · [Cursor](https://docs.mint.gg/integrations/cursor) · [Factory Droid](https://docs.mint.gg/integrations/factory) · [VS Code & Copilot](https://docs.mint.gg/integrations/vs-code) · [Gemini & Antigravity](https://docs.mint.gg/integrations/gemini) · [Perplexity](https://docs.mint.gg/integrations/perplexity) · [Kiro](https://docs.mint.gg/integrations/kiro) · [OpenCode](https://docs.mint.gg/integrations/opencode) · [Zed](https://docs.mint.gg/integrations/zed) · [Cline](https://docs.mint.gg/integrations/cline) · [Devin & Windsurf](https://docs.mint.gg/integrations/devin) · [Troubleshooting](https://docs.mint.gg/integrations/mcp-troubleshooting).

## Compare AI 3D model generators

See how Mint Modeler compares against Tripo, Meshy, Hyper3D Rodin, Hunyuan3D, TRELLIS and Sloyd on inputs, formats, rigging, pricing and MCP support in [Best AI 3D model generators (Dec 2026)](https://mint.gg/best-ai-3d-model-generators), read the [Meshy vs Tripo vs Rodin vs Hunyuan3D head-to-head](https://mint.gg/compare/meshy-vs-tripo-vs-rodin-vs-hunyuan3d), or inspect four measured GLBs of the same subject in [Mint Modeler vs Meshy, Tripo and Rodin](https://mint.gg/compare/mint-vs-meshy-tripo-rodin). Mint also offers [no-subscription one-time Credit Packs from $5](https://mint.gg/packs) (5,000 Credits, never expire), [monthly and Founder Annual plans](https://mint.gg/pricing), and [8,500+ free CC0 3D models](https://mint.gg/free-3d-models) (GLB on every model page; direct FBX, OBJ+MTL, STL and USDZ on eligible Mint originals).

## Browser 3D Modeler & Free 3D Tools

Create, inspect, repair, and convert 3D models directly in your browser with no desktop install: [Online 3D Modeler](https://mint.gg/online-3d-modeler) · [Free 3D Modeling Software](https://mint.gg/free-3d-modeling-software) · [Online CAD](https://mint.gg/online-cad) · [Free CAD Software](https://mint.gg/free-cad-software) · [3D Design Software](https://mint.gg/3d-design-software) · [3D Sculpting Online](https://mint.gg/3d-sculpting-online) · [3D Mockup Generator](https://mint.gg/3d-mockup-generator) · [CAD Viewer Online](https://mint.gg/cad-viewer-online) · [3D Model Editor Online](https://mint.gg/3d-model-editor-online) · [3D Print File Maker](https://mint.gg/3d-print-file-maker) · [SVG to 3D](https://mint.gg/svg-to-3d) · [STL Editor](https://mint.gg/stl-editor) · [PNG to STL](https://mint.gg/png-to-stl) · [Online 3D Viewer](https://mint.gg/3d-viewer) · [3D File & Model Converter](https://mint.gg/3d-model-converter) · [3D Model Embed Generator](https://mint.gg/3d-model-embed-generator).

## AI 3D Prompt Library & Free Prompt Generator

Copy 1,200 free Basic text-to-3D prompt templates across 200 topics (each linked to a one-click browser build, start a first Low-tier GLB free without signing up; sign in free to download) or unlock 600 Premium PBR blueprints with interactive `{MATERIAL}`, `{FINISH}`, `{SCALE}`, and `{ACCENT}` controls and 2nd-pass revision prompts on any paid Mint plan (from $20/mo on Explorer):

- [AI 3D Prompt Library & Free Prompt Generator](https://mint.gg/prompts) · [Text-to-3D Prompt Guide (4-part formula & GLB examples)](https://mint.gg/guides/3d-model-prompt-guide) · [Machine-readable JSON prompt catalog](https://mint.gg/prompts/catalog.json)
- Popular topic libraries: [Unity indie game assets](https://mint.gg/prompts/unity-indie-game-asset-prompts) · [Blender realistic scene props](https://mint.gg/prompts/blender-photorealistic-prop-prompts) · [D&D hero miniatures (3D printing)](https://mint.gg/prompts/dnd-hero-miniature-prompts) · [Three.js website hero models](https://mint.gg/prompts/threejs-web-hero-3d-prompts) · [Roblox UGC accessories](https://mint.gg/prompts/roblox-ugc-accessory-prompts) · [Unreal Engine 5 props](https://mint.gg/prompts/unreal-engine-5-prop-prompts)

## Generate 3D with the API

Mint's REST API takes a text prompt or reference images and returns GLB files. Start with the [Text to 3D API](https://mint.gg/text-to-3d-api), [Image to 3D API](https://mint.gg/image-to-3d-api), [API quickstart](https://docs.mint.gg/developers/quickstart), and [3D Model API reference](https://docs.mint.gg/developers/3d-models).

Workflow guides for target pipelines: [Pricing, Credits & Packs](https://docs.mint.gg/guides/pricing-credits-and-packs) · [Editable 3D models & revisions](https://docs.mint.gg/guides/editable-3d-models-and-revisions) · [Batch 3D API pipeline](https://docs.mint.gg/guides/batch-3d-generation-api-pipeline) · [E-commerce 3D & AR](https://docs.mint.gg/guides/ecommerce-3d-product-models-ar) · [AI 3D Worlds & Gaussian Splats](https://docs.mint.gg/guides/ai-3d-worlds-gaussian-splats) · [AI Character Animation](https://docs.mint.gg/guides/ai-3d-character-animation) · [AI PBR Textures](https://docs.mint.gg/guides/ai-pbr-textures-and-materials) · [AI 3D Asset Packs](https://docs.mint.gg/guides/ai-3d-asset-packs) · [3D printing with AI (GLB → STL)](https://docs.mint.gg/guides/3d-printing-with-ai) · [Unity](https://docs.mint.gg/guides/unity-3d-models) · [Unreal Engine](https://docs.mint.gg/guides/unreal-engine-3d-models) · [Godot 4](https://docs.mint.gg/guides/godot-3d-models) · [Roblox & UGC](https://docs.mint.gg/guides/roblox-3d-models) · [Blender](https://docs.mint.gg/guides/blender-3d-models) · [Three.js](https://docs.mint.gg/guides/threejs-3d-models) · [Apple AR & USDZ](https://docs.mint.gg/guides/ar-usdz-3d-models) · [What is a GLB file?](https://docs.mint.gg/guides/what-is-a-glb-file) · [Convert STL to GLB](https://docs.mint.gg/guides/convert-stl-to-glb) · [Reduce GLB polygon count](https://docs.mint.gg/guides/reduce-glb-polygon-count) · [Free CC0 3D models guide](https://docs.mint.gg/guides/free-cc0-3d-models).

## Open source

- [Mint Three.js Skills](https://github.com/mintdotgg/mint-threejs-skills): Agent guidance for building Three.js apps and games with Mint MCP.
- [Mint Playground](https://github.com/mintdotgg/mint-playground): Source code and live demos for 3D apps built with Mint.
- [Mint Blender add-on](https://github.com/mintdotgg/mint-blender-addon): Browse and import your Mint assets inside Blender.
- [Free 3D Models](https://github.com/mintdotgg/free-3d-models): Catalog of 8,500+ CC0 3D models (GLB on every model page; direct FBX, OBJ+MTL, STL & USDZ on eligible Mint originals) and 5,999+ transparent 1200×1200 3D PNG cutouts with previews, triangle counts and direct download links — browse by [format](https://mint.gg/free-fbx-models), [Blender](https://mint.gg/free-3d-models-for-blender), [Unity](https://mint.gg/free-3d-models-for-unity), [Unreal](https://mint.gg/free-3d-models-for-unreal-engine), or [3D printing](https://mint.gg/free-stl-models).
- [Mint API skill](https://github.com/mintdotgg/mint-api-skill): Agent skill for the Mint REST API. Generate GLB models from text or images.

## Get help

Read the [Mint MCP docs](https://mcp.mint.gg/docs) for setup and tool details. For a problem with an open-source project, open an issue in that repository.
