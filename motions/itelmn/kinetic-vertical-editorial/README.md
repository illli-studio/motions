# 京都竖排刊头美学 (`kinetic-vertical-editorial`)

京都 / 银座书籍装帧风格的竖排动效排版模板（`1920×1080`, `30fps`, `5.2s`）。以温润和纸底色、墨韵竖排文字、纵向细线垂落与左下角朱砂印章落款，打造博物馆级东方极简开场与章节扉页。

## 可编辑参数 (`data-composition-variables`)

| 参数 ID | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `main-title` | `string` | `极简之境` | 右侧核心竖排大标题 |
| `sub-title` | `string` | `动效美学笔记 · 开源典藏` | 左侧副标题竖排文案 |
| `seal-char` | `string` | `印` | 左下角朱砂方印单字 |
| `issue-label` | `string` | `VOL.09 // 2026` | 底部刊号与年份标注 |
| `color-seal` | `color` | `#B91C1C` | 朱砂印章与点缀色 |

## 使用方式

```bash
# 预览
npx hyperframes preview

# 自定义参数导出 1080p MP4
npx hyperframes render --variables '{"main-title":"静水流深","sub-title":"东方美学映像志","seal-char":"雅","issue-label":"VOL.12 // 2026","color-seal":"#B91C1C"}'
```
