# 陶土杂志风复利增长柱线图 (`dataviz-terracotta-growth`)

Kinfolk × Bloomberg 杂志社论风格的复利增长柱线组合图模板（`1920×1080`, `30fps`, `6.0s`）。采用暖石底纸（`#F2EFE7`）、深苔藓墨色（`#1F2421`）、柔和灰绿蓄力柱与陶土红（`#B84A27`）爆发柱，结合非对称瑞士双栏网格、176px 超大等宽滚动数字、平滑贝塞尔增长曲线与森林绿拐点标注旗标。

## 可编辑参数 (`data-composition-variables`)

| 参数 ID | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `eyebrow` | `string` | `ANNUAL COMPOUNDING · FY 2026` | 左上角等宽眉标 |
| `headline` | `string` | `复利拐点在第九个月彻底拉开代差` | 左侧核心洞察标题 |
| `target-value` | `number` | `24800` | 年末目标数值（驱动超大数字滚屏与 Y 轴刻度） |
| `growth-badge` | `string` | `↑ 3.4× 年度增长` | 边框增长徽章文案 |
| `callout-text` | `string` | `拐点突破 ↗` | 森林绿拐点标注旗标文案 |
| `color-accent` | `color` | `#B84A27` | 陶土强调色（爆发柱、曲线、进度条） |
| `color-ground` | `color` | `#F2EFE7` | 暖石底纸背景色 |

## 使用方式

```bash
# 预览
npx hyperframes preview

# 自定义参数导出 1080p MP4
npx hyperframes render --variables '{"eyebrow":"ARR GROWTH · 2026","target-value":48600,"growth-badge":"↑ 4.2× 年度增长","callout-text":"Q4 爆发拐点 ↗"}'
```
