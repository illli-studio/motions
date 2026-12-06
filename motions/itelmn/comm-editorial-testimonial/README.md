# 杂志级用户口碑评价板 (`comm-editorial-testimonial`)

Monocle / New Yorker 刊物书评版式风格用户口碑评价板（`1920×1080`, `30fps`, `5.5s`）。温润档案亚麻纸色 `#F5F0E6` 搭配深森林绿 `#143D2B` 印刷油墨、雕塑感超大双引号、5 枚琥珀金 `#D97706` 矢量五星依次点亮与底部认证创作者签名条，适用于产品口碑证言、课程学员反馈、客户案例背书与品牌社媒片断。

## 可编辑参数 (`data-composition-variables`)

| 参数 ID | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `quote-text` | `string` | `以前剪一条片子要熬通宵，现在套模板十分钟直接成片。` | 核心用户评价正文 |
| `author-name` | `string` | `林致远 · 独立科技博主` | 评价人姓名与头衔 |
| `author-role` | `string` | `VERIFIED CREATOR // 50W+ 粉丝` | 身份认证与影响力量级 |
| `rating-label` | `string` | `5.0 / 5.0 推荐指数` | 顶部右侧评分标签 |
| `color-accent` | `color` | `#143D2B` | 印刷主墨色、边框与印章色 |

## 使用方式

```bash
# 预览
npx hyperframes preview

# 自定义参数导出 1080p MP4
npx hyperframes render --variables '{"quote-text":"上线第一周转化率直接翻倍，视觉质感完全不像套模板。","author-name":"沈清禾 · 品牌主理人","color-accent":"#143D2B"}'
```
