# trans-leica-viewfinder-pip

旁轴光学取景器画中画边框 — Optical Rangefinder Camera HUD / PIP Frame (`1920x1080`, `30fps`, `6.0s`).

## Motion Structure

- **0.2s – 1.8s**: Recessed `1480×832` 16:9 darkroom viewport settles into frame, four bright-line corner L-brackets snap into optical registration, top telemetry bar (`REC`, channel label, shutter/aperture/ISO) and bottom B-roll caption bar slide cleanly into place, rangefinder focus patch locks, and crimson REC tally pulses once.
- **2.0s – 6.0s**: Rock-steady hold so creators can drop screen recordings or live footage directly inside `.pip-viewport` without distraction.

## Editable Variables

| Variable | Type | Default |
| --- | --- | --- |
| `pip-label` | `string` | `CAM A // 4K RAW` |
| `camera-meta` | `string` | `1/60s · f/2.0 · ISO 400` |
| `caption-text` | `string` | `B-ROLL · 核心界面实拍演示` |
| `color-accent` | `color` | `#EF4444` |
