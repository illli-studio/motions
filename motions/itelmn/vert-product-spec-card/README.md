# 竖屏工业风产品参数卡 (`vert-product-spec-card`)

Braun / Teenage Engineering 工业规格表风格 9:16 竖屏产品参数卡模板（`1080×1920`, `30fps`, `5.5s`）。哑光灰泥画布配 `2px` 建筑黑框与信号橙索引标签，包含主标题、2×2 结构化参数矩阵与底部推荐印章，严格遵循竖屏安全区（顶部 `160px` / 底部 `240px`）。

## 可编辑参数 (`data-composition-variables`)

| 参数 ID | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `category` | `string` | `TOOL SPEC // 效率工具参数` | 顶部信号橙分类标签 |
| `product-name` | `string` | `UI2V 开源动效包` | 主产品名称 |
| `spec-1` | `string` | `100 套原创模板` | 参数矩阵 01（数量） |
| `spec-2` | `string` | `1080P · 30FPS` | 参数矩阵 02（画质） |
| `spec-3` | `string` | `可视化一键改字` | 参数矩阵 03（编辑） |
| `spec-4` | `string` | `开源免费可商用` | 参数矩阵 04（授权） |
| `verdict` | `string` | `RECOMMENDED · 创作者必备` | 底部推荐印章文案 |
| `color-accent` | `color` | `#EA580C` | 信号橙强调色与索引标签色 |

## 使用方式

```bash
# 预览
npx hyperframes preview

# 自定义参数导出 9:16 竖屏 MP4
npx hyperframes render --variables '{"product-name":"便携录音笔 M1","spec-1":"48 小时超长续航","spec-2":"32-bit 浮点内录","verdict":"RECOMMENDED · 强烈推荐"}'
```
