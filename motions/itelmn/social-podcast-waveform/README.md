# 黑胶播客音频波形播放卡 (`social-podcast-waveform`)

Vinyl Hi-Fi Studio 风格的播客音频波形播放卡（`1920×1080`, `30fps`, `6.0s`）。深浓缩咖啡炭黑 `#181412`、拉丝琥珀金 `#D97706` 与复古奶油白 `#F5F0E6` 构成温暖的 Hi-Fi 模拟录音室质感。左侧为带同心纹路、陶土红标心与唱臂的精密 SVG 黑胶唱片（线性旋转 `0 → 180deg`），右侧呈现节目名、单集标题、金句摘录、44 根确定性正弦波均衡器柱与实时走字时间码（`00:00 → 00:06`）。

## 可编辑参数 (`data-composition-variables`)

| 参数 ID | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `show-name` | `string` | `ANALOGUE FUTURES` | 播客节目名称 |
| `episode-title` | `string` | `Designing Interfaces That Feel Like Instruments` | 单集标题 |
| `quote` | `string` | `“The best digital tools carry the warmth, weight, and tactile honesty of a well-crafted studio console.”` | 嘉宾/主播引用金句 |
| `color-accent` | `color` | `#D97706` | 拉丝琥珀主强调色 |

## 使用方式

```bash
# 预览
npx hyperframes preview

# 自定义参数导出 1080p MP4
npx hyperframes render --variables '{"show-name":"DESIGN SESSIONS","episode-title":"Craft in the Age of Speed","color-accent":"#D97706"}'
```
