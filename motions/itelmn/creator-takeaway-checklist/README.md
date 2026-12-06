# Creator Takeaway Checklist (三步干货要点勾选卡)

A clean cobalt-blueprint 3-step takeaway checklist card designed for creator explainers, tutorials, and knowledge summaries (1920×1080, 30fps, 5.5s).

## Motion Breakdown

- `0.10s`: Blueprint header pill, step counter, main title, and cobalt accent bar enter cleanly.
- `0.60s / 1.50s / 2.40s`: Three structured takeaway cards stagger in (`power4.out`).
- `+0.35s` per row: Circular badge fills emerald with a tactile scale pop, halo pulse, and SVG checkmark stroke-in (`strokeDashoffset`).
- `3.40s – 5.50s`: Holds rock-steady for comfortable reading.

## Editable Variables

| Variable | Type | Default |
| --- | --- | --- |
| `title` | `string` | `3 步搞定高质感动效` |
| `item-1` | `string` | `先定视觉世界：统一底色、字号层级与核心强调色` |
| `item-2` | `string` | `再卡节奏曲线：主标题先行，要点按 0.9 秒错峰进场` |
| `item-3` | `string` | `最后加微反馈：勾选缩放弹跳与留白静帧便于阅读` |
| `color-accent` | `color` | `#2563EB` |
| `color-check` | `color` | `#10B981` |
