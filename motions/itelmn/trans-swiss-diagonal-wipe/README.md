# trans-swiss-diagonal-wipe

瑞士包豪斯斜切转场 — Swiss Bauhaus architectural diagonal wipe with 4 staggered color slabs and kinetic chapter stamp (`1920x1080`, `30fps`, `2.4s`).

## Motion Structure

- **0.00s – 0.05s**: Clear transparent frame ready for scene cut.
- **0.05s – 1.05s**: 4 full-bleed `-22°` architectural color slabs (`#1D3557` Prussian, `#E63946` vermilion, `#F4F1EA` bone, `#111111` ink) sweep diagonally across the frame with staggered `power4.inOut` easing.
- **0.95s – 1.45s**: Full-coverage peak displays the crisp 0° Swiss typographic chapter stamp (`NEXT SCENE` / `02 · 深度拆解`) anchored by a vermilion Bauhaus pillar and geometric rule bar.
- **1.45s – 2.35s**: All 4 slabs sweep cleanly out in reverse z-order, flashing each Bauhaus color band before revealing the incoming scene.

## Editable Variables

| Variable | Type | Default |
| --- | --- | --- |
| `stamp-text` | `string` | `NEXT SCENE` |
| `sub-tag` | `string` | `02 · 深度拆解` |
| `color-primary` | `color` | `#E63946` |
| `color-secondary` | `color` | `#1D3557` |
