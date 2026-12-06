# 竖屏点赞收藏关注结尾引导 (`vert-follow-bookmark-outro`)

质感编辑风 9:16 竖屏自媒体结尾引导动效模板（`1080×1920`, `30fps`, `5.2s`）。深丝绒炭黑画布搭配暖金建筑线框、双行记忆点钩子、节奏化三连互动胶囊（点赞 / 收藏 / 关注）与评论区关键词引导条，全程零外链，100% 适配小红书、抖音与视频号安全区规范。

## 可编辑参数 (`data-composition-variables`)

| 参数 ID | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `headline-1` | `string` | `怕找不到了？` | 第一行主标题 |
| `headline-2` | `string` | `先点赞收藏！` | 第二行强调标题 |
| `pill-1` | `string` | `点赞支持` | 第 1 枚互动胶囊文案 |
| `pill-2` | `string` | `收藏备用` | 第 2 枚互动胶囊文案 |
| `pill-3` | `string` | `关注更新` | 第 3 枚互动胶囊文案 |
| `comment-tip` | `string` | `评论区扣「模板」免费领全套` | 底部评论区关键词引导 |
| `color-accent` | `color` | `#EAB308` | 暖金线框、点亮胶囊与引导条强调色 |

## 使用方式

```bash
# 预览
npx hyperframes preview

# 自定义参数导出 9:16 竖屏 MP4
npx hyperframes render --variables '{"headline-1":"干货怕划走？","headline-2":"先点赞收藏！","comment-tip":"评论区扣「模板」直接领","color-accent":"#EAB308"}'
```
