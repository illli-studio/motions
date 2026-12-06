# 搜索框自动打字揭示 (`creator-search-reveal`)

清爽 Apple 浅灰画布悬浮搜索框动效模板（`1920×1080`, `30fps`, `5.0s`）。包含搜索胶囊弹出、逐字确定性打字揭示、三行下拉结果展开与矢量光标点击高亮选中。

## 可编辑参数 (`data-composition-variables`)

| 参数 ID | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `query-text` | `string` | `免费开源视频动效模板` | 搜索框自动键入文案 |
| `result-1` | `string` | `UI2V 开源动效模板库 · 1,301+ 模板` | 第一行推荐结果（光标点击高亮） |
| `result-2` | `string` | `HyperFrames 代码动画工具` | 第二行推荐结果 |
| `result-3` | `string` | `一键导出 1080p MP4` | 第三行推荐结果 |
| `color-accent` | `color` | `#2563EB` | 光标波纹与选中行强调色 |

## 使用方式

```bash
# 预览
npx hyperframes preview

# 自定义参数导出 1080p MP4
npx hyperframes render --variables '{"query-text":"高效剪辑插件推荐","result-1":"UI2V 模板库","color-accent":"#2563EB"}'
```
