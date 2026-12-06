# trans-dual-pip-presenter

演播室双画中画讲师布局 — Warm stone `#EAE7DF` architectural studio broadcast dual-panel PIP layout (`1920x1080`, `30fps`, `6.0s`).

## Motion Structure

- **0.20s – 0.72s**: Top broadcast status strip with vermilion `LIVE / REC` tally pill locks in cleanly.
- **0.32s – 1.24s**: Left 16:9 main showcase viewport (`1220×686`) and right square presenter viewport (`500×500`) reveal with architectural clip masks and framing reticles.
- **0.72s – 1.80s**: Studio telemetry card, synchronized lower topic/speaker bar, vermilion accent rail, and masked typography settle into place.
- **2.00s – 6.00s**: Rock-steady layout hold for compositing while the vermilion `LIVE / REC` studio tally light pulses deterministically.

## Editable Variables

| Variable | Type | Default |
| --- | --- | --- |
| `main-label` | `string` | `SCREEN // 主演示区` |
| `cam-label` | `string` | `CAM A // 讲师口播` |
| `topic-title` | `string` | `用代码高效制作开源动效模板` |
| `speaker-name` | `string` | `STUDIO HOST` |
| `color-accent` | `color` | `#D9381E` |
