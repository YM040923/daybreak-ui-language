# Daybreak UI Language · 项目演变与接手指南

面向开发工具的浅色界面参考。仓库提供设计词汇、组件规则与可运行示例，并非服务器管理应用本体。

**接手分支**：[`main`](https://github.com/YM040923/daybreak-ui-language/tree/main) · [核对时的文件树 `7066c0de`](https://github.com/YM040923/daybreak-ui-language/tree/7066c0defa315bb7ed94479fd97161829bb03819)

## 为什么这样做

需要传递的是怎样组织高密度任务、保持层级和表达状态。示例截图能帮助判断效果，但不能单独解释为什么在另一种内容下也适用。

## 关键变化

日期按 Git 记录的 UTC 提交日排列；分支并行时，以对应提交和文件树为准。

### 2026-10-11

- **建立设计语言和示例** · [`3b011c2`](https://github.com/YM040923/daybreak-ui-language/commit/3b011c2fff4c735803860dce4fa64d46d5e8d768)  
  把视觉参考落入可读规范与演示。
- **让规则可检查** · [`0fe68e5`](https://github.com/YM040923/daybreak-ui-language/commit/0fe68e51b93e6359710773058de7a43e25f175d1)  
  补入机器可读的描述与演示检查。
- **增加实际界面对照** · [`7066c0d`](https://github.com/YM040923/daybreak-ui-language/commit/7066c0defa315bb7ed94479fd97161829bb03819)  
  加入 MaidKit Daybreak 界面参考，便于区分示例和真实产品场景。

## 从哪里读起

以下链接固定到核对时的版本。开始修改前请比较接手分支的后续变化。

- [`README.zh-CN.md`](https://github.com/YM040923/daybreak-ui-language/blob/7066c0defa315bb7ed94479fd97161829bb03819/README.zh-CN.md)
- [`DESIGN-LANGUAGE.md`](https://github.com/YM040923/daybreak-ui-language/blob/7066c0defa315bb7ed94479fd97161829bb03819/DESIGN-LANGUAGE.md)
- [`COMPOSITION.md`](https://github.com/YM040923/daybreak-ui-language/blob/7066c0defa315bb7ed94479fd97161829bb03819/COMPOSITION.md)
- [`COMPONENTS.md`](https://github.com/YM040923/daybreak-ui-language/blob/7066c0defa315bb7ed94479fd97161829bb03819/COMPONENTS.md)
- [`STATES.md`](https://github.com/YM040923/daybreak-ui-language/blob/7066c0defa315bb7ed94479fd97161829bb03819/STATES.md)
- [`ACCESSIBILITY.md`](https://github.com/YM040923/daybreak-ui-language/blob/7066c0defa315bb7ed94479fd97161829bb03819/ACCESSIBILITY.md)
- [`ATTRIBUTIONS.md`](https://github.com/YM040923/daybreak-ui-language/blob/7066c0defa315bb7ed94479fd97161829bb03819/ATTRIBUTIONS.md)

## 下一次怎样验证

选同一种任务分别看宽屏与窄屏、默认与错误状态。先验证层级、表单密度和主操作位置，再检查颜色。引用截图或图形时核对来源和适用许可。

记录整理于 2026-12-14。本页描述版本证据和建议验证方法，不代表重新构建、部署或验收。
