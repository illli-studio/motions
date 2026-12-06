# 徕卡精钢本地隐私加密保险库 (`ai-local-privacy-vault`)

徕卡精钢工业风（Leica Steel Vault）本地隐私加密动效模板（`1920×1080`, `30fps`, `5.5s`）。哑光枪灰金属画布 `#13151A`，左侧精密三环同心 SVG 机械密码锁盘逐级旋转对齐锁定，右侧物理硬件拨动开关从 `CLOUD`（红色）果断切换至 `100% LOCAL`（翡翠绿 `#10B981`）并落下 `ZERO DATA LEAVES DEVICE` 安全印章。

## 可编辑参数 (`data-composition-variables`)

| 参数 ID | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `headline` | `string` | `LOCAL PRIVACY VAULT` | 右侧面板主标题 |
| `subline` | `string` | `端侧本地模型推理 · 物理级隐私隔离` | 副标题说明 |
| `mode-label` | `string` | `100% LOCAL` | 物理开关右侧本地模式标签 |
| `seal-text` | `string` | `ZERO DATA LEAVES DEVICE` | 底部安全锁定印章文案 |
| `color-ok` | `color` | `#10B981` | 安全锁定与翡翠绿高亮色 |

## 使用方式

```bash
# 本地预览
npx hyperframes preview

# 自定义参数导出 1080p MP4
npx hyperframes render --variables '{"headline":"ON-DEVICE AI ENCLAVE","mode-label":"100% OFFLINE","seal-text":"ZERO DATA LEAVES DEVICE"}'
```
