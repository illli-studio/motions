# 实时投票百分比对决条 (`social-poll-live-vote`)

瑞士编辑部风格实时投票百分比对决动效模板（`1920×1080`, `30fps`, `5.5s`）。暖米纸基底 `#FAF8F4` 搭配 `2.5px` 粗墨黑边框，1.0s 时矢量光标点击第一项并触发 4 条水平投票进度条竞速展开（`54% / 24% / 14% / 8%`），配合实时等宽百分比读数与 `✓ WINNER` 印章定格。

## 可编辑参数 (`data-composition-variables`)

| 参数 ID | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `question` | `string` | `做一条爆款数据动效视频，你最倾向哪种方式？` | 投票主问题 |
| `opt-1` | `string` | `直接套开源代码模板` | 选项 1（获胜项，54%） |
| `opt-2` | `string` | `AE 手动打关键帧` | 选项 2（24%） |
| `opt-3` | `string` | `剪映内置特效拼接` | 选项 3（14%） |
| `opt-4` | `string` | `纯文字字幕不加动效` | 选项 4（8%） |
| `total-votes` | `string` | `12,480 票` | 顶部总票数显示 |
| `color-win` | `color` | `#DC2626` | 获胜条朱红强调色 |

## 使用方式

```bash
# 预览
npx hyperframes preview

# 自定义参数导出 1080p MP4
npx hyperframes render --variables '{"question":"你最常用的剪辑工作流是？","opt-1":"代码驱动模板","total-votes":"28,940 票","color-win":"#DC2626"}'
```
