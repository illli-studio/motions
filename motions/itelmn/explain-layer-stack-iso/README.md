# 等距透视三层架构解剖图 (`explain-layer-stack-iso`)

建筑剖面图风格（Isometric Architectural Cutaway）的三层系统架构等距分解动效模板（`1920×1080`, `30fps`, `6.0s`）。暖混凝土建筑底色（`#ECEAE4`）搭配工程制图网格、Z 轴高程标尺与 3 块 30° 等距菱形投影建筑体块（`01 表现层 UI` 陶土红 `#B84A27` / `02 引擎层 GSAP` 深板岩 `#1E293B` / `03 输出层 MP4` 森林绿 `#14532D`）。`t=0` 紧密叠合为一体，随后在 `0.5s–2.2s` 以 `power4.out` 平滑垂直炸开并展开垂直对齐基准线；右侧精密水平引出线同步绘制并展开三层架构说明卡，`3.6s–6.0s` 博物馆级静帧定格。

## 可编辑参数 (`data-composition-variables`)

| 参数 ID | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `title` | `string` | `三层架构等距解剖` | 顶部建筑制图标头主标题 |
| `layer-1` | `string` | `01 表现层 UI` | 顶层架构名称 |
| `layer-2` | `string` | `02 引擎层 GSAP` | 中层架构名称 |
| `layer-3` | `string` | `03 输出层 MP4` | 底层架构名称 |
| `color-top` | `color` | `#B84A27` | 顶层体块及主强调色（自动推导侧面阴影明度） |

## 使用方式

```bash
# 预览
npx hyperframes preview

# 自定义参数导出 1080p MP4
npx hyperframes render --variables '{"title":"三层架构等距解剖","layer-1":"01 表现层 UI","layer-2":"02 引擎层 GSAP","layer-3":"03 输出层 MP4","color-top":"#B84A27"}'
```
