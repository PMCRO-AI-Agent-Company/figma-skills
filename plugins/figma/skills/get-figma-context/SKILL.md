---
name: get-figma-context
description: >-
  Reads grounding data for a node in a linked Figma *design* file —
  design context, variables, motion (wraps get_design_context,
  get_variable_defs, get_motion_context, get_metadata). USE FOR:
  "/get-figma-context <node>", verifying a design before Checker
  audits it, pulling tokens for code. DO NOT USE FOR: FigJam boards
  (get-figjam-context), creating a design (create-figma-design),
  linking a file (figma-setup), or exporting rendered files
  (export-figma-assets) — this is read-only grounding, not a deliverable.
---

# Get Figma Context

Read-only grounding step for design files (`figma.com/design/...`
only): pulls what actually exists in Figma for a node, so Maker/Checker
never assert design state from memory. TYPE2 — all tools here are reads.

## When to Use

- Before Checker audits a Maker claim about a design-file node
- Before Maker extends an existing frame/component
- Pulling design-token variables for code (Code Connect prep)
- Preparing motion-aware code generation

## When Not to Use

- Nothing exists yet to read → `create-figma-design` first
- Target is a FigJam board → `get-figjam-context` (`get_design_context` and `get_variable_defs` are `/design/`-only and do not work on boards)

## Inputs

| Input | Required | Description |
|-------|----------|-------------|
| Node id | Yes | e.g. `123:456`; never pass empty or guessed |
| File key | Yes | From `figma-setup`'s `active-file.json` |
| Framework/language hint | No | For `get_design_context`'s `clientFrameworks`/`clientLanguages`; pass `unknown` if unsure, never guess |

## Workflow

### Step 1: Overview first when the node isn't known yet

Call `Figma:get_metadata` (no `nodeId` → lists top-level pages) to find
the right node before drilling in. Skip if the node id is already known.

### Step 2: Load the mandatory prerequisite, then get design context

`Figma:get_design_context` **MUST NOT** be called without first loading
`skill://figma/figma-design-to-code/SKILL.md` via `Figma:get_figma_skill`
— this is a hard MCP-server requirement, not house style. Then call
`get_design_context` with `fileKey`/`nodeId`; leave `excludeScreenshot`
false unless explicitly asked to drop it.

### Step 3: Tokens and motion as needed

- Design tokens for the node: `Figma:get_variable_defs`
- Only if the node is animated (or `get_design_context` flags motion):
  `Figma:get_motion_context`, optionally `recursive: true` for the
  whole subtree

## Validation

- [ ] Node id resolved (via `get_metadata` if not already known)
- [ ] `figma-design-to-code` skill loaded before `get_design_context`
- [ ] Evidence (context/screenshot) attached to the frame, not asserted from memory

## Common Pitfalls

| Pitfall | Solution |
|---------|----------|
| Calling `get_design_context` without loading `figma-design-to-code` first | Always load it — the tool description marks this mandatory |
| Passing a guessed nodeId | Ask for a node-specific URL or run `get_metadata` first |
| Using this skill on a FigJam board | Use `get-figjam-context` instead |

## Related

- `figma-setup`, `create-figma-design`, `get-figjam-context`, `export-figma-assets`
