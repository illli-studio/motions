# 黑曜石终端命令行发布演示 (`launch-cli-forge`)

融合 Teenage Engineering 工业精密硬件与 Vercel CLI 美学的黑曜石终端发布演示模板（`1920×1080`, `30fps`, `5.5s`）。哑光黑曜石机身搭配精密倒角边框、铜橙 `#D97706` 与薄荷绿 `#34D399` ANSI 语法逐字输入、40 格分段式 SVG 进度条、3 条同步勾勒的构建成功步骤与醒目的底部就绪状态栏。

## 可编辑参数 (`data-composition-variables`)

| 参数 ID | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `command` | `string` | `npx create-app@latest --turbo` | 逐字输入的命令行指令（自动语法高亮） |
| `step-1` | `string` | `Bundled 42 modules in 180ms` | 构建完成步骤 1 文案 |
| `step-2` | `string` | `Optimized assets` | 构建完成步骤 2 文案 |
| `step-3` | `string` | `Deployed to edge` | 构建完成步骤 3 文案 |
| `status-badge` | `string` | `READY · 14ms COLD START` | 底部强调状态栏文案 |
| `color-accent` | `color` | `#34D399` | 薄荷绿主强调色 |

## 使用方式

```bash
# 预览
npx hyperframes preview

# 自定义参数导出 1080p MP4
npx hyperframes render --variables '{"command":"pnpm dlx init-edge --fast","status-badge":"LIVE · 9ms EDGE","color-accent":"#34D399"}'
```
