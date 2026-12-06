# Creator Versus Split (痛点 vs 方案分屏对比)

A high-contrast 50/50 split-screen comparison card pitting a muted slate-rose pain point against a luminous white-emerald winning solution (1920×1080, 30fps, 5.0s).

## Motion Breakdown

- `0.00s`: 50/50 split layout with the central bold `VS` badge visible immediately.
- `0.30s`: Left pain-point card (`旧方法`, main headline, and cost sub-pill) lands cleanly.
- `1.20s`: Left card performs a subtle frustrated micro-shake.
- `1.60s`: Right solution card lights up with emerald top bar wipe and crisp elevation while the left side gently dims to `0.55` opacity so the winner dominates.
- `2.50s – 5.00s`: Holds dead still for clear reading.

## Editable Variables

| Variable | Type | Default |
| --- | --- | --- |
| `left-badge` | `string` | `旧方法` |
| `left-title` | `string` | `手调 200 个关键帧` |
| `left-sub` | `string` | `耗时 3 小时` |
| `right-badge` | `string` | `新方案` |
| `right-title` | `string` | `套用开源模板` |
| `right-sub` | `string` | `10 秒直接出片` |
| `color-win` | `color` | `#059669` |
