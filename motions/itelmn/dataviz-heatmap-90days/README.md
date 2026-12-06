# 90 天热力打卡矩阵海报 (`dataviz-heatmap-90days`)

植物极简主义数据海报风格的 90 天热力打卡矩阵动效模板（`1920×1080`, `30fps`, `6.0s`）。暖骨白 `#FAF9F6` 全出血海报构图、深炭墨 `#18181B` 排版、五阶祖母绿热力色带（`#E4E4E7 → #14532D`），15×6 矩阵从左上向右下对角线级联点亮，峰值深绿格弹性跃出，并与右上角连续天数及提交数大数字实时联动。

## 可编辑参数 (`data-composition-variables`)

| 参数 ID | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `title` | `string` | `90 天持续进化` | 左上角主标题 |
| `subtitle` | `string` | `每一格，都是一次真实提交` | 左上角副标题 |
| `streak-days` | `number` | `90` | 右上角连续打卡天数 |
| `total-count` | `number` | `428` | 右上角累计提交/打卡次数 |
| `unit-label` | `string` | `COMMITS` | 累计次数单位标签 |

## 使用方式

```bash
# 预览
npx hyperframes preview

# 自定义参数导出 1080p MP4
npx hyperframes render --variables '{"title":"90 天代码修行","streak-days":90,"total-count":612,"unit-label":"COMMITS"}'
```
