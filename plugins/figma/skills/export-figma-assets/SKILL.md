---
name: export-figma-assets
description: >-
  Exports rendered output from a linked Figma file — image/SVG assets,
  screenshots, or MP4 video (wraps download_assets, get_screenshot,
  export_video). USE FOR: "/export-figma-assets <node>", pulling
  deliverables out of Figma for use elsewhere in the Colony (e.g.
  persona cards). DO NOT USE FOR: creating a design (create-figma-
  design), reading design/board context (get-figma-context /
  get-figjam-context), or linking a file (figma-setup).
---

# Export Figma Assets

Pulls rendered output — images, SVGs, screenshots, video — out of a
linked Figma file. TYPE2 — all three underlying tools are reads/exports,
not mutations to the file itself.

## When to Use

- Deliverable needed outside Figma (persona cards, docs, marketing)
- Confirming visual state via screenshot without full design context

## When Not to Use

- The design/board doesn't exist yet → `create-figma-design` first
- Need structured design data, not rendered output → `get-figma-context` / `get-figjam-context`

## Inputs

| Input | Required | Description |
|-------|----------|-------------|
| Node id | Yes | Top-level frame for video; any node for image/SVG/screenshot |
| File key | Yes | Design, FigJam, or Slides — `download_assets`/`get_screenshot` all support all three; Make files (`/make/`) are not supported |
| Format | No | `download_assets`' `defaultFormat` (`png`\|`jpg`\|`svg`\|`pdf`) — only set when explicitly requested, else node's own export settings apply |
| Quality/fps/ttl | No | `export_video` tuning — server picks sane defaults |

## Workflow

### Step 1: Pick the right tool for the deliverable

| Need | Tool |
|---|---|
| Rendered export + source images + SVG layers | `Figma:download_assets` |
| Quick visual/thumbnail | `Figma:get_screenshot` |
| Animated node as MP4 | `Figma:export_video` |

No mandatory prerequisite skill is declared for any of these three in
the Figma skill index — they can be called directly.

### Step 2: Video is a poll loop, not one call

`export_video` requires `nodeId` **or** `jobId`, never both. If the
first response has `status: "processing"` and a `jobId`, wait 10-15s
and re-call with `{fileKey, jobId}` until it resolves. `nodeId` must be
the top-level frame owning the timeline (the slide itself in Slides,
not a nested layer) — use `get_motion_context`'s `rootNodeId` if unsure.

### Step 3: Attach as evidence, don't just discard

Attach the returned URL(s)/asset metadata to the Maker frame — this is
often the deliverable Checker verifies against SuccessCriteria.

## Validation

- [ ] Correct tool chosen for the deliverable type
- [ ] Video export polled to completion, not abandoned mid-`processing`
- [ ] Export artifact(s) attached to the frame as evidence

## Common Pitfalls

| Pitfall | Solution |
|---------|----------|
| Passing both `nodeId` and `jobId` to `export_video` | Rejected — pick one per call |
| Using a nested layer as `export_video`'s `nodeId` | Pass its top-level timeline-owning frame instead |
| Trying any of these on a `/make/` file | Not supported — `download_assets` explicitly excludes Figma Make files |

## Related

- `figma-setup`, `create-figma-design`, `get-figma-context`, `get-figjam-context`
