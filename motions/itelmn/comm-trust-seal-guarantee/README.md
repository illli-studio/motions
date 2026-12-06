# 品质认证印章保障卡 (`comm-trust-seal-guarantee`)

瑞士制表级铭刻认证风格品质保障动效模板（`1920×1080`, `30fps`, `5.0s`）。暖米白画布搭配炭黑精细线框，左侧精密环形认证印章落印并微旋定格，右侧三条核心保障条款依次以 SVG 动效勾线确认，适用于品牌信任背书、售后承诺、开源协议说明与产品卖点收尾。

## 可编辑参数 (`data-composition-variables`)

| 参数 ID | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `seal-top` | `string` | `VERIFIED QUALITY` | 印章中央上方认证标识 |
| `seal-center` | `string` | `100%` | 印章中央核心大数字/短词 |
| `item-1` | `string` | `无水印 1080P 高清输出` | 第一条品质保障承诺 |
| `item-2` | `string` | `全套变量面板自由改字` | 第二条品质保障承诺 |
| `item-3` | `string` | `永久开源免费商用授权` | 第三条品质保障承诺 |
| `color-accent` | `color` | `#B45309` | 印章点缀与勾选强调色 |

## 使用方式

```bash
# 预览
npx hyperframes preview

# 自定义参数导出 1080p MP4
npx hyperframes render --variables '{"seal-top":"VERIFIED QUALITY","seal-center":"100%","item-1":"无水印 1080P 高清输出","item-2":"全套变量面板自由改字","item-3":"永久开源免费商用授权","color-accent":"#B45309"}'
```
