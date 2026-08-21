---
name: create-figma-cover
description: >-
  Creates or retrofits a 1920 × 960 cover frame in a linked Figma file to prevent cut-off thumbnails on the Drafts dashboard. USE FOR: generating file covers, applying blueprint/neon/minimal theme aesthetics, updating project-specific cover titles. DO NOT USE FOR: standard screen designs (create-figma-design) or reading canvas structures (get-figma-context).
---

# Create Figma Cover

Initializes or updates a dedicated **1920 × 960** Cover Frame to serve as the dominant file thumbnail, ensuring correct proportions on the Figma Drafts page. TYPE1 — modifies the canvas using `Figma:use_figma`.

## When to Use

- A file has an awkward or cut-off preview in the Drafts overview.
- Initializing a new project file with a structured, professional title block.
- Standardizing covers for the Colony (e.g., C-Suite, Colony Architecture, Desktop Commander).

## When Not to Use

- The task is building a live UI mockup or prototype screen → use `create-figma-design`.
- The target workspace is a FigJam board → use quick screenshots/sections instead.

## Inputs

| Input | Required | Description |
|-------|----------|-------------|
| File Key | Yes | Target file identifier from figma-defaults.json |
| Title | Yes | Main text on the cover (e.g., "PMCRO Framework") |
| Subtitle | No | Context text (e.g., "Colony Architecture", "Round Table of Chiefs") |
| Theme/Vibe | No | `blueprint` \| `neon` \| `minimal` \| `dark-mode` \| `corporate` \| `gradient` (default: `blueprint`) |

## Workflow

### Step 1: Probe Existing Canvas

Call `Figma:get_metadata` to find if a frame named "Cover" or positioned near the canvas origin `(x: -2000, y: -2000)` or `(x: 0, y: 0)` already exists.

### Step 2: Establish the 1920 × 960 Frame (TYPE1)

- **If it does not exist:** Call `Figma:use_figma` to create a frame named `Cover` sized exactly **1920 × 960**. Place it at `x: -2000, y: -2000` to keep it separated from your main workspace coordinates.
- **If it exists:** Target the existing frame's node ID to execute updates.

### Step 3: Apply Visual Themes & Constraints

Generate the canvas vectors and layout objects based on the selected `Theme/Vibe`:

- **Blueprint:** Dark blue background, coordinate grid vectors, thin white outline details.
- **Neon:** Deep black canvas, bright cyan/magenta linear gradients, glowing drop shadows.
- **Minimal:** Stark white background, charcoal typography, structured asymmetrical margins.
- **Corporate:** Midnight navy, muted gray headers, clean primary logos.

#### Hard Constraints Rules (Do Not Skip)

All text layers, graphics, and logos placed within the cover frame **MUST** have their Constraints configured via the design call:

- Horizontal: **Left & Right**
- Vertical: **Top & Bottom**

This prevents elements from stretching or breaking if the user manually resizes the frame or if display scaling shifts.

### Step 4: Set as Thumbnail (If supported)

If the live connector supports the REST or plugin action for setting thumbnails, call the endpoint targeting the Cover node ID. If unavailable in the session, place the Cover frame at the top-left of the canvas so Figma's default auto-crop engine captures it correctly.

## Validation

- [ ] Frame is named "Cover" and is exactly 1920 × 960 pixels.
- [ ] Internal layers are mapped with "Left & Right" and "Top & Bottom" Constraints.
- [ ] Theme vectors (blueprint grid, neon gradient) match the input vibe.
- [ ] Evidence screenshot of the Cover frame attached to the Maker frame.

## Common Pitfalls

| Pitfall | Solution |
|---------|----------|
| Placing the cover on coordinates that overlap active designs | Set cover coordinates to a separate workspace region (e.g., `-2000, -2000`). |
| Centering elements without constraints | Unconstrained layers shift during scaling; always enforce Left & Right / Top & Bottom constraints on text. |

## Related

- `create-figma-design` (initializes covers for new files)
- `figma-setup` (binds fileKey/node-id)
- `plugins/pmcro/references/connectors/figma-mcp-server.spec.yaml`
- `references/cover-styles.md` (visual standard cover options)