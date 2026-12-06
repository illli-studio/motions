# 包豪斯马赛克网格转场 (`trans-mosaic-grid-reveal`)

包豪斯模块化 `6×4` 几何网格转场模板（`1920×1080`, `30fps`, `2.6s`）。24 块精选工作室色板几何砖（曜石黑 `#18181B`、石墨灰 `#27272A`、暖雪花石膏 `#EAE6DF`、琥珀橙 `#D97706`）于 `0.08s–1.05s` 沿对角线波浪精准咬合密封画布，于 `1.05s–1.55s` 利落定格并展示中央建筑印记牌（`02 // NEXT`），最后于 `1.55s–2.55s` 按反向对角线顺序溶解退场。

## 可编辑参数 (`data-composition-variables`)

| 参数 ID | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `center-code` | `string` | `02 // NEXT` | 中央建筑印记牌文案 |
| `color-accent` | `color` | `#D97706` | 包豪斯琥珀强调砖与印记竖框色 |

## 使用方式

```bash
# 预览
npx hyperframes preview

# 自定义中央印记与强调色导出 1080p MP4
npx hyperframes render --variables '{"center-code":"02 // NEXT","color-accent":"#D97706"}'
```
