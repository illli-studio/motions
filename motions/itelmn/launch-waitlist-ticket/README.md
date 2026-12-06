# 实体登机牌风内测邀请票 (`launch-waitlist-ticket`)

实体印刷登机牌风内测邀请票动效模板（`1920×1080`, `30fps`, `5.5s`）。深森林绿桌面 `#142620` 承托高克重奶油卡纸 `#FBF8F1` 邀请票，带半圆形撕票缺口、虚线撕票线、逐条竖向绘制的 SVG 条形码，以及 `2.6s` 处强冲击落印的朱红橡胶印章 `ADMITTED · 内测通行`。

## 可编辑参数 (`data-composition-variables`)

| 参数 ID | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `event-name` | `string` | `HYPERFRAMES · PRIVATE BETA 2026` | 票头活动/发行名称 |
| `pass-title` | `string` | `内测抢先体验邀请函` | 邀请票主标题 |
| `ticket-no` | `string` | `#0042` | 座位与邀请编号（主票与副券同步更新） |
| `stamp-text` | `string` | `ADMITTED · 内测通行` | 朱红橡胶印章文案 |
| `color-desk` | `color` | `#142620` | 森林绿桌面背景色 |

## 使用方式

```bash
# 预览
npx hyperframes preview

# 自定义参数导出 1080p MP4
npx hyperframes render --variables '{"event-name":"ACME OS · ALPHA 2026","pass-title":"创始内测席位邀请","ticket-no":"#0108","stamp-text":"APPROVED · 已核验"}'
```
