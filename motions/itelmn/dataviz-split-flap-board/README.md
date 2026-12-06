# 机场机械翻牌数据大屏 (`dataviz-split-flap-board`)

Solari di Udine 经典机场机械翻牌大屏风格 KPI 数据看板（`1920×1080`, `30fps`, `5.5s`）。哑光炭黑建筑外壳、嵌入式深铝翻牌模块与 2px 中轴铰链、逐行错峰机械翻牌滚落动效及信号黄状态指示灯。

## 可编辑参数 (`data-composition-variables`)

| 参数 ID | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `board-title` | `string` | `Q4 核心业务实时看板` | 顶部大屏标题 |
| `row-1-label` | `string` | `季度营收` | 第 1 行指标名称 |
| `row-1-val` | `string` | `¥482.6K` | 第 1 行机械翻牌数值（最多 8 位） |
| `row-2-label` | `string` | `活跃用户` | 第 2 行指标名称 |
| `row-2-val` | `string` | `36,940` | 第 2 行机械翻牌数值（最多 8 位） |
| `row-3-label` | `string` | `次月留存` | 第 3 行指标名称 |
| `row-3-val` | `string` | `84.2%` | 第 3 行机械翻牌数值（最多 8 位） |
| `row-4-label` | `string` | `综合评分` | 第 4 行指标名称 |
| `row-4-val` | `string` | `9.8/10` | 第 4 行机械翻牌数值（最多 8 位） |

## 使用方式

```bash
# 预览
npx hyperframes preview

# 自定义参数导出 1080p MP4
npx hyperframes render --variables '{"board-title":"年度增长总览","row-1-val":"¥1.28M","row-2-val":"128,400","row-3-val":"91.5%","row-4-val":"9.9/10"}'
```
