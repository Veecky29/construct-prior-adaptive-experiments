# 数字双胞、异质效应与方法比较

**工作标题，尚未锁定。** 本仓库用于一篇面向 *Marketing Science* 的论文草稿与分析代码。仓库的 GitHub 名称仍是建立方案 A 时的 `construct-prior-adaptive-experiments`；当前内容已改为方案 B。如需在 GitHub 上改名，可以以后再改，不必另建仓库。

这项研究只用公开数据，不再招募新被试，也不新调用大模型。数据是 Toubia 等人（2025）发布的 [Twin-2K-500](https://huggingface.co/datasets/LLM-Digital-Twin/Twin-2K-500)（CC BY 4.0）。官方发布里已经带有数字双胞预测。

主线只有一条：官方头条规格双胞若用于依赖异质性的决策，平均效应打勾是否足够。正文给出更严的评价标准和使用边界。人类侧的方法比较是这条评价所必需的参照，不是并列的一篇方法论文：线性交互面不是真值，第 4 波只说明稳定，默认因果森林会压缩同号幅度调节，现成的双重机器学习线性投影可以恢复与交互面相近的离散程度。定价比较放在附录。我们不发明新估计器。

## 怎么读

| 路径 | 内容 |
| --- | --- |
| [docs/manuscript.md](docs/manuscript.md) | 修订后的英文工作草稿。正文收成一条线：官方头条双胞的评价标准与使用边界；人类侧方法比较作为参照，不是并列的一篇方法论文。题目未锁定。 |
| [docs/appendix.md](docs/appendix.md) | 在线附录：随机价格上的混合 logit 与机器学习比较，以及局部线性森林敏感性。 |
| [docs/paper-outline.md](docs/paper-outline.md) | 论文提纲（中文），已按修订主线更新 |
| [data/README.md](data/README.md) | 如何获取 Twin-2K-500，以及必须引用的来源 |
| `src/` | 分析脚本稍后放入；原始数据不放在本仓库 |
| `logs/` | 本地运行日志，git 忽略 |

## 数据

原始数据不在本仓库。请看 [data/README.md](data/README.md)。请引用：

Toubia, O., Gui, G. Z., Peng, T., Merlau, D. J., Li, A., and Chen, H. (2025). Database Report: Twin-2K-500: A Data Set for Building Digital Twins of over 2,000 People Based on Their Answers to over 500 Questions. *Marketing Science* 44(6): 1446–1455. https://doi.org/10.1287/mksc.2025.0262
