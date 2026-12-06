# 创作者十万粉丝里程碑名片 (`social-follower-milestone`)

黑曜石香槟金箔风格创作者里程碑名片模板（`1920×1080`, `30fps`, `5.5s`）。哑光拉丝黑曜石画布 `#111318` 搭配香槟金 `#E5C07B` 建筑细线画框、创作者蓝V认证铭牌、`190px` 纪念级等宽里程表数字滚动（`99,840 → 100,000`），并于 `2.8s` 压印金箔丝带铭文后优雅定格。

## 可编辑参数 (`data-composition-variables`)

| 参数 ID | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `creator-name` | `string` | `林妙视觉实验室` | 创作者主名称 |
| `handle` | `string` | `@linmiao_studio` | 创作者账号 Handle |
| `start-num` | `number` | `99840` | 里程表起始数字 |
| `end-num` | `number` | `100000` | 里程表目标数字 |
| `badge-text` | `string` | `100K MILESTONE · 感谢陪伴` | 底部金箔丝带铭文 |

## 使用方式

```bash
# 预览
npx hyperframes preview

# 自定义参数导出 1080p MP4
npx hyperframes render --variables '{"creator-name":"你的频道名","handle":"@your_handle","start-num":99840,"end-num":100000,"badge-text":"100K MILESTONE · 感谢陪伴"}'
```
