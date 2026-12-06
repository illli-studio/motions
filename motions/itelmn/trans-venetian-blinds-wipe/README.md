# 建筑百叶窗扫屏转场 (`trans-venetian-blinds-wipe`)

中世纪现代主义建筑百叶窗扫屏转场模板（`1920×1080`, `30fps`, `2.6s`）。12 道全高哑光黑曜石（`#131416`）建筑竖向百叶片配暖陶土红（`#C2410C`）前缘饰条，于 `0.08s–1.05s` 按建筑波浪序依次闭合密封画布，随后于 `0.95s–1.55s` 在中右侧闪现醒目等宽章节代码（`CHAPTER CUT // 07`），最后于 `1.60s–2.55s` 级联滑开完成镜头切换。

## 可编辑参数 (`data-composition-variables`)

| 参数 ID | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `wipe-label` | `string` | `CHAPTER CUT // 07` | 闭合中段中右侧闪现的章节代码标语 |
| `color-slat` | `color` | `#131416` | 百叶窗主体哑光色 |
| `color-accent` | `color` | `#C2410C` | 陶土红前缘饰条与标语竖柱强调色 |

## 使用方式

```bash
# 预览
npx hyperframes preview

# 自定义章节代码与配色导出 1080p MP4
npx hyperframes render --variables '{"wipe-label":"CHAPTER CUT // 07","color-slat":"#131416","color-accent":"#C2410C"}'
```
