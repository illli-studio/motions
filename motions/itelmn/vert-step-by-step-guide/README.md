# 竖屏蓝图分步教程流 (`vert-step-by-step-guide`)

普鲁士蓝工程蓝图风格 9:16 竖屏分步流程模板（`1080×1920`, `30fps`, `5.8s`）。深蓝 `#0D2647` 画布叠加 `40px` 工程制图网格与粉笔黄 `#FDE047` 垂直时间轴轨道，通过逐段点亮的 SVG 垂直连线串联 3 个编号步骤模块，严格遵循竖屏安全区（顶部 `160px` / 底部 `240px`）。

## 可编辑参数 (`data-composition-variables`)

| 参数 ID | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `title` | `string` | `3 步做出电影级动效` | 顶部主标题 |
| `step-1` | `string` | `挑选心仪模板 · 覆盖 10 大场景` | 步骤 01 内容 |
| `step-2` | `string` | `修改文案与配色 · 无需写代码` | 步骤 02 内容 |
| `step-3` | `string` | `导出高清成片 · 帧级精准不掉帧` | 步骤 03 内容 |
| `footer-tip` | `string` | `BLUEPRINT // 收藏备用` | 底部提示标签 |
| `color-accent` | `color` | `#FDE047` | 粉笔黄强调色与轨道连线色 |

## 使用方式

```bash
# 预览
npx hyperframes preview

# 自定义参数导出 9:16 竖屏 MP4
npx hyperframes render --variables '{"title":"3 步搞定高效复盘","step-1":"收集核心数据 · 锁定关键指标","step-2":"定位瓶颈环节 · 找到杠杆点","step-3":"沉淀标准流程 · 下周直接复用"}'
```
