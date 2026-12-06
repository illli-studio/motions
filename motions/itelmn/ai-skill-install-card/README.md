# AI Skill 一行命令多端接入卡 (`ai-skill-install-card`)

瑞士工业规格风格的 AI Skill 一行命令多端接入动效模板（`1920×1080`, `30fps`, `5.5s`）。纯净雪花石膏底色（`#F5F5F2`）搭配极简纯黑哑光命令行巨石（`#141413`）与下方 `3×2` 建筑网格，覆盖 `Claude Code`、`Cursor`、`Antigravity`、`Copilot`、`Windsurf`、`Codex` 6 大 AI 编程环境。`0.2s–1.5s` 命令确定性逐字键入；`1.7s–3.2s` 6 个节点依次触发触感弹性缩放，由中性线框瞬切为翡翠绿（`#059669`）`✓ CONNECTED` 状态徽章，`3.5s–5.5s` 稳态定格。

## 可编辑参数 (`data-composition-variables`)

| 参数 ID | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `headline` | `string` | `ONE COMMAND · SIX AI AGENTS` | 顶部规格标头主标题 |
| `install-cmd` | `string` | `npx skills add my-tool` | 黑色命令块逐字键入命令 |
| `status-text` | `string` | `CONNECTED` | 接入完成后的状态徽章文案 |
| `color-ok` | `color` | `#059669` | 成功接入与进度条翡翠绿主色 |

## 使用方式

```bash
# 预览
npx hyperframes preview

# 自定义参数导出 1080p MP4
npx hyperframes render --variables '{"headline":"ONE COMMAND · SIX AI AGENTS","install-cmd":"npx skills add my-tool","status-text":"CONNECTED","color-ok":"#059669"}'
```
