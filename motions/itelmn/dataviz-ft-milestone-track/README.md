# 财经周刊里程碑轨道图 (`dataviz-ft-milestone-track`)

Financial Times × The Economist 财经周刊编辑部风格的水平里程碑轨道图动效模板（`1920×1080`, `30fps`, `6.0s`）。采用标志性三文鱼报纸底色（`#FFF1E5`）、报纸油墨黑（`#1A1816`）、FT 勃艮第酒红主轨（`#990F3D`）与石板青日期戳（`#0D7680`），配合顶部双线报头与 5 个上下交替延伸的编辑部引线节点，适用于年度路线图、产品演进史、融资与开源生态里程碑展示。

## 可编辑参数 (`data-composition-variables`)

| 参数 ID | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `masthead` | `string` | `MILESTONE BRIEF · 2026` | 顶部双线刊头标签 |
| `headline` | `string` | `从零到开源生态：年度关键里程碑` | 报头主标题 |
| `m1-title` | `string` | `Q1 构想` | 第 1 节点里程碑标题 |
| `m2-title` | `string` | `Q2 原型` | 第 2 节点里程碑标题 |
| `m3-title` | `string` | `Q3 开源` | 第 3 节点里程碑标题 |
| `m4-title` | `string` | `Q4 爆发` | 第 4 节点里程碑标题 |
| `m5-title` | `string` | `2027 生态` | 第 5 节点（终点脉冲环）里程碑标题 |
| `color-accent` | `color` | `#990F3D` | 主轨道线、报头色块与终点目标环强调色 |

## 使用方式

```bash
# 预览
npx hyperframes preview

# 自定义参数导出 1080p MP4
npx hyperframes render --variables '{"masthead":"PRODUCT ROADMAP · 2026","headline":"核心版本演进路线图","m1-title":"Q1 立项","m5-title":"2027 全球化","color-accent":"#990F3D"}'
```
