# 博朗风双向光谱定位标尺 (`explain-spectrum-slider`)

博朗精密工业标尺风（Braun Precision Scale）双向光谱定位动效模板（`1920×1080`, `30fps`, `5.5s`）。暖灰泥工业机身 `#EAE7DF` 内嵌全宽 50 格精密 SVG 刻度轨，左右两端锚定对比极值（`手动逐帧 · 慢` ↔ `代码模板 · 极速`）。`0.6–2.4s` 触感信号橙 `#E85D04` 滑块指针携 `back.out(1.3)` 弹簧阻尼滑行至目标刻度并锁定读数标牌（`最佳平衡点 · 88%`），`3.2–5.5s` 平稳定格。

## 可编辑参数 (`data-composition-variables`)

| 参数 ID | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `title` | `string` | `视频生产效率光谱定位` | 顶部仪器主标题 |
| `left-pole` | `string` | `手动逐帧 · 慢` | 左端 00% 极值说明 |
| `right-pole` | `string` | `代码模板 · 极速` | 右端 100% 极值说明 |
| `marker-label` | `string` | `最佳平衡点 · 88%` | 指针锁定读数标牌文案 |
| `color-accent` | `color` | `#E85D04` | 滑块、刻度进尺与状态灯信号橙强调色 |

## 使用方式

```bash
# 本地预览
npx hyperframes preview

# 自定义参数导出 1080p MP4
npx hyperframes render --variables '{"title":"AI 推理延迟与质量权衡","left-pole":"极致低延迟","right-pole":"深度思考推理","marker-label":"生产推荐区 · 88%"}'
```
