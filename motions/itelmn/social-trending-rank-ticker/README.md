# 热搜榜单实时冲榜滚动 (`social-trending-rank-ticker`)

Bloomberg 新闻室实时行情风格的热搜冲榜滚动动效模板（`1920×1080`, `30fps`, `6.0s`）。深岩炭黑画布搭配建筑级细线网格与高对比度状态章（`爆` / `热` / `新`），第 4 名话题在热度条暴涨与实时指数飙升中物理换位冲顶 `#1`。

## 可编辑参数 (`data-composition-variables`)

| 参数 ID | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `board-title` | `string` | `全网实时热搜榜` | 顶部榜单主标题 |
| `hot-topic` | `string` | `开源代码动画火了` | 从 `#4` 实时冲顶至 `#1` 的爆款话题 |
| `topic-2` | `string` | `AI 编程助手进入全自动时代` | 原 `#1`（换位后 `#2`）话题 |
| `topic-3` | `string` | `国产大飞机再签百架新订单` | 原 `#2`（换位后 `#3`）话题 |
| `topic-4` | `string` | `新一代固态电池量产突破` | 原 `#3`（换位后 `#4`）话题 |
| `topic-5` | `string` | `全球开发者大会新品前瞻` | `#5` 话题 |

## 使用方式

```bash
# 本地预览
npx hyperframes preview

# 自定义话题导出 1080p MP4
npx hyperframes render --variables '{"board-title":"科技热点实时榜","hot-topic":"开源代码动画火了"}'
```
