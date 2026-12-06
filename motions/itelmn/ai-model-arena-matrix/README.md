# 大模型能力跑分对比矩阵 (`ai-model-arena-matrix`)

报刊编辑部矩阵（Editorial Broadsheet Matrix）视觉风格的大模型多维跑分对比动效模板（`1920×1080`, `30fps`, `5.5s`）。暖象牙档案纸底色（`#F8F5EE`）搭配利落 `2px` `#141413` 墨黑表格线与印刷裁切准星，涵盖 `推理 / 代码 / 速度 / 性价比` 四大核心维度 × 3 行大模型对比，冠军行以赤陶色（`#B84A27`）高亮抬升并落印 `★ #1 OVERALL` 印章。

## 动效节奏

- `0.00–0.50s`：报刊外框、报头与全部 `2px` 横竖墨黑表格线依次绘制展开
- `0.60–2.40s`：12 个评分单元格内横向进度条同步拉出，实时数字滚动递增
- `2.70–3.40s`：冠军模型行以赤陶色高亮抬升，同步落印 `★ #1 OVERALL` 冠军印章
- `3.60–5.50s`：稳定定格展示

## 可编辑参数 (`data-composition-variables`)

| 参数 ID | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `title` | `string` | `2026 大模型核心能力跑分矩阵` | 顶部报刊主标题 |
| `model-1` | `string` | `Gemini 2.5 Pro` | 冠军模型名称（第 1 行） |
| `model-2` | `string` | `Claude 3.7 Sonnet` | 对比模型名称（第 2 行） |
| `model-3` | `string` | `GPT-4.5 Turbo` | 对比模型名称（第 3 行） |
| `winner-badge` | `string` | `★ #1 OVERALL` | 冠军印章文案 |
| `color-accent` | `color` | `#B84A27` | 赤陶强调色 |

## 使用方式

```bash
# 预览
npx hyperframes preview

# 自定义参数导出 1080p MP4
npx hyperframes render --variables '{"title":"开源推理模型实测横评","model-1":"DeepSeek-R2","model-2":"Qwen3-Max","model-3":"Llama-4-405B","winner-badge":"★ #1 OVERALL","color-accent":"#B84A27"}'
```
