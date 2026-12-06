# 多幕 Story 进度条快切卡 (`social-story-progress-deck`)

高反差刊物感多幕 Story 进度条快切动效模板（`1920×1080`, `30fps`, `6.0s`）。四幕满幅色块（曜石黑 `#111216` → 陶土红 `#B84A27` → 深松绿 `#14332A` → 档案米白 `#F5F2EA`）配合顶部 4 段丝滑填充的 Story 进度条、92px 动能大标题与滚动章节编号（`01/04` → `04/04`），适用于短视频干货分点、社媒快节奏清单、品牌故事与观点快切。

## 可编辑参数 (`data-composition-variables`)

| 参数 ID | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `slide-1` | `string` | `第一步：先抓 3 秒黄金钩子` | 第一幕主标题（`0.0–1.5s`） |
| `slide-2` | `string` | `第二步：高反差色块定节奏` | 第二幕主标题（`1.5–3.0s`） |
| `slide-3` | `string` | `第三步：把观点压缩成金句` | 第三幕主标题（`3.0–4.5s`） |
| `slide-4` | `string` | `现在就用这套模板直接出片` | 第四幕主标题（`4.5–6.0s`） |
| `account-name` | `string` | `@editorial.studio` | 顶部 Story 账号名称 |

## 使用方式

```bash
# 预览
npx hyperframes preview

# 自定义参数导出 1080p MP4
npx hyperframes render --variables '{"slide-1":"第一步：确定核心钩子","slide-2":"第二步：用节奏抓住注意力","slide-3":"第三步：给出清晰行动指令","slide-4":"马上套用这套 Story 模板","account-name":"@your.channel"}'
```
