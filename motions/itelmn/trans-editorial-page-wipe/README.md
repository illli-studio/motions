# trans-editorial-page-wipe

杂志跨页翻页转场 — Monocle / Kinfolk Print Magazine Spread Wipe transition (`1920x1080`, `30fps`, `2.8s`).

## Motion Structure

- **0.10s – 1.10s**: Warm archival paper (`#F5F2EB`) full-bleed sheet with a crisp vertical book-binding shadow and subtle paper sheen sweeps smoothly across from right to left (`power3.inOut`).
- **0.95s – 1.85s**: Thin deep ink (`#181715`) and terracotta (`#B84A27`) architectural rules draw across the spread while the printed section header (`SECTION 02` / `结构化拆解`) rises cleanly from masked editorial baselines and holds.
- **1.90s – 2.75s**: The entire printed paper spread wipes cleanly off-left (`power3.inOut`) with its trailing edge shadow clearing the frame completely by `2.80s`.

## Editable Variables

| Variable | Type | Default |
| --- | --- | --- |
| `section-num` | `string` | `SECTION 02` |
| `section-title` | `string` | `结构化拆解` |
| `color-accent` | `color` | `#B84A27` |
