# creator-hook-countdown

爆款 3 秒倒计时开场钩子 — Swiss editorial poster style 16:9 opener (`1920x1080`, `30fps`, `4.5s`).

## Motion Structure

- **0.0s – 1.5s**: Crisp flip-tile countdown `3 → 2 → 1` with `back.out(1.5)` mechanical beats and progress pips (vivid from frame 0, zero blank frame).
- **1.5s – 2.2s**: Bold signal-red horizontal wipe reveals the top category kicker, giant 96px hook headline, structural accent rule, and bottom benefit subline.
- **2.2s – 4.5s**: Clean dead-still hold for readability and clean editing cuts.

## Editable Variables

| Variable | Type | Default |
| --- | --- | --- |
| `kicker` | `string` | `干货教程 · 必看` |
| `headline` | `string` | `别再从零做动画了！` |
| `subline` | `string` | `1 个开源模板，10 秒直接出片` |
| `color-accent` | `color` | `#E11D48` |
| `color-ground` | `color` | `#F7F5F0` |
