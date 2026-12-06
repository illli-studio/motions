# A24 黑色电影探照灯遮罩扫光 (`kinetic-spotlight-mask-wipe`)

A24 / Criterion 黑色电影片头风格的动效排版模板（`1920×1080`, `30fps`, `5.0s`）。纯黑天鹅绒底色（`#09090B`）搭配银盐宽银幕极细画框与 `124px` 幽灵描边字；`0.4s–2.4s` 锐利对角电影探照灯光束与 `clip-path` 同步横扫文字，逐字点亮象牙白（`#FAF8F5`）与鎏金高光关键词（`#EAB308`）；`2.4s–3.1s` 宽银幕光圈对称展开并稳态停留至 `5.0s`。

## 可编辑参数 (`data-composition-variables`)

| 参数 ID | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `kicker` | `string` | `A STUDIO ORIGINAL` | 顶部电影片头标语 |
| `headline` | `string` | `用一行代码点亮` | 主标题第一行 |
| `highlight-word` | `string` | `电影级质感` | 鎏金高亮关键词 |
| `subtitle` | `string` | `100% 确定性渲染 · 帧级精准可控` | 底部副标题 |
| `color-accent` | `color` | `#EAB308` | 鎏金高光强调色 |

## 使用方式

```bash
# 预览
npx hyperframes preview

# 自定义参数导出 1080p MP4
npx hyperframes render --variables '{"kicker":"A STUDIO ORIGINAL","headline":"用一行代码点亮","highlight-word":"电影级质感","subtitle":"100% 确定性渲染 · 帧级精准可控","color-accent":"#EAB308"}'
```
