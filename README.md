# Teaching Notebook Converter

Codex Skill：把已有、可运行的 Jupyter Notebook 转换成更适合教学阅读和演示的副本，同时尽量保持原始执行路径不变。

README 只做人工导航，不定义运行时规则。实际触发条件与执行约束以 [`SKILL.md`](SKILL.md) 和其按需加载的 `references/` 为准。

## 适用场景

适合已经存在 `.ipynb`，并希望补充教学结构、解释、导航、可视化或演示质量的任务，例如：

- 模型训练、数据处理与科研复现实验；
- 推理、评估、导出和交付流程；
- 课程、演示或学习版 Notebook。

普通 Notebook 调试、分析、训练，以及从零创建 Notebook，不因这些行为本身触发该 Skill。

## 转换模式

Skill 会先检查来源和用户目标，再选择满足需求的最小模式：

| 模式 | 典型目标 | 视觉规模 |
| --- | --- | ---: |
| `quick` | 局部教学整理、导航、解释 | 0–2 张 purposeful visuals |
| `standard` | 多阶段教学叙事 | 3–5 张 purposeful visuals |
| `full` | 课程 / showcase 级成品 | 6–9 张 purposeful visuals |

用户明确指定的目标优先。模式选择发生在技术研究和图片规划之前。

## 核心原则

- 默认创建教学副本并保留源 Notebook；功能性代码改动需要用户明确要求。
- 技术研究不是启动 Skill 的固定前置步骤。只有需要解释技术选型、替代方案、取舍、当前版本或兼容性时，才进入 research 路径。
- 需要 research 时优先使用当前的一手资料，并保存可追溯的 claim/source 映射；不需要时不创建仪式性的 research artifact。
- 只有流程、层级、依赖、因果、比较或系统结构真正受益于视觉表达时才使用 imagegen；精确清单、指标、命令、状态和路径优先保留为可搜索文本、表格或卡片。
- 静态验证是默认路径；不可信、昂贵、破坏性、依赖凭据或特殊硬件的 Notebook 不自动执行。
- 不向图像生成工具发送 secrets、token、原始个人记录、专有源码或不必要的绝对路径。

## 权威入口

- [`SKILL.md`](SKILL.md)：触发边界、模式选择、research gate 和高层完成条件。
- [`references/workflow.md`](references/workflow.md)：quick / standard / full 的过程、产物与验证分支。
- [`references/technology-research.md`](references/technology-research.md)：仅在 research gate 激活时加载。
- [`references/content-routing.md`](references/content-routing.md) 与 [`references/visual-policy.md`](references/visual-policy.md)：仅在需要规划或生成视觉内容时加载。
- [`references/validation-rubric.md`](references/validation-rubric.md)：适用路径的最终验证规则。
- `references/visual-*` 与 `references/prompt-contract.md`：只在对应视觉能力实际需要时加载。

## 使用示例

```text
使用 teaching-notebook-converter，把这个已有 notebook 做成教学版；保留执行逻辑，先选择最小合适模式。
```

需要技术选型解释时可以显式说明：

```text
把 xxx.ipynb 转成教学版，并解释主要框架为什么这样选、有哪些替代方案以及当前版本兼容性；技术结论请给当前来源。
```

也可以显式指定深度：

```text
使用 full 模式把 xxx.ipynb 做成课程展示版，保留原始执行路径。
```

## 辅助脚本

只读检查：

```powershell
python .\scripts\inspect_notebook.py .\source.ipynb --output .\artifacts\notebook_inspection.json
```

`validate_notebook.py` 是现有 **research-backed full-delivery** 验证器；它要求 manifest、prompt pack 和 research sources。research gate 未激活时，不要伪造 research 输入来满足它，而应按 [`references/workflow.md`](references/workflow.md) 使用静态 Notebook 检查和适用的视觉检查。

## 条件式产物

不同模式不要求同一套仪式性文件。可能出现的产物包括：

```text
artifacts/
  notebook_inspection.json
  teaching_manifest.json
  teaching_imagegen_prompts.json
  teaching_research_sources.json
  teaching_validation.json
  teaching_assets/
```

是否需要 manifest、prompt pack、research sources 或视觉资产，由当前模式和实际教学目标决定；不要为了目录完整而制造空产物。

## 维护说明

`SKILL.md` 的 frontmatter 是路由入口；README 不参与 Skill 触发，也不应复制完整运行时 policy。修改研究、视觉、验证或模式规则时，只在对应权威文件中定义一次，并让 README 保持导航性质。