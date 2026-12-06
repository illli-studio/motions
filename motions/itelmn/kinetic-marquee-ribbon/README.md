# kinetic-marquee-ribbon

工业风斜切跑马灯标题 — High-Fashion / Industrial Tape Typography (`1920x1080`, `30fps`, `5.0s`).

## Motion Structure

- **0.00s – 5.00s**: Two bold angled kinetic ribbons (`-6deg` signal yellow with pitch-black bold text, `+4deg` crisp ivory with alternating solid & outlined text) counter-scroll continuously with deterministic linear GSAP `x` tweens across the full timeline.
- **0.00s – 0.55s**: Angled tape bands snap open vertically (`scaleY: 0 -> 1`, `power4.out`) over the matte basalt `#121214` architectural grid.
- **0.80s – 1.48s**: Central stark obsidian/ivory architectural title plate slams down into the center (`scale: 1.24 -> 1`, `y: -84 -> 0`, `power4.out`) as its offset signal-yellow shadow block locks out behind it.
- **1.16s – 2.18s**: Title (`100 套开源模板`), signal-yellow hairline rule, and subtitle (`下载即用 · 文本配色一键修改`) punch cleanly into place.
- **2.20s – 5.00s**: Title plate holds rock-solid while both angled ribbons continue counter-scrolling smoothly to `5.00s`.

## Editable Variables

| Variable | Type | Default |
| --- | --- | --- |
| `ribbon-top` | `string` | `HYPERFRAMES · MOTION SYSTEM · OPEN SOURCE · STUDIO GRADE ·` |
| `ribbon-bottom` | `string` | `ZERO BARRIER · CODE TO VIDEO · DETERMINISTIC RENDER ·` |
| `center-title` | `string` | `100 套开源模板` |
| `center-sub` | `string` | `下载即用 · 文本配色一键修改` |
| `color-accent` | `color` | `#FACC15` |
