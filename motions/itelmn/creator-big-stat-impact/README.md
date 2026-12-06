# 震撼大数字滚屏冲击 (`creator-big-stat-impact`)

瑞士极简纯白画布大数字滚屏冲击动效模板（`1920×1080`, `30fps`, `4.5s`）。适用于自媒体开场数据爆点、里程碑展示、增长汇报与开源社区成果揭示。

## 可编辑参数 (`data-composition-variables`)

| 参数 ID | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `kicker` | `string` | `开源社区累计可复用模板` | 顶部上下文标签 |
| `target-number` | `number` | `1301` | 滚屏目标数字（自动千分位格式化） |
| `suffix` | `string` | `+` | 数字右侧弹跳后缀 |
| `footnote` | `string` | `全部免费开源 · 支持直接修改参数导出` | 底部佐证文案 |
| `color-accent` | `color` | `#4F46E5` | 主数字、进度条与点缀色 |

## 使用方式

```bash
# 预览
npx hyperframes preview

# 自定义参数导出 1080p MP4
npx hyperframes render --variables '{"kicker":"累计服务创作者","target-number":52000,"suffix":"+","color-accent":"#4F46E5"}'
```
