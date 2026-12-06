# 流动丝带漏斗转化图 (`dataviz-funnel-sankey-flow`)

黑曜石金融编辑风 4 阶段桑基漏斗转化图模板（`1920×1080`, `30fps`, `6.0s`）。采用平滑 SVG 三次贝塞尔曲线丝带（非生硬三角形）、柔和暗青色流失分支、沿中轴持续流动的确定性虚线能量流，以及香槟金最终转化高光徽章。

## 可编辑参数 (`data-composition-variables`)

| 参数 ID | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `title` | `string` | `全链路转化漏斗分析` | 顶部主标题文案 |
| `s1-label` | `string` | `曝光` | 阶段 1 名称 |
| `s2-label` | `string` | `点击` | 阶段 2 名称 |
| `s3-label` | `string` | `试用` | 阶段 3 名称 |
| `s4-label` | `string` | `转化` | 阶段 4 名称 |
| `color-flow` | `color` | `#34D399` | 主留存丝带荧光薄荷绿 |
| `color-gold` | `color` | `#E9C46A` | 最终转化高光香槟金 |

## 使用方式

```bash
# 预览
npx hyperframes preview

# 自定义参数导出 1080p MP4
npx hyperframes render --variables '{"title":"Q4 增长转化漏斗","s1-label":"触达","s4-label":"付费","color-flow":"#34D399"}'
```
