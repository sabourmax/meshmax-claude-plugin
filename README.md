# MeshMAX for Claude

MeshMAX is a 3D and AR studio that runs in the browser. This plugin connects Claude to your open MeshMAX Studio and
teaches it how a 3D artist works there, so a request in a chat becomes a finished result: a detailed model, a product
configurator, a scroll story, a web page with your 3D on it, or a furnished house from a floor plan.

## What is in it

- **The MeshMAX connector** — the MeshMAX MCP server at `https://api.meshmax.app/mcp`. Claude works on the project open
  in your Studio: what it changes appears in your viewport, and one Ctrl+Z takes a whole request back.
- **Five skills** that Claude uses by itself when a request fits:

| Skill | Claude uses it when you ask for |
|---|---|
| `detailed-modelling` | a realistic, detailed object, from a description or a reference picture |
| `product-configurator` | options a shopper picks: colours, finishes, sizes, add-ons, prices |
| `scroll-story` | a product told in chapters as the page scrolls, a tour, an exploded view |
| `3d-website` | a web page or a small site with your 3D in it |
| `floor-plan-to-3d` | a floor plan turned into a furnished 3D house, with areas, dimensions and a walk-through |

## What you need

- A MeshMAX account. The Free plan works; each plan has its own number of AI tasks a day.
- MeshMAX Studio open at `https://studio.meshmax.app` while Claude builds or changes 3D. Web pages can be made with
  nothing open.

The first time Claude uses the connector, MeshMAX asks you to sign in and allow it. You can disconnect Claude at any
time in MeshMAX: Dashboard › Account › MeshMAX MCP.

## Install

In Claude Code:

```bash
claude plugin marketplace add sabourmax/meshmax-claude-plugin
```

```bash
claude plugin install meshmax@meshmax-plugins
```

## Things to ask

- "Model a realistic desk lamp in my MeshMAX project: a round base, a thin arm, a cone shade, brushed metal."
- "Make a configurator for the chair in my project: three fabric colours and two leg finishes, each with a price."
- "Tell this product as a scroll story in five chapters, with an exploded view in the middle."
- "Make a landing page for my published project with the 3D in the hero, and keep it as a draft."
- "Here is my floor plan. Build it as a furnished 3D flat, with the room areas, and let visitors walk through it."

## What the plugin sends, and what it does not

The plugin holds no code: a manifest, the connector's address and five text files of instructions. It runs nothing on
your computer and reads none of your files.

When Claude calls a MeshMAX tool, the call goes to MeshMAX (`api.meshmax.app`) under your sign-in and is carried out
in your open Studio or on your MeshMAX pages. The connector makes no pictures, video or sound with AI. A project is
saved only when you ask or agree, and a project or a page goes live only when you ask.

## Help

- How the connector works: https://meshmax.app/mcp
- Privacy: https://meshmax.app/privacy · Terms: https://meshmax.app/terms
- Questions: hello@meshmax.app

## Licence

MIT, for the files of this plugin. MeshMAX itself, its name and its logo are not covered by it.
