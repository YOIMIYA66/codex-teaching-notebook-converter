# Teaching Notebook Converter

**Codex Skill：将已有、可运行的工程化 Jupyter Notebook 转换为结构清晰、图文并茂的教学版副本，同时尽量保持原始执行路径不变。**

[![Codex Skill](https://img.shields.io/badge/Codex-Skill-1f232b?style=flat-square)](SKILL.md)
[![Python · Jupyter](https://img.shields.io/badge/Target-Jupyter%20Notebook%20(.ipynb)-3b82f6?style=flat-square)](#转换前-vs-转换后)
[![Modes: quick · standard · full](https://img.shields.io/badge/Modes-quick%20%C2%B7%20standard%20%C2%B7%20full-059669?style=flat-square)](#转换模式)

> 本 `README.md` 仅作人工导航，不定义运行时规则；触发条件与完整执行约束以 [`SKILL.md`](SKILL.md) 及按需加载的 `references/` 为准。

---

## 快速安装与调用

将本仓库克隆至 Codex Skills 目录：

```powershell
git clone https://github.com/YOIMIYA66/codex-teaching-notebook-converter.git "$env:USERPROFILE\.codex\skills\teaching-notebook-converter"
```

在 Codex 中直接调用（按需指定模式或是否启用技术选型研究）：

```text
# 最小合适模式（默认保留原始执行路径）
使用 teaching-notebook-converter，把这个已有 notebook 做成教学版；保留执行逻辑，先选择最小合适模式。

# 显式启用技术选型研究（带一手资料溯源）
把 xxx.ipynb 转成教学版，并解释主要框架为什么这样选、有哪些替代方案以及当前版本兼容性；技术结论请给当前来源。

# 显式指定课程展示深度
使用 full 模式把 xxx.ipynb 做成课程展示版，保留原始执行路径。
```

---

## 转换前 vs 转换后

| 维度 | 原始工程 Notebook | 教学版副本（转换后） |
| :--- | :--- | :--- |
| **执行路径** | 可运行代码单元，但缺少分阶段导读 | **默认创建副本并保留原始执行路径**；功能性代码改动需用户显式授权 |
| **结构与导航** | 顺序堆叠的代码块与零散注释 | 分阶段教学叙事、结构化导航、关键步骤原理解释 |
| **视觉表达** | 纯代码/纯文字，流程与依赖难一眼看清 | 仅在流程/层级/依赖/对比受益处按需配图；精确指标、命令与路径保留为可搜索文本与表格 |
| **技术选型依据** | 缺少框架取舍与版本兼容性背景 | 仅当用户要求解释选型/取舍时激活 research gate，附可追溯 claim/source 映射 |
| **安全与校验** | 易无意执行高代价训练或泄露路径/密钥 | 默认静态验证，不自动运行昂贵/不可信/需凭据的 Notebook；绝不向生图工具发送 secrets 或绝对路径 |

---

## 转换模式

Skill 先检查源 Notebook 与用户目标，在技术研究和图片规划之前选定最小满足模式：

| 模式 | 典型目标 | 视觉规模 |
| :--- | :--- | ---: |
| `quick` | 局部教学整理、导航与概念解释 | `0–2` 张 purposeful visuals |
| `standard` | 多阶段教学叙事与关键结构图示 | `3–5` 张 purposeful visuals |
| `full` | 课程 / Showcase 级完整教学成品 | `6–9` 张 purposeful visuals |

> 仅针对**已存在 `.ipynb`** 的教学化重构任务；普通调试、数据分析或从零创建 Notebook 不会触发该 Skill。

---

## 权威入口与辅助脚本

| 文件 | 职责与加载时机 |
| :--- | :--- |
| [`SKILL.md`](SKILL.md) | 触发边界、模式选择、research gate 与高层完成条件（权威入口） |
| [`references/workflow.md`](references/workflow.md) | `quick` / `standard` / `full` 流程、条件产物与验证分支 |
| [`references/technology-research.md`](references/technology-research.md) | 仅在 research gate 激活时按需加载 |
| [`references/content-routing.md`](references/content-routing.md) · [`references/visual-policy.md`](references/visual-policy.md) | 仅在规划或生成视觉内容时按需加载 |
| [`references/validation-rubric.md`](references/validation-rubric.md) | 对应路径的最终验证标准 |
| [`scripts/inspect_notebook.py`](scripts/inspect_notebook.py) | 只读结构检查脚本 |
| [`scripts/validate_notebook.py`](scripts/validate_notebook.py) | Research-backed full-delivery 验证器（未激活 research 时切勿伪造输入） |

<details>
<summary><strong>展开查看辅助脚本命令、条件产物清单与测试</strong></summary>

### 只读检查与测试
```powershell
python .\scripts\inspect_notebook.py .\source.ipynb --output .\artifacts\notebook_inspection.json
python -m unittest discover -s tests -v
```

### 条件式产物（按模式按需生成，不造空文件）
```text
artifacts/
├── notebook_inspection.json
├── teaching_manifest.json
├── teaching_imagegen_prompts.json
├── teaching_research_sources.json
├── teaching_validation.json
└── teaching_assets/
```

</details>
