# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

A Backstage scaffolder template that registers a new **System** entity in the IDP software catalog. When executed, it appends a `System` YAML document to `idp/platform/idp-catalog`'s `catalog-info.yaml` and pushes directly to `main`.

## Repository Structure

```
catalog-info.yaml   # Location entity — enables GitLab entity provider auto-discovery
template.yaml       # Template entity — defines parameters, steps, and output
```

There is no build, lint, or test toolchain here. The "code" is YAML interpreted by Backstage scaffolder at runtime.

## Template Mechanics

**Parameters → Slug derivation**: The `name` parameter accepts human-readable input (e.g. "Order Management"). The slug is derived at render time via `| lower | replace(" ", "-")`. CamelCase is not auto-converted — use space-separated words.

**Multi-doc YAML append**: `fs:append` adds a new `---`-separated YAML document to the existing `catalog-info.yaml` rather than replacing it. This avoids needing to know or parse the existing file content.

**Push target**: `gitlab:repo:push` pushes to `main` on `idp/platform/idp-catalog` at `gitlab.home.rottlr.de`. No MR is created — the commit lands directly.

**Catalog sync**: The entity appears in Backstage after the GitLab entity provider next scans the `idp` group (interval is environment-dependent, typically 5 min).

## Key Constants

| Thing                | Value                      |
| -------------------- | -------------------------- |
| Backstage version    | 1.48.1                     |
| GitLab host          | `gitlab.home.rottlr.de`    |
| Catalog repo         | `idp/platform/idp-catalog` |
| Scanned GitLab group | `idp`                      |
| Template owner       | `group:platform`           |

## Related Templates

`../python-fastapi` — Component template (creates a new GitLab repo + `catalog:register`). The key architectural difference: Component templates create new repos; this System template modifies the shared catalog repo.
