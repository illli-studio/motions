# 光学放大镜局部细节剖析 (`explain-loupe-magnifier`)

徕卡光学实验室风（Leica Optical Lab）局部细节放大剖析动效模板（`1920×1080`, `30fps`, `6.0s`）。哑光炭黑画布 `#121418` 上铺设精密示波器波形与刻度网格，直径 `340px` 的圆形光学放大镜镜圈（内嵌实时 `2.2×` 矢量光学放大视口、72 刻度精密表圈与琥珀 `#F59E0B` 十字准星）在 `0.4–2.4s` 平滑巡检并锁定核心异常节点，随后拉出折线引导线展开右侧解剖卡片（`关键细节 · 帧级零误差`），最后稳态停留 `3.6–6.0s`。

## 可编辑参数 (`data-composition-variables`)

| 参数 ID | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `title` | `string` | `渲染管线时序波形剖析` | 顶部仪器标题栏主标题 |
| `callout-title` | `string` | `关键细节 · 帧级零误差` | 右侧解剖标注卡片主标题 |
| `callout-desc` | `string` | `在 16.67ms 帧边界处通过光学级插值锁相，彻底消除亚像素撕裂与抖动。` | 右侧解剖卡片详细说明文案 |
| `color-accent` | `color` | `#F59E0B` | 徕卡琥珀准星、锁定脉冲与引导线强调色 |

## 使用方式

```bash
# 本地预览
npx hyperframes preview

# 自定义参数导出 1080p MP4
npx hyperframes render --variables '{"title":"音频相位漂移剖析","callout-title":"关键细节 · 亚毫秒同步","color-accent":"#F59E0B"}'
```
