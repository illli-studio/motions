# 价格锚点对比冲击卡 (`comm-price-anchor-card`)

深岩板高对比度瑞士风格价格锚点对比动效模板（`1920×1080`, `30fps`, `5.5s`）。左侧传统方案价格先以锐利绯红 SVG 斜线划除，随后右侧象牙白与翡翠绿建筑级方案卡强力切入定格，适用于产品转化、开源价值对比、促销权益展示与商业汇报。

## 可编辑参数 (`data-composition-variables`)

| 参数 ID | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `old-label` | `string` | `传统外包定制` | 左侧传统方案标题 |
| `old-price` | `string` | `¥8,000` | 左侧被划除的锚点原价 |
| `new-label` | `string` | `开源模板库` | 右侧主推方案标题 |
| `new-price` | `string` | `¥0` | 右侧主推方案价格 |
| `save-badge` | `string` | `立省 100% · 永久开源` | 右侧顶部高亮折扣/优势徽章 |
| `color-accent` | `color` | `#10B981` | 右侧主推方案强调色 |

## 使用方式

```bash
# 预览
npx hyperframes preview

# 自定义参数导出 1080p MP4
npx hyperframes render --variables '{"old-label":"传统外包定制","old-price":"¥8,000","new-label":"开源模板库","new-price":"¥0","save-badge":"立省 100% · 永久开源","color-accent":"#10B981"}'
```
