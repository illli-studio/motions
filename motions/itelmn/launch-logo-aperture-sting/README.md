# 徕卡机械光圈品牌落版 (`launch-logo-aperture-sting`)

致敬徕卡精密光学工艺的品牌落版动效模板（`1920×1080`, `30fps`, `4.5s`）。哑光黑（`#0C0D10`）光学暗房背景、机加工枪灰金属镜筒（`#26282E`）与经典徕卡红点（`#DC2626`）。第 0 帧 8 片 SVG 精密机械光圈叶片紧紧闭合在红点周围；`0.2s–1.4s` 叶片随镜筒刻度同步旋开（`power4.inOut`），底部焦距标尺从 `f/16` 校准至 `f/1.4 · 35MM`，顺滑揭示几何字母徽标、宽字距品牌主标与副标题，并在 `2.0s–4.5s` 静止定格。

## 可编辑参数 (`data-composition-variables`)

| 参数 ID | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `monogram` | `string` | `U` | 居中几何光学徽标单字母 |
| `brand-name` | `string` | `UI2V STUDIO` | 宽字距纯白品牌主标 |
| `tagline` | `string` | `让代码成为你的动效引擎` | 主标下方副标题 / 品牌标语 |
| `color-dot` | `color` | `#DC2626` | 徕卡红点与焦距指针强调色 |

## 使用方式

```bash
# 预览
npx hyperframes preview

# 自定义参数导出 1080p MP4
npx hyperframes render --variables '{"monogram":"U","brand-name":"UI2V STUDIO","tagline":"让代码成为你的动效引擎","color-dot":"#DC2626"}'
```
