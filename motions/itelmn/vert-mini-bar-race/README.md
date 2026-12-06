# 竖屏效率耗时对比柱状图 (`vert-mini-bar-race`)

瑞士编辑风 9:16 竖屏横向柱状对比图表模板（`1080×1920`, `30fps`, `5.5s`）。暖白纸感画布搭配深墨字体与钴蓝主角高亮条，内置实时等宽数字递增动画与竖屏安全区留白，适用于抖音、小红书与视频号的效率对比和工具测评。

## 可编辑参数 (`data-composition-variables`)

| 参数 ID | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `title` | `string` | `视频制作耗时对比` | 顶部主标题 |
| `row-1` | `string` | `纯手搓 AE · 240 分钟` | 第 1 行对比项 |
| `row-2` | `string` | `传统套版剪辑 · 60 分钟` | 第 2 行对比项 |
| `row-3` | `string` | `在线网页工具 · 25 分钟` | 第 3 行对比项 |
| `row-4` | `string` | `代码动效模板 · 3 分钟` | 第 4 行主角高亮项 |
| `badge-text` | `string` | `80× 提速 · 开源免费` | 底部总结徽章文案 |
| `color-accent` | `color` | `#1D4ED8` | 主角高亮与徽章强调色 |

## 使用方式

```bash
# 预览
npx hyperframes preview

# 自定义参数导出 9:16 竖屏 MP4
npx hyperframes render --variables '{"title":"剪辑流程耗时对比","badge-text":"80× 提速 · 开源免费","color-accent":"#1D4ED8"}'
```
