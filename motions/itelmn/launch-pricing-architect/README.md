# 极简建筑风三档定价揭示 (`launch-pricing-architect`)

Stripe Press × 建筑工程图纸风格的三档产品定价揭示模板（`1920×1080`, `30fps`, `5.5s`）。暖粉笔纸底色（`#F5F4F0`）与 `2px` 锐利墨黑（`#141413`）结构线框勾勒三栏建筑式方案卡片；中央推荐栏采用反白哑光黑单块体设计，搭配信号橙（`#E85D04`）`最受欢迎` 徽章，在入场锁定时物理抬升（`y: -20`），同步驱动价格数字滚动与 SVG 特性勾选动画。

## 可编辑参数 (`data-composition-variables`)

| 参数 ID | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `headline` | `string` | `极简透明，按需扩展` | 顶部建筑规格主标题 |
| `tier1-name` | `string` | `免费开源` | 左栏方案名称 |
| `tier1-price` | `string` | `¥0` | 左栏方案价格（自动解析货币符号与数值滚动） |
| `tier2-name` | `string` | `专业工作室` | 中央推荐栏方案名称 |
| `tier2-price` | `string` | `¥99` | 中央推荐栏价格 |
| `tier3-name` | `string` | `企业定制` | 右栏方案名称 |
| `tier3-price` | `string` | `¥499` | 右栏方案价格 |
| `color-accent` | `color` | `#E85D04` | 信号橙强调色 |

## 使用方式

```bash
# 预览
npx hyperframes preview

# 自定义参数导出 1080p MP4
npx hyperframes render --variables '{"headline":"清晰透明的团队定价","tier1-name":"社区版","tier1-price":"¥0","tier2-name":"专业版","tier2-price":"¥129","tier3-name":"企业版","tier3-price":"¥699","color-accent":"#E85D04"}'
```
