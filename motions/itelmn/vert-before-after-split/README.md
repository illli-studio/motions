# 竖屏上下分屏前后对比 (`vert-before-after-split`)

建筑感 9:16 竖屏上下分屏前后对比动效模板（`1080×1920`, `30fps`, `5.5s`）。上半区采用低饱和石板纸色（`#E7E5E0`）呈现 `BEFORE` 痛点，随后朱红水平分割线（`#E11D48`）横扫展开高对比黑曜石下半区（`#111214`）与 `60× FASTER` 效率印章。内置顶部 `160px` 与底部 `240px` 竖屏安全区。

## 可编辑参数 (`data-composition-variables`)

| 参数 ID | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `before-tag` | `string` | `BEFORE // 传统手搓` | 上半区对比标签 |
| `before-stat` | `string` | `3 小时` | 上半区核心耗时/数据 |
| `before-desc` | `string` | `每次改字都要重新对齐关键帧` | 上半区痛点说明文案 |
| `after-tag` | `string` | `AFTER // 代码模板` | 下半区对比标签 |
| `after-stat` | `string` | `3 分钟` | 下半区核心耗时/数据 |
| `after-desc` | `string` | `变量面板改字换色，一键高清出片` | 下半区优势说明文案 |
| `color-accent` | `color` | `#E11D48` | 朱红分割扫描线与印章强调色 |

## 使用方式

```bash
# 预览
npx hyperframes preview

# 自定义参数导出 9:16 竖屏 MP4
npx hyperframes render --variables '{"before-stat":"2 天","after-stat":"5 分钟","color-accent":"#E11D48"}'
```
