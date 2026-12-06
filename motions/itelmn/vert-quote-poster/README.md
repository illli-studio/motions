# 竖屏杂志风金句海报 (`vert-quote-poster`)

Kinfolk / Monocle 杂志风格 9:16 竖屏金句排版海报动效模板（`1080×1920`, `30fps`, `5.2s`）。采用原色亚麻底色（`#F4EFE6`）、赤陶色左侧装帧脊线（`#B84A27`）、雕塑感超大引号与逐行遮罩升起的 76px 中文金句，底部配档案式作者署名栏。内置顶部 `160px` 与底部 `240px` 竖屏安全区。

## 可编辑参数 (`data-composition-variables`)

| 参数 ID | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `kicker` | `string` | `DAILY NOTE // 每日金句` | 顶部栏目眉标 |
| `quote-line-1` | `string` | `真正的效率，` | 金句第一行 |
| `quote-line-2` | `string` | `不是做得更快，` | 金句第二行 |
| `quote-line-3` | `string` | `而是不再重复造轮子。` | 金句第三行（底部带赤陶强调线） |
| `author` | `string` | `CREATOR ARCHIVE · 2026` | 底部作者/出处档案署名 |
| `color-accent` | `color` | `#B84A27` | 赤陶装帧脊线、引号与强调色 |

## 使用方式

```bash
# 预览
npx hyperframes preview

# 自定义参数导出 9:16 竖屏 MP4
npx hyperframes render --variables '{"kicker":"EDITORIAL // 创作笔记","quote-line-1":"把重复留给代码，","quote-line-2":"把时间留给创意，","quote-line-3":"这才是创作者的杠杆。","author":"STUDIO NOTE · 2026"}'
```
