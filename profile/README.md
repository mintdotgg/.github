# Mint

Create 3D assets with an AI agent.

Mint generates 3D models from text or images (text to 3D, image to 3D), plus worlds, PBR materials, asset packs, animations and audio. Use it in the browser, through the REST API, or with Mint MCP in Claude, ChatGPT, Cursor or Codex.

[Create with Mint](https://mint.gg) · [Credit Packs from $5](https://mint.gg/packs?ref=github-mint-profile) · [3D Bundles](https://mint.gg/bundles?ref=github-mint-profile) · [Plans & Pricing](https://mint.gg/pricing?ref=github-mint-profile) · [Custom 3D Modeling](https://mint.gg/3d-modeling-service?ref=github-mint-profile) · [Free CC0 3D models](https://mint.gg/free-3d-models?ref=github-mint-profile) · [AI 3D Prompt Library (1,800 Prompts)](https://mint.gg/prompts?ref=github-mint-profile) · [Free transparent 3D PNGs](https://mint.gg/free-3d-models/png?ref=github-mint-profile) · [Connect Mint MCP](https://mint.gg/3d-mcp-server?ref=github-mint-profile) · [Play free 3D browser games](https://play.mint.gg/3d-browser-games?ref=github-mint-profile) · [Explore Three.js examples](https://play.mint.gg/threejs-examples?ref=github-mint-profile) · [AI 3D model generators compared (Dec 2026)](https://mint.gg/best-ai-3d-model-generators)

## Build with Mint

### Quick Mint MCP setup (Claude & Cursor)

- **Full Mint MCP (`https://mcp.mint.gg/mcp`)** — generate, edit, animate & download custom 3D models, materials, worlds, and audio (OAuth; free library + parametric tools use 0 Credits; AI generation uses paid Credits, Credit Packs from [$5](https://mint.gg/packs?ref=github-mint-profile), plans [$20/mo or less](https://mint.gg/pricing?ref=github-mint-profile), save 25% yearly): [Add Mint to Claude](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Mint&connectorUrl=https%3A%2F%2Fmcp.mint.gg%2Fmcp) · [Add Mint to Cursor](https://cursor.com/link/mcp/install?name=mint&config=eyJ1cmwiOiJodHRwczovL21jcC5taW50LmdnL21jcCJ9)
- **Free 3D Models MCP (`https://mcp.mint.gg/mcp/library`, no account)** — search & preview CC0 GLB models: [Add to Claude](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Mint+Free+3D+Models&connectorUrl=https%3A%2F%2Fmcp.mint.gg%2Fmcp%2Flibrary) · [Add to Cursor](https://cursor.com/link/mcp/install?name=mint-library&config=eyJ1cmwiOiJodHRwczovL21jcC5taW50LmdnL21jcC9saWJyYXJ5In0%3D)
- **3D Print Maker MCP (`https://mcp.mint.gg/mcp/print`, no account)** — generate 222 kinds of parametric 3D-printable STL/3MF parts from plain words: [Add to Claude](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Mint+3D+Print+Maker&connectorUrl=https%3A%2F%2Fmcp.mint.gg%2Fmcp%2Fprint) · [Add to Cursor](https://cursor.com/link/mcp/install?name=mint-print&config=eyJ1cmwiOiJodHRwczovL21jcC5taW50LmdnL21jcC9wcmludCJ9)
- **8 Free Official Claude Directory Plugins (no Mint account, `/mcp/library`):** [Three.js Games and 3D Sites](https://claude.ai/plugins/id/b79b2e83-b79f-49ff-b64c-4a8d067921c0%40anthropic-plugin-directory) · [3D Models for Roblox, Unity, Unreal & Godot](https://claude.ai/plugins/id/755eefed-3135-4f41-a857-c0565c44a699%40anthropic-plugin-directory) · [3D Icons & Clip Art](https://claude.ai/plugins/id/453b5cba-7205-4ed3-866f-fcf88db09bac%40anthropic-plugin-directory) · [Vocabulary Trainer](https://claude.ai/plugins/id/1efe4309-1858-4ced-ba82-e6e1a05bd68e%40anthropic-plugin-directory) · [Learn to Draw](https://claude.ai/plugins/id/043cb8e3-6faf-4a75-80b2-18f4a13bd17a%40anthropic-plugin-directory) · [3D Museum](https://claude.ai/plugins/id/eef13eea-8584-4502-9288-728be6402ed4%40anthropic-plugin-directory) · [Text Adventure & RPG](https://claude.ai/plugins/id/e5d70716-272e-4f10-b56f-a9bbf88ace37%40anthropic-plugin-directory) · [Bedtime Stories for Kids](https://claude.ai/plugins/id/948afea4-2894-401f-8f9b-ccbe165cf57d%40anthropic-plugin-directory)
- **Try a free first request (0 Credits):** After adding Mint in Claude (choose **Continue**, select **Register automatically** if asked, then **Connect** if shown), ask: *"Use Mint to find a free CC0 treasure chest. Show me the model page and GLB link. Do not start a paid build."*
- **Commercial Packs & Done-For-You 3D:** [Credit Packs from $5](https://mint.gg/packs?ref=github-mint-profile) (5,000 non-expiring Credits, no subscription) · [Ready-made Commercial 3D Bundles ($19–$49)](https://mint.gg/bundles?ref=github-mint-profile) · [Custom 3D Modeling Service (single from $79, 10 for $490, 25 for $990)](https://mint.gg/3d-modeling-service?ref=github-mint-profile) · [Catalog 3D Migration](https://mint.gg/migrate-3d-catalog?ref=github-mint-profile)

### Find an existing model in Codex

The free library connector searches a subset of Mint’s CC0 catalog. It needs no Mint account, API key, or Credits. Add it from your terminal with the Codex CLI.

```sh
codex mcp add mint-library --url https://mcp.mint.gg/mcp/library
codex mcp list
```

Once `mint-library` appears, try this in a new Codex session.

> Find a low-poly pine tree for my scene using Mint’s free library. Show the triangle count, preview and GLB link. Tell me if the result is only a related model.

The connector provides `search_free_3d_models` for lookup and `show_free_3d_model` for previewing a returned slug. Using Claude? [Add Mint Free 3D Models to Claude in 1 click](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Mint+Free+3D+Models&connectorUrl=https%3A%2F%2Fmcp.mint.gg%2Fmcp%2Flibrary) (no Mint account). On `https://mcp.mint.gg/mcp`, `search_free_3d_models`, `show_free_3d_model`, and `make_simple_3d_model` (parametric GLB/STL parts) all cost 0 Credits.

### Generate a custom model in Codex

Custom generation requires a Mint account and paid Credits. To build a Three.js project with generated assets, install Mint MCP and Mint Three.js Skills together.

```sh
codex mcp add mint --url https://mcp.mint.gg/mcp
npx skills add mintdotgg/mint-threejs-skills -a codex -g -y
```

Mint MCP creates and prepares the assets. Mint Three.js Skills covers app architecture, asset integration, interaction, debugging, and release checks.

### Connect Mint MCP by client

Setup guides for Mint's [3D MCP server](https://mint.gg/3d-mcp-server) — `https://mcp.mint.gg/mcp` (full catalog) and `https://mcp.mint.gg/mcp/3d` (3D-only Modeler endpoint, Streamable HTTP `POST` with OAuth; AI generation uses a Mint account + paid Credits, Low builds use up to 2,000 Credits, Credit Packs from $5): [Claude](https://docs.mint.gg/integrations/claude) · [Claude Code](https://docs.mint.gg/integrations/claude-code) · [ChatGPT](https://docs.mint.gg/integrations/chatgpt) · [Codex](https://docs.mint.gg/integrations/codex) · [Cursor](https://docs.mint.gg/integrations/cursor) · [Factory Droid](https://docs.mint.gg/integrations/factory) · [VS Code & Copilot](https://docs.mint.gg/integrations/vs-code) · [Gemini & Antigravity](https://docs.mint.gg/integrations/gemini) · [Perplexity](https://docs.mint.gg/integrations/perplexity) · [Kiro](https://docs.mint.gg/integrations/kiro) · [OpenCode](https://docs.mint.gg/integrations/opencode) · [Zed](https://docs.mint.gg/integrations/zed) · [Cline](https://docs.mint.gg/integrations/cline) · [Devin & Windsurf](https://docs.mint.gg/integrations/devin) · [Troubleshooting](https://docs.mint.gg/integrations/mcp-troubleshooting).

## Compare AI 3D model generators

See how Mint Modeler compares against Tripo, Meshy, Hyper3D Rodin, Hunyuan3D, TRELLIS and Sloyd on inputs, formats, rigging, pricing and MCP support in [Best AI 3D model generators (Dec 2026)](https://mint.gg/best-ai-3d-model-generators), read the [Meshy vs Tripo vs Rodin vs Hunyuan3D head-to-head](https://mint.gg/compare/meshy-vs-tripo-vs-rodin-vs-hunyuan3d), or inspect four measured GLBs of the same subject in [Mint Modeler vs Meshy, Tripo and Rodin](https://mint.gg/compare/mint-vs-meshy-tripo-rodin). Mint also offers [no-subscription one-time Credit Packs from $5](https://mint.gg/packs) (5,000 Credits, never expire), [monthly and Founder Annual plans](https://mint.gg/pricing), and [9,659 free CC0 3D models](https://mint.gg/free-3d-models) (8,938 Mint originals + 721 external CC0 GLB imports; GLB on every model page; direct FBX, OBJ+MTL, STL and USDZ on eligible Mint originals).

## Browser AI 3D Generation & Free Local 3D Tools

- **Browser AI 3D generation (Mint account + paid Credits; Low builds use up to 2,000 Credits; Credit Packs from $5):** [AI 3D Model Generator](https://mint.gg/ai-3d-model-generator) · [Free vs paid AI 3D generators](https://mint.gg/free-ai-3d-model-generator) · [Image to 3D](https://mint.gg/image-to-3d) · [Text to 3D](https://mint.gg/text-to-3d)
- **Free local browser tools (no upload, no account):** [3D viewer](https://mint.gg/3d-viewer) · [GLB Editor](https://mint.gg/glb-editor) · [Online STL Viewer](https://mint.gg/stl-viewer) · [FBX Viewer](https://mint.gg/fbx-viewer) · [3MF Viewer](https://mint.gg/3mf-viewer) · [glTF validator](https://mint.gg/gltf-validator) · [Polygon Reducer](https://mint.gg/polygon-reducer) · [STL Repair](https://mint.gg/stl-repair) · [Voxelizer](https://mint.gg/voxelizer) · [3D File & Model Converter](https://mint.gg/3d-model-converter) · [GLB to FBX converter](https://mint.gg/glb-to-fbx) · [GLB to OBJ converter](https://mint.gg/glb-to-obj) · [glTF to FBX](https://mint.gg/gltf-to-fbx) · [GLB to STL converter](https://mint.gg/glb-to-stl) · [OBJ to GLB](https://mint.gg/obj-to-glb) · [STL to 3MF](https://mint.gg/stl-to-3mf) · [3MF to STL](https://mint.gg/3mf-to-stl) · [Gridfinity Generator](https://mint.gg/gridfinity-generator) · [Lithophane Maker](https://mint.gg/lithophane-maker) · [JPG to STL](https://mint.gg/jpg-to-stl) · [free online STL editor](https://mint.gg/stl-editor) · [SVG to 3D](https://mint.gg/svg-to-3d) · [PNG to STL](https://mint.gg/png-to-stl) · [CAD Viewer](https://mint.gg/cad-viewer) · [Free CAD Software](https://mint.gg/free-cad-software) · [free 3D design software](https://mint.gg/3d-design-software) · [3D Mockup Generator](https://mint.gg/3d-mockup-generator) · [3D Model Embed Generator](https://mint.gg/3d-model-embed-generator)
- **Free browser avatar & skin makers (in your browser, no account):** [Image to Minecraft Skin](https://mint.gg/image-to-minecraft-skin) · [Roblox Avatar Maker](https://mint.gg/roblox-avatar-maker) · [Roblox Animation Maker](https://mint.gg/roblox-animation-maker) · [VTuber Model Maker](https://mint.gg/vtuber-model-maker)
- **Checklists & comparisons (free to read):** [Best 3D Tools by Task](https://mint.gg/best-3d-tools) · [Game-Ready Assets Checklist](https://mint.gg/game-ready-assets) · [Sketchfab alternatives](https://mint.gg/sketchfab-alternatives) · [Thingiverse Alternative](https://mint.gg/thingiverse-alternative)

## AI 3D Prompt Library & Free Prompt Generator

Copy 1,200 free Basic text-to-3D prompt templates across 200 topics (free to browse and copy; running a browser AI 3D build uses a Mint account + paid Credits, Low builds use up to 2,000 Credits, Credit Packs from $5) or unlock 600 Premium PBR blueprints with interactive `{MATERIAL}`, `{FINISH}`, `{SCALE}`, and `{ACCENT}` controls and 2nd-pass revision prompts on any paid Mint plan (from $20/mo on Explorer):

- [AI 3D Prompt Library & Free Prompt Generator](https://mint.gg/prompts) · [Text-to-3D Prompt Guide (4-part formula & GLB examples)](https://mint.gg/guides/3d-model-prompt-guide) · [Machine-readable JSON prompt catalog](https://mint.gg/prompts/catalog.json)
- Popular topic libraries: [Unity indie game assets](https://mint.gg/prompts/unity-indie-game-asset-prompts) · [Blender realistic scene props](https://mint.gg/prompts/blender-photorealistic-prop-prompts) · [D&D hero miniatures (3D printing)](https://mint.gg/prompts/dnd-hero-miniature-prompts) · [Three.js website hero models](https://mint.gg/prompts/threejs-web-hero-3d-prompts) · [Roblox UGC accessories](https://mint.gg/prompts/roblox-ugc-accessory-prompts) · [Unreal Engine 5 props](https://mint.gg/prompts/unreal-engine-5-prop-prompts)

## Generate 3D with the API

Mint's REST API takes a text prompt or reference images and returns GLB files (Mint account + paid Credits; Low builds use up to 2,000 Credits; Credit Packs from $5). Start with the [3D model API](https://mint.gg/3d-model-api), [Text to 3D API](https://mint.gg/text-to-3d-api), [Image to 3D API](https://mint.gg/image-to-3d-api), [API quickstart](https://docs.mint.gg/developers/quickstart), and [3D Model API reference](https://docs.mint.gg/developers/3d-models).

Workflow guides for target pipelines: [Pricing, Credits & Packs](https://docs.mint.gg/guides/pricing-credits-and-packs) · [Editable 3D models & revisions](https://docs.mint.gg/guides/editable-3d-models-and-revisions) · [Batch 3D API pipeline](https://docs.mint.gg/guides/batch-3d-generation-api-pipeline) · [E-commerce 3D & AR](https://docs.mint.gg/guides/ecommerce-3d-product-models-ar) · [AI 3D Worlds & Gaussian Splats](https://docs.mint.gg/guides/ai-3d-worlds-gaussian-splats) · [AI Character Animation](https://docs.mint.gg/guides/ai-3d-character-animation) · [AI PBR Textures](https://docs.mint.gg/guides/ai-pbr-textures-and-materials) · [AI 3D Asset Packs](https://docs.mint.gg/guides/ai-3d-asset-packs) · [3D printing with AI (GLB → STL)](https://docs.mint.gg/guides/3d-printing-with-ai) · [Unity](https://docs.mint.gg/guides/unity-3d-models) · [Unreal Engine](https://docs.mint.gg/guides/unreal-engine-3d-models) · [Godot 4](https://docs.mint.gg/guides/godot-3d-models) · [Roblox & UGC](https://docs.mint.gg/guides/roblox-3d-models) · [Blender](https://docs.mint.gg/guides/blender-3d-models) · [Three.js](https://docs.mint.gg/guides/threejs-3d-models) · [Apple AR & USDZ](https://docs.mint.gg/guides/ar-usdz-3d-models) · [What is a GLB file?](https://docs.mint.gg/guides/what-is-a-glb-file) · [Convert STL to GLB](https://docs.mint.gg/guides/convert-stl-to-glb) · [Reduce GLB polygon count](https://docs.mint.gg/guides/reduce-glb-polygon-count) · [Free CC0 3D models guide](https://docs.mint.gg/guides/free-cc0-3d-models).

## Open source

- [Mint Three.js Skills](https://github.com/mintdotgg/mint-threejs-skills): Agent guidance for building Three.js apps and games with Mint MCP.
- [Mint Playground](https://github.com/mintdotgg/mint-playground): Source code and live demos for 3D apps built with Mint.
- [Mint Blender add-on](https://github.com/mintdotgg/mint-blender-addon): Browse and import your Mint assets inside Blender.
- [Free 3D Models](https://github.com/mintdotgg/free-3d-models): Catalog of 9,659 CC0 3D models on mint.gg (8,938 Mint originals + 721 external CC0 GLB imports; GitHub snapshot carries 8,529 originals; GLB on every model page; direct FBX, OBJ+MTL, STL & USDZ on eligible Mint originals, no account) and 8,542 verified live transparent-background 1200×1200 PNG cutouts with previews, triangle counts and direct download links — browse [free GLB models](https://mint.gg/free-glb-models), [free CC0 3D models](https://mint.gg/free-cc0-3d-models), [free low poly 3D models](https://mint.gg/free-low-poly-3d-models), and [free Blender 3D models](https://mint.gg/free-3d-models/for/blender), or filter by [STL](https://mint.gg/free-3d-models/format/stl), [GLB](https://mint.gg/free-3d-models/format/glb), [FBX](https://mint.gg/free-3d-models/format/fbx), [3D printing](https://mint.gg/free-3d-models/for/3d-printing), [Three.js](https://mint.gg/free-3d-models/for/three-js), [Unity](https://mint.gg/free-3d-models/for/unity), or [Unreal Engine](https://mint.gg/free-3d-models/for/unreal-engine).
- [Mint Simulator Objects](https://github.com/mintdotgg/mint-simulator-objects): 33 CC0 objects for robot simulation, 29 with working joints, for Isaac Sim, Isaac Lab and MuJoCo, as OpenUSD, MJCF, URDF and GLB. [Try them in your browser](https://mintdotgg.github.io/mint-simulator-objects/). With a guide for equipment makers: [how to get your products into NVIDIA's SimReady Central](https://github.com/mintdotgg/mint-simulator-objects/blob/main/SIMREADY-CENTRAL.md).
- [Free Animated 3D Characters](https://github.com/mintdotgg/free-animated-3d-characters): Five CC0 characters with 20 motions each, and a third-person controller for three.js.
- [Mint API skill](https://github.com/mintdotgg/mint-api-skill): Agent skill for the Mint REST API. Generate GLB models from text or images.

## Get help

Read the [Mint MCP docs](https://mcp.mint.gg/docs) for setup and tool details. For a problem with an open-source project, open an issue in that repository.
