# 杂志感社媒金句爆款卡 (`social-editorial-tweet-quote`)

纸媒杂志 × 社交帖子美学的社媒金句爆款卡动效模板（`1920×1080`, `30fps`, `5.5s`）。暖白档案纸底色（`#F5F2EA`）搭配利落 `2.5px` `#141413` 墨黑线框与四角印刷裁切准星，顶部呈现编辑部作者报头（`@创作者 · VERIFIED`）与期刊编号，中央以 `62px` 巨型排版展示社媒金句，并用赤陶色（`#B84A27`）高亮扫印核心金句词，底部三栏细线互动条（赞 / 转发 / 收藏）在 `1.4–3.2s` 实时滚动增长，`3.4–5.5s` 稳定定格。

## 可编辑参数 (`data-composition-variables`)

| 参数 ID | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `author-name` | `string` | `林知行` | 顶部作者署名 |
| `handle` | `string` | `@创作者` | 社媒账号标识 |
| `post-text` | `string` | `真正拉开差距的从来不是工具本身，而是你把复杂问题提炼成【一眼看懂的叙事能力】。` | 金句正文（可用 `【...】` 指定赤陶高亮词） |
| `likes` | `number` | `4280` | 点赞目标数量 |
| `bookmarks` | `number` | `9620` | 收藏目标数量 |
| `color-accent` | `color` | `#B84A27` | 赤陶强调色 |

## 使用方式

```bash
# 预览
npx hyperframes preview

# 自定义参数导出 1080p MP4
npx hyperframes render --variables '{"author-name":"陈叙白","handle":"@chenxubai","post-text":"好内容不是把信息塞满，而是帮读者【删掉所有不重要的部分】。","likes":8640,"bookmarks":15200,"color-accent":"#B84A27"}'
```
