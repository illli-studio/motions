# 纽约时报风版本更新日志 (`launch-changelog-broadsheet`)

致敬经典大报排版美学的版本更新日志模板（`1920×1080`, `30fps`, `5.5s`）。温润新闻纸底色 `#F6F3EB` 与冷峻黑墨 `#141413` 形成高对比度印刷质感，顶部 `3px / 1px` 双报头线横向绘制展开，左侧 `168px` 巨幅版本号向上擦拭登场，右侧三条更新日志依次落位并搭配陶土红 `NEW`、森林绿 `FAST`、石板灰 `FIX` 印章标签弹出。

## 可编辑参数 (`data-composition-variables`)

| 参数 ID | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `version` | `string` | `v2.4.0` | 左侧巨幅主版本号 |
| `release-date` | `string` | `2026.12` | 发行日期（同步显示于报头与左侧） |
| `headline` | `string` | `Faster cold builds, zero-config edge routing, and deterministic frame rendering.` | 左侧版本摘要导语 |
| `item-1` | `string` | `Zero-config edge routing with automatic regional failover` | 第 1 条更新日志（NEW） |
| `item-2` | `string` | `Incremental bundler cuts cold-start latency by 64%` | 第 2 条更新日志（FAST） |
| `item-3` | `string` | `Eliminated frame drift on variable-rate timeline seeks` | 第 3 条更新日志（FIX） |

## 使用方式

```bash
# 预览
npx hyperframes preview

# 自定义参数导出 1080p MP4
npx hyperframes render --variables '{"version":"v3.0.0","release-date":"2026.12","item-1":"Native WebGPU renderer with 4x throughput"}'
```
