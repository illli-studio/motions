# 示波器双曲线趋势对决 (`dataviz-oscilloscope-compare`)

Teenage Engineering × Vintage Tektronix 硬件示波器风格双曲线趋势对决模板（`1920×1080`, `30fps`, `6.0s`）。深荧光黑绿底盘搭配 1px 祖母绿校准刻度网格、琥珀与电光青双向量曲线、同步扫描测距游标及峰值增益锁定卡片。

## 可编辑参数 (`data-composition-variables`)

| 参数 ID | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `title` | `string` | `双引擎实时性能趋势对比` | 顶部主标题 |
| `series-a` | `string` | `方案 A · 传统方案` | 曲线 A（CH1）图例与底部读数名称 |
| `series-b` | `string` | `方案 B · 新引擎` | 曲线 B（CH2）图例与底部读数名称 |
| `delta-badge` | `string` | `+218%` | 峰值增益锁定徽章文案 |
| `color-a` | `color` | `#F59E0B` | 曲线 A（CH1）主题色 |
| `color-b` | `color` | `#38BDF8` | 曲线 B（CH2）主题色 |

## 使用方式

```bash
# 预览
npx hyperframes preview

# 自定义参数导出 1080p MP4
npx hyperframes render --variables '{"title":"推理引擎吞吐量对比","series-a":"v1.0 基线","series-b":"v2.0 新引擎","delta-badge":"+218%"}'
```
