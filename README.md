# 数字双胞、异质效应与方法比较

**工作标题，尚未锁定。** 本仓库用于一篇面向 *Marketing Science* 的论文草稿与分析代码。仓库的 GitHub 名称仍是建立方案 A 时的 `construct-prior-adaptive-experiments`；当前内容已改为方案 B。如需在 GitHub 上改名，可以以后再改，不必另建仓库。

这项研究只用公开数据，不再招募新被试，也不新调用大模型。数据是 Toubia 等人（2025）发布的 [Twin-2K-500](https://huggingface.co/datasets/LLM-Digital-Twin/Twin-2K-500)（CC BY 4.0）。官方发布里已经带有数字双胞预测。

主线是把数字双胞的评价，从题目准确率和平均处理效应的打勾，推进到调节效应和个体处理效应；并在同一套人类数据上比较 OLS、lasso、双重机器学习和默认因果森林，说明现成因果森林何时过平滑。40 个产品的随机价格任务上，混合 logit 与机器学习的比较作为配套证据。我们不先发明新估计器。

## 怎么读

| 路径 | 内容 |
| --- | --- |
| [docs/manuscript.md](docs/manuscript.md) | 完整英文工作草稿（摘要、引言、研究设置、研究一、研究二、定价配套、讨论），题目未锁定 |
| [docs/paper-outline.md](docs/paper-outline.md) | 已定主线的论文提纲（中文） |
| [data/README.md](data/README.md) | 如何获取 Twin-2K-500，以及必须引用的来源 |
| `src/` | 分析脚本稍后放入；原始数据不放在本仓库 |
| `logs/` | 本地运行日志，git 忽略 |

## 数据

原始数据不在本仓库。请看 [data/README.md](data/README.md)。请引用：

Toubia, O., Gui, G. Z., Peng, T., Merlau, D. J., Li, A., and Chen, H. (2025). Database Report: Twin-2K-500: A Data Set for Building Digital Twins of over 2,000 People Based on Their Answers to over 500 Questions. *Marketing Science* 44(6): 1446–1455. https://doi.org/10.1287/mksc.2025.0262
