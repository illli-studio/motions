# 赛道级性能测速对比仪表 (`launch-speed-benchmark`)

致敬保时捷赛车工程遥测（Porsche Motorsport Telemetry）风格的性能测速对比模板（`1920×1080`, `30fps`, `5.5s`）。哑光碳纤维底色（`#121315`）、右侧黑白方格终点线与底部建筑刻度标尺，发车灯熄灭起跑闸门落下后，上方赛车黄（`#FACC15`）新引擎赛道在 `0.65s` 内极速冲线并盖章 `✓ DONE 14ms`，下方哑光钢灰（`#52525B`）传统渲染赛道缓慢爬行至 `3.2s`，并在 `1.8s` 处重磅砸入斜切赛车黄巨型徽章 `30× FASTER`。

## 可编辑参数 (`data-composition-variables`)

| 参数 ID | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `title` | `string` | `RENDER ENGINE BENCHMARK` | 顶部遥测主标题 |
| `fast-label` | `string` | `新引擎` | 上方高速赛道标签 |
| `fast-time` | `string` | `14ms` | 高速赛道耗时（同步驱动计数器与冲线章） |
| `slow-label` | `string` | `传统渲染` | 下方传统赛道标签 |
| `slow-time` | `string` | `420ms` | 传统赛道耗时（同步驱动主秒表与计数器） |
| `multiplier` | `string` | `30× FASTER` | 斜切巨型性能倍率徽章文案 |
| `color-yellow` | `color` | `#FACC15` | 赛车黄赛道与徽章主色 |

## 使用方式

```bash
# 预览
npx hyperframes preview

# 自定义参数导出 1080p MP4
npx hyperframes render --variables '{"title":"RENDER ENGINE BENCHMARK","fast-label":"新引擎","fast-time":"14ms","slow-label":"传统渲染","slow-time":"420ms","multiplier":"30× FASTER","color-yellow":"#FACC15"}'
```
