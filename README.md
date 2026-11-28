# 平均效应不够：用 Twin-2K-500 评价大模型数字双胞在依赖异质性的营销决策中的用途

**工作标题：** Average Effects Are Not Enough: Evaluating LLM Digital Twins for Heterogeneity-Dependent Marketing Decisions。副标题：Evidence from Twin-2K-500。仍是工作标题。

本仓库用于一篇面向 *Marketing Science* 的英文论文草稿与图。仓库的 GitHub 名称仍是建立方案 A 时的 `construct-prior-adaptive-experiments`；当前内容是方案 B。如需在 GitHub 上改名，可以以后再改，不必另建仓库。

这项研究只用公开数据，不再招募新被试，也不新调用大模型。数据是 Toubia 等人（2025）发布的 [Twin-2K-500](https://huggingface.co/datasets/LLM-Digital-Twin/Twin-2K-500)（CC BY 4.0）。官方发布里已经带有数字双胞预测。正文里的双胞结果均针对数据论文的头条规格：Text Persona 加 GPT-4.1-mini、温度 0（以下简称 headline twins）。

主线只有一条：平均效应打勾，不足以评价头条规格双胞在依赖异质性的决策中的用途。贡献是一套评价标准、对现成工具的实际使用，以及一条使用边界。不是新估计器，也不是三篇论文拼在一起。人类侧方法比较是这条评价所必需的参照，不是真值，也不是并列的一篇方法论文。定价比较在附录 A；局部线性森林在附录 B，不作为替代赢家。

## 怎么读

| 路径 | 内容 |
| --- | --- |
| [docs/manuscript.md](docs/manuscript.md) | 英文工作草稿（工作标题见上） |
| [docs/appendix.md](docs/appendix.md) | 在线附录 A–H：定价、局部线性森林、文档性勘误、22 个 BH 命中与投影符号、叶子网格、信度切片说明、政策价值表，以及锚定缩尾与损失规避 |
| [docs/figures/](docs/figures/) | 正文三张图（PDF 与 300 dpi PNG）：红杉分布、森林相对 OLS 的离散程度、双胞与人类交互系数 |
| [docs/paper-outline.md](docs/paper-outline.md) | 论文提纲（中文），与现行结构一致 |
| [data/README.md](data/README.md) | 如何获取 Twin-2K-500，以及必须引用的来源 |
| `src/` | 分析脚本主要在工作目录；原始数据不放在本仓库 |

## 数据

原始数据不在本仓库。请看 [data/README.md](data/README.md)。请引用：

Toubia, O., Gui, G. Z., Peng, T., Merlau, D. J., Li, A., and Chen, H. (2025). Database Report: Twin-2K-500: A Data Set for Building Digital Twins of over 2,000 People Based on Their Answers to over 500 Questions. *Marketing Science* 44(6): 1446–1455. https://doi.org/10.1287/mksc.2025.0262
