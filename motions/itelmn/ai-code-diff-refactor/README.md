# 优雅代码 Diff 重构对比 (`ai-code-diff-refactor`)

GitHub Dark Editorial × Mono 美学的代码 Diff 重构对比动效模板（`1920×1080`, `30fps`, `5.5s`）。哑光黑曜石底色（`#12141A`）搭配极细双栏分割线与等宽行号槽：左侧以克制绯红（`#F43F5E`）呈现冗余旧代码并在 `1.1–1.7s` 依次划过锐利删除线；右侧在 `1.8–3.1s` 以翡翠绿（`#10B981`）洁净擦入 AI 重构后的精简声明式代码；`3.3s` 锁定翡翠绿结果印章（`-85% 代码量 · 零报错`），`3.6–5.5s` 稳定定格。

## 可编辑参数 (`data-composition-variables`)

| 参数 ID | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `filename` | `string` | `refactor.ts · -42 +6` | 顶部文件名与变更统计 |
| `summary-badge` | `string` | `-85% 代码量 · 零报错` | 右下角重构结果印章文案 |
| `old-label` | `string` | `重构前 · 冗余嵌套` | 左侧旧代码栏标题 |
| `new-label` | `string` | `重构后 · AI 精简` | 右侧新代码栏标题 |
| `color-add` | `color` | `#10B981` | 新增代码与印章翡翠强调色 |

## 使用方式

```bash
# 预览
npx hyperframes preview

# 自定义参数导出 1080p MP4
npx hyperframes render --variables '{"filename":"pipeline.ts · -38 +5","summary-badge":"-87% 代码量 · 零报错","old-label":"重构前 · 命令式循环","new-label":"重构后 · 函数式管道","color-add":"#10B981"}'
```
