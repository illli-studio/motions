# 蒙德里安色块占比图 (`dataviz-mondrian-treemap`)

Piet Mondrian × 现代主义海报风格的满画幅矩形树图占比动效模板（`1920×1080`, `30fps`, `5.5s`）。采用 `5px #141414` 硬朗建筑油墨分割线与 5 块严格按真实面积比例（`42% / 24% / 16% / 11% / 7%`）排布的高纯度平涂色块（深钴蓝、暖赭黄、植物绿、暖粉笔白、绯红），通过 `clip-path` 几何擦除依次铺展并伴随巨型裁切百分比数字滚屏，适用于预算拆解、营收构成、市场份额与时间分配可视化。

## 可编辑参数 (`data-composition-variables`)

| 参数 ID | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `title` | `string` | `预算分配 · 100% 占比拆解` | 顶部编辑部标题栏文案 |
| `b1-label` / `b1-pct` | `string` / `number` | `核心研发` / `42` | 色块 1（深钴蓝）标签与占比 |
| `b2-label` / `b2-pct` | `string` / `number` | `算力基建` / `24` | 色块 2（暖赭黄）标签与占比 |
| `b3-label` / `b3-pct` | `string` / `number` | `产品设计` / `16` | 色块 3（植物绿）标签与占比 |
| `b4-label` / `b4-pct` | `string` / `number` | `增长营销` / `11` | 色块 4（暖粉笔白）标签与占比 |
| `b5-label` / `b5-pct` | `string` / `number` | `社区运营` / `7` | 色块 5（绯红）标签与占比 |

## 使用方式

```bash
# 预览
npx hyperframes preview

# 自定义参数导出 1080p MP4（色块面积会随占比数值自动重算）
npx hyperframes render --variables '{"title":"年度营收构成 · 100% 拆解","b1-label":"SaaS 订阅","b1-pct":48,"b2-label":"企业定制","b2-pct":22,"b3-label":"插件分成","b3-pct":15,"b4-label":"培训咨询","b4-pct":10,"b5-label":"其他收入","b5-pct":5}'
```
