# 竖屏硬核数据冲击 (`vert-stat-shock-impact`)

9:16 竖屏金融专刊风格（Bloomberg / FT Data Monograph）大数字滚屏冲击模板（`1080×1920`, `30fps`, `5.0s`）。深海黑曜石底色配电光青柠遥测刻度尺、220px 等宽数字滚动计数、粗体中文标题与双列微指标卡，严格预留抖音/小红书/Reels 竖屏上下安全区。

## 可编辑参数 (`data-composition-variables`)

| 参数 ID | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `kicker` | `string` | `DATA IMPACT // 硬核数据` | 顶部遥测标签文案 |
| `big-num` | `number` | `100` | 滚屏目标大数字（自动格式化） |
| `unit` | `string` | `+` | 数字右侧后缀符号 |
| `headline` | `string` | `套开源电影级动效` | 中央主标题文案 |
| `kpi-1` | `string` | `0 门槛改字` | 左侧微指标卡文案 |
| `kpi-2` | `string` | `100% 可商用` | 右侧微指标卡文案 |
| `color-accent` | `color` | `#A3E635` | 刻度尺、进度条与点缀强调色 |

## 使用方式

```bash
# 本地预览
npx hyperframes preview

# 自定义参数导出 9:16 竖屏 MP4
npx hyperframes render --variables '{"big-num":300,"unit":"+","headline":"套爆款竖屏动效模板","kpi-1":"打开即用","kpi-2":"全平台适配"}'
```
