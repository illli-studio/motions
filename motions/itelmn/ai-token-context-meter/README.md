# 博朗风大模型上下文吞吐仪 (`ai-token-context-meter`)

Dieter Rams 精密科学仪器美学的大模型上下文吞吐仪动效模板（`1920×1080`, `30fps`, `5.5s`）。暖白博朗机身底色（`#EFECE5`）搭配阳极氧化黑顶栏（`#1A1B1E`）与 64 格高精度游标刻度尺；`0.4–2.8s` 四色上下文内存块（`SYSTEM` 炭黑 / `DOCS` 钴蓝 `#1D4ED8` / `CODE` 赤陶 `#C2410C` / `OUTPUT` 翡翠 `#059669`）从左向右依次填满刻度槽，同步驱动巨型等宽数字 `0 → 128K TOKENS`、`94 TOK/S` 吞吐速率与模拟表盘指针；`3.0–3.5s` 锁定底部四栏内存规格 breakdown，`3.6–5.5s` 稳定定格。

## 可编辑参数 (`data-composition-variables`)

| 参数 ID | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `title` | `string` | `LLM CONTEXT METER · 128K` | 顶部仪表盘标题 |
| `max-tokens` | `string` | `128K` | 最大上下文容量目标值 |
| `speed-val` | `string` | `94 TOK/S` | 实时吞吐速率目标值 |
| `seg-1` | `string` | `SYSTEM 18K` | 第 1 段系统指令标签 |
| `seg-2` | `string` | `DOCS 44K` | 第 2 段检索文档标签 |
| `seg-3` | `string` | `CODE 41K` | 第 3 段代码仓库标签 |
| `seg-4` | `string` | `OUTPUT 21K` | 第 4 段输出解码标签 |

## 使用方式

```bash
# 预览
npx hyperframes preview

# 自定义参数导出 1080p MP4
npx hyperframes render --variables '{"title":"CLAUDE CONTEXT METER · 200K","max-tokens":"200K","speed-val":"118 TOK/S","seg-1":"SYSTEM 24K","seg-2":"DOCS 68K","seg-3":"CODE 72K","seg-4":"OUTPUT 32K"}'
```
