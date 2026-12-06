# Olivetti 档案宣言打字机 (`kinetic-manifesto-typewriter`)

Olivetti / Monocle 档案编辑宣言风格的动效排版模板（`1920×1080`, `30fps`, `5.5s`）。原色棉纸底（`#F6F2E9`）搭配暖炭墨（`#1A1917`）、朱红墨带双边栏线（`#C81E1E`）与左侧回车行号刻度；`0.3s–2.5s` 逐字打出粗体宣言并伴随机械方块光标跳动；`2.6s–3.3s` 围绕高潮短语手绘朱红 SVG 编辑方框与双下划线；`3.15s–3.55s` 底部压印 `MANIFESTO // NO.04` 档案印章并稳态停留至 `5.5s`。

## 可编辑参数 (`data-composition-variables`)

| 参数 ID | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `kicker` | `string` | `CREATOR MANIFESTO // 2026` | 顶部刊头编号 |
| `line-1` | `string` | `好工具不该把你困在时间轴里，` | 宣言第一行 |
| `line-2` | `string` | `而该让每一个好想法` | 宣言第二行 |
| `highlight` | `string` | `三分钟内成片。` | 高潮强调短语 |
| `color-accent` | `color` | `#C81E1E` | 朱红墨带强调色 |

## 使用方式

```bash
# 预览
npx hyperframes preview

# 自定义参数导出 1080p MP4
npx hyperframes render --variables '{"kicker":"CREATOR MANIFESTO // 2026","line-1":"好工具不该把你困在时间轴里，","line-2":"而该让每一个好想法","highlight":"三分钟内成片。","color-accent":"#C81E1E"}'
```
