# Prompt 到成品的双屏生成引擎 (`ai-prompt-to-output`)

Anthropic 暖调编辑排版与等宽代码结合的双屏 AI 生成动效模板（`1920×1080`, `30fps`, `6.0s`）。左半屏采用陶土暖羊皮纸底色（`#F4EFE6`）与深墨色（`#181715`）等宽提示词编辑器（`PROMPT // INPUT`），`0.2s–1.9s` 逐字确定性键入并同步递增 Token 计数；`2.0s–2.5s` 铜色（`#D97706`）垂直能量缝隙自上而下疾扫触发右半屏哑光黑墨（`#141518`）成品画布（`SYNTHESIS // OUTPUT`）；`2.4s–4.0s` 几何仪表盘模块、动态指标计数、SVG 柱状与薄荷绿（`#34D399`）趋势折线依次装配，最终落印 `✓ GENERATED IN 1.4s` 印章，`4.2s–6.0s` 稳态定格。

## 可编辑参数 (`data-composition-variables`)

| 参数 ID | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `prompt-text` | `string` | `Build an executive SaaS revenue cockpit with ARR velocity, net retention telemetry, and Swiss editorial precision.` | 左侧逐字输入的提示词文本 |
| `output-title` | `string` | `Q4 REVENUE COCKPIT` | 右侧生成成品主标题 |
| `output-sub` | `string` | `LIVE ARTIFACT · 3 MODULES` | 右侧生成成品副标题 |
| `speed-badge` | `string` | `GENERATED IN 1.4s` | 右下角薄荷绿完成速度印章文案 |
| `color-copper` | `color` | `#D97706` | 能量缝隙与核心高亮铜色 |

## 使用方式

```bash
# 预览
npx hyperframes preview

# 自定义参数导出 1080p MP4
npx hyperframes render --variables '{"prompt-text":"Design a real-time AI telemetry studio...","output-title":"TELEMETRY STUDIO","output-sub":"LIVE ARTIFACT · 3 MODULES","speed-badge":"GENERATED IN 1.4s","color-copper":"#D97706"}'
```
