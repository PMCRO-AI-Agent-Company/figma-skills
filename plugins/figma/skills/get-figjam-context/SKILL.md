---
name: get-figjam-context
description: >-
  Reads grounding data for a node in a linked FigJam board — generates
  UI/description code for the board content (wraps get_figjam).
  USE FOR: "/get-figjam-context <node>", verifying board content before
  Checker audits it. DO NOT USE FOR: design files (get-figma-context),
  creating a board (create-figma-design), linking a file (figma-setup),
  or exporting rendered output (export-figma-assets).
---

# Get FigJam Context

Read-only grounding step for FigJam boards (`figma.com/board/...`
only). TYPE2 — `get_figjam` is a read.

## When to Use

- Before Checker audits a Maker claim about board content
- Before Maker extends an existing diagram/board section

## When Not to Use

- Target is a design file → `get-figma-context` (`get_figjam` only works on `/board/` URLs)
- Nothing exists yet to read → `create-figma-design` first

## Inputs

| Input | Required | Description |
|-------|----------|-------------|
| Node id | Yes (default `0:1`, the root) | e.g. `123:456`; root gives the whole board |
| File key | Yes | From `figma-setup`'s `active-file.json`, board scope |
| Include images | No | `includeImagesOfNodes` (default true) |

## Workflow

### Step 1: Call `Figma:get_figjam`

Pass `fileKey`/`nodeId` (or omit `nodeId` for `0:1`, the board root).
No mandatory prerequisite skill is declared for this tool in the Figma
skill index — unlike `get_design_context`/`use_figma`, it can be
called directly.

### Step 2: Attach as evidence

Attach the returned content to the Maker/Checker frame — never assert
board state from memory.

## Validation

- [ ] Correct board file key (not a `/design/` fileKey)
- [ ] Evidence attached to the frame

## Common Pitfalls

| Pitfall | Solution |
|---------|----------|
| Passing a `/design/` fileKey | `get_figjam` only accepts board (`/board/`) file keys |
| Reaching for `get_design_context`/`get_variable_defs` on a board | Neither is board-supported — use `get_figjam` |

## Related

- `figma-setup`, `create-figma-design`, `get-figma-context`, `export-figma-assets`
