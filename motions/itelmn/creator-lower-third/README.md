# 质感人名身份条 (`creator-lower-third`)

Clean, broadcast-ready lower-third nameplate for talking-head videos, interviews, podcasts, and creator tutorials (1920×1080, 30fps, 5.0s).

## Editable Variables

| Variable | Type | Default | Purpose |
| --- | --- | --- | --- |
| `monogram` | `string` | `U` | Avatar badge initial (1–2 chars) |
| `speaker-name` | `string` | `林深 · 独立开发者` | Primary speaker name |
| `speaker-role` | `string` | `UI2V 开源作者 / 全栈设计师` | Secondary title / role |
| `color-accent` | `color` | `#3B82F6` | Vertical spine & avatar badge color |
| `color-ground` | `color` | `#0F172A` | Stage background (set to `#00FF00` for chroma key or `transparent` for alpha) |

## Quick Usage

```bash
npx hyperframes preview
npx hyperframes render --variables '{"monogram":"L","speaker-name":"林深 · 独立开发者","color-ground":"#00FF00"}'
```
