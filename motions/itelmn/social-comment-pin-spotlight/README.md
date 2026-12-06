# 神评论置顶高亮聚光 (`social-comment-pin-spotlight`)

建筑混凝土编辑风格（Architectural Concrete Editorial）的神评置顶高亮聚光模板（`1920×1080`, `30fps`, `5.5s`）。暖石色画布纵向排布 3 条全宽评论带；在 `1.3s` 处，中间神评物理抬升并反相转为哑光黑 `#141413` 巨石块，信号橙 `UP 主置顶 · 神评` 徽章锁入、点赞数飙升至 `+2,418`，上下两条评论退隐至 `0.42` 透明度。

## 可编辑参数 (`data-composition-variables`)

| 参数 ID | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `header` | `string` | `评论区高赞精选` | 顶部栏目标题 |
| `pinned-author` | `string` | `@架构师老陈` | 置顶神评作者昵称 |
| `pinned-comment` | `string` | `别问了，全是纯 HTML + GSAP 写的代码动画，改一行字就能直接 4K 渲染导出！` | 置顶神评正文 |
| `other-1` | `string` | `这个转场节奏太丝滑了，求问是用什么软件做的？` | 上方陪衬评论正文 |
| `other-2` | `string` | `收藏了，下期做科技测评片头直接套用这个模板！` | 下方陪衬评论正文 |
| `color-accent` | `color` | `#E85D04` | 置顶章、竖条、角标与高亮信号色 |

## 使用方式

```bash
# 本地预览
npx hyperframes preview

# 自定义评论内容导出 1080p MP4
npx hyperframes render --variables '{"header":"本期神评高亮","pinned-author":"@硬核观众","color-accent":"#E85D04"}'
```
