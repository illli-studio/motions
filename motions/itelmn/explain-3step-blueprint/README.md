# 普鲁士蓝图 1-2-3 流程拆解 (`explain-3step-blueprint`)

普鲁士蓝晒建筑制图风格的 3 步流程拆解动效模板（`1920×1080`, `30fps`, `6.0s`）。深蓝底色搭配 `1.5px` 粉笔白制图网格、建筑图签（`DWG NO. 03 · PROCESS`）、制图黄（`#FDE047`）标尺强调与 SVG 路径描边圆环节点，适用于技术架构讲解、产品工作流展示与方法论三步拆解。

## 可编辑参数 (`data-composition-variables`)

| 参数 ID | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `title` | `string` | `三步完成标准化流程拆解` | 顶部蓝图主标题 |
| `step-1` | `string` | `01 拆解需求` | 第一步节点文案 |
| `step-2` | `string` | `02 组装模块` | 第二步节点文案 |
| `step-3` | `string` | `03 一键渲染` | 第三步节点文案 |
| `color-blueprint` | `color` | `#0D2B52` | 普鲁士蓝图背景色 |

## 使用方式

```bash
# 预览
npx hyperframes preview

# 自定义参数导出 1080p MP4
npx hyperframes render --variables '{"title":"AI 视频生产三步曲","step-1":"01 拆解需求","step-2":"02 组装模块","step-3":"03 一键渲染","color-blueprint":"#0D2B52"}'
```
