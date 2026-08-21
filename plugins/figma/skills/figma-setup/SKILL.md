---
name: figma-setup
description: >-
  Bind a Figma design URL into PMCR-O (fileKey + node-id), probe host Figma MCP,
  and record defaults for later Make. USE FOR design-path setup and validating
  figma as a Planner resource. DO NOT USE for free-form Figma editing (use figma
  host tools under a planned /orchestrate cycle). TYPE1 if writing memory defaults.
---

# /figma-setup

## Purpose

Template-driven setup for the **figma** connector so Planner can treat a concrete file as a validated resource.

## When to Use

- Human provides a `figma.com/design/...` URL (or fileKey + node-id)
- New-project setup Next seed includes binding a design surface
- Re-probe seat/plan before Make design work

## When Not to Use

- Implementing UI from a node → `/orchestrate` + `get_design_context` / `use_figma` under a plan
- Listing connectors only → `/pmcro-status`
- Creating a brand-new blank file without a URL → planned cycle + `create_new_file` (TYPE1)

## Inputs

| Input | Required | Description |
|-------|----------|-------------|
| design URL or fileKey | Yes | `https://www.figma.com/design/:fileKey/...?node-id=N-M` or explicit keys |
| nodeId | Recommended | From URL as `N:M`; page id (e.g. `0:1`) if whole page |

```text
/figma-setup <figma-design-url>
/figma-setup --fileKey <key> --nodeId <id>
```

## Workflow

### Step 1: Status

`/pmcro-status` — confirm `figma` host MCP connected.

### Step 2: Load contract

Declarative spec: `references/connectors/figma-mcp-server.spec.yaml`.  
Optional prompt: `pmcro-cycle/assets/prompts/figma-mission-brief.md`.

### Step 3: Parse URL

`fileKey` from path; `node-id=N-M` → `nodeId` `N:M`.

### Step 4: Probe (TYPE2)

1. `figma___whoami` (seat / planKey)  
2. `figma___get_metadata` for structure  

### Step 5: Persist defaults (TYPE1 if required)

Write `.pmcro/agent-memory/figma-defaults.json`: `fileKey`, `nodeId`, `url`, `title`, `probed_at`, seat notes.

### Step 6: Record

Make frame `connector: figma`. Prefer `get_design_context` later only when the node is non-empty.

## Validation

- [ ] `fileKey` parsed or provided (never invented)
- [ ] whoami or metadata probe returned evidence
- [ ] `figma-defaults.json` updated when persistence was in scope
- [ ] TYPE1 halt observed before memory write when policy requires it
- [ ] No design mutation claimed without `use_figma` / create tools

## Common Pitfalls

| Pitfall | Solution |
|---------|----------|
| Inventing fileKey | Require URL or explicit keys |
| Calling get_design_context on empty page | Metadata first; defer until frames exist |
| Confusing host Figma MCP with plugin Connectors tab | Host session tools; bare plugins stay empty Connectors |
| View seat blocks writes | Check evidence; do not fake success |

## Related

- Catalog id: `figma`
- `/update-skill --kind connector-spec` for YAML evolution
- LAW-002 TYPE1 on memory defaults when policy says so
