# 工业风产品界面聚焦演示 (`launch-browser-spotlight`)

致敬 Braun 工业设计 × 瑞士编辑排版的产品界面聚焦演示模板（`1920×1080`, `30fps`, `6.0s`）。暖灰泥底色（`#EAE8E2`）、左侧 64% 精加工炭黑浏览器工作台（侧栏、画布、导出检视器），搭配 `220px` 工业信号橙（`#D9480F`）光学瞄准镜准星依次平滑巡航至三个核心功能区并触发目标角标脉冲，右侧 36% 实时切换功能说明读数与状态导轨。

## 可编辑参数 (`data-composition-variables`)

| 参数 ID | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `product-name` | `string` | `AETHER STUDIO` | 顶部栏产品品牌名称 |
| `spot-1-title` | `string` | `01 智能布局` | 聚焦点 01（侧栏区域）标题 |
| `spot-2-title` | `string` | `02 实时变量` | 聚焦点 02（画布区域）标题 |
| `spot-3-title` | `string` | `03 本地导出` | 聚焦点 03（导出检视器）标题 |
| `color-accent` | `color` | `#D9480F` | 光学准星、目标角标与强调色 |

## 使用方式

```bash
# 预览
npx hyperframes preview

# 自定义参数导出 1080p MP4
npx hyperframes render --variables '{"product-name":"AETHER STUDIO","spot-1-title":"01 智能布局","spot-2-title":"02 实时变量","spot-3-title":"03 本地导出","color-accent":"#D9480F"}'
```
