# 日系折纸展开式核心功能手风琴 (`launch-feature-accordion`)

MUJI × Editorial Print 风格全出血核心功能手风琴动效模板（`1920×1080`, `30fps`, `6.0s`）。暖亚麻纸底色 `#F0ECE3`、2px 墨黑 `#1A1918` 水平分割线与陶土红 `#C2410C` 激活索引块；高亮依次扫过 01→02→03 后在 04 焦点条目上以日系折纸方式平滑展开说明与规格标签。

## 可编辑参数 (`data-composition-variables`)

| 参数 ID | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `header` | `string` | `CORE ARCHITECTURE · 核心能力清单` | 顶部栏标题 |
| `f1-title` | `string` | `零代码变量面板` | 第 01 条核心功能标题 |
| `f2-title` | `string` | `帧级确定性渲染` | 第 02 条核心功能标题 |
| `f3-title` | `string` | `AI Agent 原生调用` | 第 03 条核心功能标题 |
| `f4-title` | `string` | `MIT 开源可商用` | 第 04 条焦点功能标题 |
| `f4-desc` | `string` | `完整源码开放，支持私有化部署、二次定制与商业项目零限制交付。` | 第 04 条展开详细说明 |
| `color-accent` | `color` | `#C2410C` | 陶土红索引块与点缀色 |

## 使用方式

```bash
# 预览
npx hyperframes preview

# 自定义参数导出 1080p MP4
npx hyperframes render --variables '{"header":"PRODUCT HIGHLIGHTS","f4-title":"企业级私有部署","color-accent":"#C2410C"}'
```
