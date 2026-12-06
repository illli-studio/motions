# 博朗机械翻页倒计时器 (`comm-flash-countdown`)

Braun / Teenage Engineering 工业设计风格的机械翻页倒计时模板（`1920×1080`, `30fps`, `5.0s`）。暖工业米白底色（`#F2EFE9`）搭配朱红（`#DC2626`）顶部 `LIMITED DROP` 警示条、醒目活动主标题与副标题；视觉焦点为嵌入式哑光炭黑（`#161616`）机械翻页数字仓，`00 : 14 : 59` 随精确 1 秒节拍逐秒 3D 翻页递减至 `00 : 14 : 55`，全程确定性可任意帧定位。

## 可编辑参数 (`data-composition-variables`)

| 参数 ID | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `badge-text` | `string` | `LIMITED DROP // 限时倒计时` | 顶部朱红条带徽章文案 |
| `headline` | `string` | `早鸟特惠 · 仅剩最后名额` | 活动大标题 |
| `subline` | `string` | `包含 100 套全套源文件与持续更新权益` | 活动权益副标题 |
| `color-accent` | `color` | `#DC2626` | 朱红警示强调色 |

## 使用方式

```bash
# 预览
npx hyperframes preview

# 自定义参数导出 1080p MP4
npx hyperframes render --variables '{"badge-text":"LIMITED DROP // 限时倒计时","headline":"早鸟特惠 · 仅剩最后名额","subline":"包含 100 套全套源文件与持续更新权益","color-accent":"#DC2626"}'
```
