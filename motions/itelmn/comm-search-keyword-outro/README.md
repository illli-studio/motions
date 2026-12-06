# 搜索关键词引导片尾 (`comm-search-keyword-outro`)

暖石纹编辑风搜索关键词引导片尾模板（`1920×1080`, `30fps`, `5.5s`）。默认文案零外链、100% 平台合规，包含建筑感搜索框描边入场、确定性逐字打字、朱红按钮按压脉冲与评论区引导条揭示。

## 可编辑参数 (`data-composition-variables`)

| 参数 ID | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `kicker` | `string` | `GET THE SOURCE // 免费获取方式` | 顶部引导标签 |
| `search-keyword` | `string` | `开源动效模板100套` | 搜索框逐字输入关键词 |
| `action-tip` | `string` | `评论区留言「模板」 · 免费获取全部源码` | 底部行动引导文案 |
| `color-accent` | `color` | `#E11D48` | 朱红强调色 |

## 使用方式

```bash
# 预览
npx hyperframes preview

# 自定义参数导出 1080p MP4
npx hyperframes render --variables '{"search-keyword":"开源动效模板100套","action-tip":"评论区留言「模板」 · 免费获取全部源码","color-accent":"#E11D48"}'
```
