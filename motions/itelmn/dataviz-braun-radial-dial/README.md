# 博朗工业风环形精密仪表盘 (`dataviz-braun-radial-dial`)

致敬 Dieter Rams / Braun SK-4 工业硬件美学的精密环形仪表盘模板（`1920×1080`, `30fps`, `6.0s`）。温润阳极氧化灰机身、60 格精密 SVG 径向刻度、三层同心弧环与机械指针联动扫动，搭配右侧硬件规格面板与等宽实时计数读数。

## 可编辑参数 (`data-composition-variables`)

| 参数 ID | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `title` | `string` | `核心效能监控` | 右侧主标题文案 |
| `center-value` | `number` | `94.2` | 中心主仪表及首项指标数值（0–100） |
| `metric-1-label` | `string` | `渲染效率` | 第一项指标名称 |
| `metric-2-label` | `string` | `缓存命中` | 第二项指标名称 |
| `metric-3-label` | `string` | `资源占用` | 第三项指标名称 |
| `color-orange` | `color` | `#E85D04` | 博朗信号橙主强调色 |

## 使用方式

```bash
# 预览
npx hyperframes preview

# 自定义参数导出 1080p MP4
npx hyperframes render --variables '{"title":"集群健康监控","center-value":96.8,"color-orange":"#E85D04"}'
```
