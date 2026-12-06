# 瑞士国际主义动态排行榜竞赛 (`dataviz-swiss-bar-race`)

致敬 Josef Müller-Brockmann 瑞士国际主义海报风格的动态排行榜竞赛模板（`1920×1080`, `30fps`, `6.0s`）。暖新闻纸底色（`#F4F1EA`）、纯黑（`#111111`）2px 结构分割线、右下角 6% 透明度裁切巨型年份水印，以及 6 组实时扩张并动态互换排名的水平条形柱——朱砂红（`#D9381E`）条柱从第 4 名一路反超至第 1 名，伴随柱端等宽实时跳动分值。

## 可编辑参数 (`data-composition-variables`)

| 参数 ID | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `title` | `string` | `MOTION ENGINE BENCHMARK` | 顶部瑞士粗黑主标题 |
| `watermark` | `string` | `2026` | 右下角出血裁切巨型水印数字 |
| `leader-name` | `string` | `UI2V` | 反超夺冠项名称（同步更新柱标签与底部徽章） |
| `unit` | `string` | `pts` | 柱端分值单位 |
| `color-leader` | `color` | `#D9381E` | 反超夺冠柱朱砂红强调色 |

## 使用方式

```bash
# 预览
npx hyperframes preview

# 自定义参数导出 1080p MP4
npx hyperframes render --variables '{"title":"AI VIDEO ENGINE INDEX","watermark":"2026","leader-name":"UI2V","unit":"pts","color-leader":"#D9381E"}'
```
