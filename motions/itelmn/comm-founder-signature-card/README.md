# 主理人手写签名致谢卡 (`comm-founder-signature-card`)

典藏棉纸凸版印刷风主理人致谢片尾模板（`1920×1080`, `30fps`, `5.5s`）。暖象牙棉纸底色搭配炭黑墨色与森林绿点缀，呈现克制沉静的结语排版、实时逐笔绘制的 SVG 手写签名路径与典藏年份印章。

## 可编辑参数 (`data-composition-variables`)

| 参数 ID | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `thanks-line` | `string` | `感谢看到最后` | 主致谢标题 |
| `sub-message` | `string` | `愿这 100 套开源模板，帮你省下 100 小时剪辑时间` | 副致谢寄语 |
| `founder-title` | `string` | `INDEPENDENT CREATOR // 主理人致谢` | 顶部主理人抬头 |
| `date-stamp` | `string` | `2026 EDITION` | 典藏年份印章 |
| `color-accent` | `color` | `#14532D` | 森林绿强调色 |

## 使用方式

```bash
# 预览
npx hyperframes preview

# 自定义参数导出 1080p MP4
npx hyperframes render --variables '{"thanks-line":"感谢看到最后","sub-message":"愿这 100 套开源模板，帮你省下 100 小时剪辑时间","date-stamp":"2026 EDITION","color-accent":"#14532D"}'
```
