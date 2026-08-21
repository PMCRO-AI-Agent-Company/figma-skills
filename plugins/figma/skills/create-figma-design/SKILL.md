---
name: create-figma-design
description: >-
  Creates or edits a Figma design mockup, FigJam board, Slides presentation, or Make app, initializing standard covers for new files. USE FOR: building screens, interactive components, whiteboards, or slide decks. DO NOT USE FOR: linking files (figma-setup) or extracting assets (export-figma-assets).
---

# Create Figma Design

Transforms a detailed visual spec into a real Figma canvas artifact. For any brand-new design or slide file, this skill automatically initializes a proportional cover frame to ensure clean dashboard previews. TYPE1 — modifies files via `Figma:use_figma`.

## When to Use

- Generating screens or functional components inside a linked file.
- Creating a brand-new file from scratch.

## When Not to Use

- No file/team linked yet → run `figma-setup` first
- The task is reading, not creating → `get-figma-context` / `get-figjam-context`
- The task is only a cover/thumbnail → `create-figma-cover`

## Inputs

| Input | Required | Description |
|-------|----------|-------------|
| Design Spec | Yes | Details of the canvas assets to construct |
| Editor Type | Yes | `design` \| `figjam` \| `slides` \| `make` |
| File Key | Conditional | Required for modifying existing files |
| Cover Theme | No | For new files: `blueprint` \| `neon` \| `minimal` \| `dark-mode` (default: `blueprint`) |

## Workflow

### Step 1: Resolve File Creation

- **If existing file:** Proceed to Step 3.
- **If new file:** Call `Figma:create_new_file` with the parameters `fileName`, `planKey`, and `editorType`. Obtain the returned `fileKey` and update `figma-defaults.json`.

### Step 2: Initialize File Cover (New Files Only)

For `design` and `slides` types, prior to drawing any mockups, delegate to `create-figma-cover`:

- Target: newly generated `fileKey`.
- Size: **1920 × 960**.
- Name: `Cover`.
- Details: Write the project name as the Title, utilizing the `Cover Theme` rules with explicit Left/Right and Top/Bottom layer constraints.

### Step 3: Draw Mockups / Assets (TYPE1)

Load the mandatory prerequisite skill based on the `editorType` (e.g., `skill://figma/figma-use/SKILL.md`), and issue the design code execution block against the workspace coordinate system (such as `1440 × 1024` for web layouts or `393 × 852` for mobile layouts).

### Step 4: Ground and Snapshot

Request a screenshot of the canvas to verify overall layout and cover frame fit, registering the image as GroundTruth.

## Validation

- [ ] Newly initialized files contain a 1920 × 960 cover at coordinate start.
- [ ] Work mockups are placed within standard container sizes (e.g., 1440 × 1024).
- [ ] No design writes attempted without checking for View-seat blockages.

## Common Pitfalls

| Pitfall | Solution |
|---------|----------|
| Commencing design draws before creating the cover | Setup the cover frame at the start; this guarantees clean Drafts thumbnails. |
| Calling `use_figma` without loading `figma-use` first | Always load it — the tool description marks this mandatory |
| Attempting a write on a `View`-seat file | Halt and tell the human; nothing to retry client-side |
| Using `get_design_context`-family tools on a board/deck | Not supported there — use `get_screenshot` or `get_figjam` instead |

## Related

- `create-figma-cover` (initializes 1920 × 960 covers for new files)
- `figma-setup`, `get-figma-context`, `get-figjam-context`, `export-figma-assets`
- `plugins/pmcro/references/connectors/figma-mcp-server.spec.yaml`