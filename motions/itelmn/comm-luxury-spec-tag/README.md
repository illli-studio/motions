# 工业奢侈品参数规格卡 (`comm-luxury-spec-tag`)

Aesop / Leica 工业制图美学风格的产品参数规格卡模板（`1920×1080`, `30fps`, `5.5s`）。哑光黑曜石底色（`#111214`）配合暖香槟金（`#D6B88D`）精密制图细线与四角十字定位刻度。左侧建筑感展示区块呈现精密几何矢量轮廓徽章与大号产品名称（`AURA PRO · M1`）；右侧通过 SVG 折线引出括号依次揭示三条水平规格参数行与底部版本价格铭牌（`PRO EDITION · ¥1,299`），`0.2s–3.0s` 完成编排入场，`3.2s–5.5s` 稳态定格。

## 可编辑参数 (`data-composition-variables`)

| 参数 ID | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `product-name` | `string` | `AURA PRO · M1` | 左侧产品主标题 |
| `spec-1` | `string` | `材质 · 航空级阳极氧化铝` | 第 1 条核心参数文案 |
| `spec-2` | `string` | `重量 · 184g 轻量机身` | 第 2 条核心参数文案 |
| `spec-3` | `string` | `续航 · 48 小时超长待机` | 第 3 条核心参数文案 |
| `edition-tag` | `string` | `PRO EDITION · ¥1,299` | 底部版本与价格铭牌文案 |
| `color-accent` | `color` | `#D6B88D` | 暖香槟金精密制图强调色 |

## 使用方式

```bash
# 预览
npx hyperframes preview

# 自定义参数导出 1080p MP4
npx hyperframes render --variables '{"product-name":"AURA PRO · M1","spec-1":"材质 · 航空级阳极氧化铝","spec-2":"重量 · 184g 轻量机身","spec-3":"续航 · 48 小时超长待机","edition-tag":"PRO EDITION · ¥1,299","color-accent":"#D6B88D"}'
```
