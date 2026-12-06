# 包豪斯几何神经网络前向传播 (`ai-neural-layer-pulse`)

包豪斯几何科技风格的 4 层神经网络前向传播动效模板（`1920×1080`, `30fps`, `6.0s`）。深哑光炭黑底色（`#101114`）搭配建筑级细钢灰网格与 4 层 `3 → 5 → 5 → 2` 几何 SVG 神经晶格。`0.1s–0.8s` 全连接权重边沿精密绘制入场；`1.0s–3.2s` 拉丝金（`#EAB308`）与电光青（`#38BDF8`）前向传播脉冲自左向右逐层扫过并弹出节点同心环；`3.5s` 右侧输出置信度面板（`98.4% CONFIDENCE`）与分类概率条稳态锁定，`3.8s–6.0s` 博物馆级静帧定格。

## 可编辑参数 (`data-composition-variables`)

| 参数 ID | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `title` | `string` | `NEURAL FORWARD PASS` | 顶部建筑标头主标题 |
| `layer-in` | `string` | `INPUT LAYER` | 输入层底部标签 |
| `layer-out` | `string` | `OUTPUT LOGITS` | 输出层底部标签 |
| `confidence` | `string` | `98.4%` | 右侧核心输出置信度数值 |
| `color-pulse` | `color` | `#EAB308` | 前向传播主脉冲与锁章色彩 |

## 使用方式

```bash
# 预览
npx hyperframes preview

# 自定义参数导出 1080p MP4
npx hyperframes render --variables '{"title":"NEURAL FORWARD PASS","layer-in":"INPUT LAYER","layer-out":"OUTPUT LOGITS","confidence":"98.4%","color-pulse":"#EAB308"}'
```
