# 开源仓库星标里程碑碑牌 (`launch-github-star-monolith`)

Linear × 瑞士精密钢板美学的 GitHub 开源仓库星标里程碑动效模板（`1920×1080`, `30fps`, `5.5s`）。深邃拉丝黑曜石底面（`#111216`）叠加细钢丝建筑网格与坐标准星，左侧 10 切面精密黄铜星徽旋转绘制并依次点亮切面，右侧 `190px` 等宽巨型数字从 `0` 滚动至目标星标数，随后 `★ STARRED` 黄铜印章精准落印，底部三栏钢线规格栏利落展开并定格。

## 可编辑参数 (`data-composition-variables`)

| 参数 ID | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `repo-name` | `string` | `heygen/hyperframes` | 顶部仓库路径标识 |
| `star-count` | `number` | `1280` | 目标星标数量（自动千分位格式化并滚动计数） |
| `forks-label` | `string` | `FORKS 142` | 底部左栏规格文案 |
| `commits-label` | `string` | `COMMITS 318` | 底部中栏规格文案 |
| `license-label` | `string` | `MIT LICENSE` | 底部右栏规格文案 |
| `color-brass` | `color` | `#EAB308` | 暖拉丝黄铜强调色 |

## 使用方式

```bash
# 预览
npx hyperframes preview

# 自定义参数导出 1080p MP4
npx hyperframes render --variables '{"repo-name":"acme/open-engine","star-count":10000,"forks-label":"FORKS 892","commits-label":"COMMITS 1,420","license-label":"APACHE 2.0","color-brass":"#EAB308"}'
```
