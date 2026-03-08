# backstage-system template

Backstage scaffolder template that registers a new **System** entity in the IDP software catalog.

## What it does

1. Fetches the current `idp/platform/idp-catalog` repository
2. Appends a new `System` YAML document to `catalog-info.yaml`
3. Pushes the change directly to `main` on `idp-catalog`

The entity appears in the catalog after the next GitLab entity provider sync (~5 min).

## Parameters

| Parameter     | Description                                                                                                                            |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| `name`        | Human-readable system name (e.g. "Order Management"). Spaces and hyphens allowed. Lowercased and space-to-dash converted for the slug. |
| `description` | Short description of what the system provides.                                                                                         |
| `owner`       | Owning team, selected from catalog groups.                                                                                             |

## Files

- `catalog-info.yaml` — Location entity for GitLab entity provider auto-discovery
- `template.yaml` — Template definition (parameters, steps, output)
