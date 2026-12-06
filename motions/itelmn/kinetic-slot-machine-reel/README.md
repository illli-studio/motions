# 博朗机械滚轮词机 (`kinetic-slot-machine-reel`)

Braun / Solari 机械滚轮风格的动力学排版模板（`1920×1080`, `30fps`, `5.0s`）。暖奶油色机身配深石墨内嵌视窗、拉丝水平分割线与琥珀/翡翠锁定 LED 指示灯。静态前缀配三组垂直遮罩滚轮在 `0.3s–2.6s` 错峰高速滚动，并以 `back.out(1.6)` 机械棘轮阻尼精准落锁，最后 `3.0s–5.0s` 稳定定格。

## 可编辑参数 (`data-composition-variables`)

| 参数 ID | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `prefix` | `string` | `把你的` | 滚轮组上方静态引导前缀 |
| `target-1` | `string` | `灵感` | 一号滚轮最终落锁词 |
| `target-2` | `string` | `铸成` | 二号滚轮最终落锁词 |
| `target-3` | `string` | `电影动效` | 三号滚轮最终落锁词 |
| `color-accent` | `color` | `#D97706` | 琥珀锁定指示灯与进度条强调色 |

## 使用方式

```bash
# 预览
npx hyperframes preview

# 自定义目标词导出 1080p MP4
npx hyperframes render --variables '{"prefix":"把你的","target-1":"灵感","target-2":"铸成","target-3":"电影动效","color-accent":"#D97706"}'
```
