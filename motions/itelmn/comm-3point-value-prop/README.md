# 三栏架构核心卖点板 (`comm-3point-value-prop`)

Dieter Rams / 瑞士建筑网格风格三栏核心卖点展示板（`1920×1080`, `30fps`, `5.8s`）。以温润雪花石膏底色 `#F8F7F3`、2px 深炭黑 `#141413` 建筑分割线与陶土橙 `#C2410C` 序号构建三列满高空间，配合 3 枚定制几何 SVG 徽章按序逐笔描边绘制，适用于产品发布、商业提案、课程卖点与开源项目核心优势陈述。

## 可编辑参数 (`data-composition-variables`)

| 参数 ID | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `kicker` | `string` | `CORE ADVANTAGES // 核心优势` | 顶部栏左侧主题标签 |
| `pillar-1` | `string` | `零学习成本` | 第一栏核心卖点标题 |
| `desc-1` | `string` | `可视化直接改文字与配色，打开即出片` | 第一栏说明文案 |
| `pillar-2` | `string` | `开源可商用` | 第二栏核心卖点标题 |
| `desc-2` | `string` | `全套源码开放，个人与团队项目皆可使用` | 第二栏说明文案 |
| `pillar-3` | `string` | `帧级高清导出` | 第三栏核心卖点标题 |
| `desc-3` | `string` | `确定性逐帧渲染，告别掉帧与压缩糊屏` | 第三栏说明文案 |
| `color-accent` | `color` | `#C2410C` | 序号、徽章点缀与进度条主题色 |

## 使用方式

```bash
# 预览
npx hyperframes preview

# 自定义参数导出 1080p MP4
npx hyperframes render --variables '{"kicker":"PRODUCT PILLARS // 产品优势","pillar-1":"极速上手","color-accent":"#C2410C"}'
```
