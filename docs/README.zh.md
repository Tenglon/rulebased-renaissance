# 规则检索器的文艺复兴

查询级规则、冻结判官与带引用报告生成，用于事件级视频检索。

（英文版：[README.md](../README.md) ｜ 项目页：https://tenglon.github.io/rulebased-renaissance/ ）

## 做什么

每条查询，一个大模型只看查询文本，写一份短规则手册——提升 / 降级 / 撤回三类。冻结判官把每条规则执行成一次 yes/no 判断，作用在已有排序的 top-50 上。判决合并成提升区 / 保持区 / 降级区，第 51 名以后原样不动。

## 三类规则

| 类别 | 规则 |
|---|---|
| 提升 | 事件身份与所求事实同时被证实；同一固定机位 ∧ 更晚的事件阶段 |
| 降级 | 字幕指向另一个 facet；偏新闻回顾 ∧ 编辑主导 ∧ 无直接画面 |
| 撤回（护栏） | 换一种问法复核，不一致就撤回；画面类判决需两个独立判官一致；遮挡用纯几何判定，不用大模型；提升与降级相撞则回到中性 |

## 结果

nDCG@10，222 条查询，MultiVENT 2.0 raw（143,288 个视频块）。

| 系统 | nDCG@10 |
|---|---|
| 稠密检索基线 | 0.3465 |
| + 视觉重排 | 0.3911 |
| 31B 视觉语言重排器 | 0.4272 |
| + 规则手册 | 0.4367 |
| LSR + neural reranker | 0.4855 |
| rule chain + LSR/neural ranking（RRF, k=1） | 0.5171 |
| Alex claims + Clare 摘要 | 0.5322 |
| 两者都替换成 Kimi captions + claims | 0.5436 |
| rules off + all claims（TL31B 候选池） | 0.548339 |
| all claims + 三路候选并集 | 0.5735 |

规则是在 31 条查询的小规模试验上调好的，之后冻结，原封不动用到 222 条查询上。

三组 evidence ablation 使用同一份三路候选并集。只用 Kimi 比 Alex/Clare 高 0.0114，所有 evidence 都保留则高 0.0413。去掉跨系统候选并集后，rules-off + all-claims run 为 0.548339。

## 下游 RAG

同一套检索结果也用于带引用报告生成。citation-first 的最佳结果为 **0.373 CiteF1**；Oracle Retriever 的最佳结果为 0.334，此前 non-oracle 纪录为 0.174，Specificity 为 0.99。

检索器一次返回 top-k。生成模型分别从每个视频块提取带引用的原子事实；随后按检索顺序排列、去重，并保留来源引用。这里没有第二次 report rewrite。

[查看 RAG 结果 PDF](../assets/rag-results.pdf)。

两个值得记的点：

- 规则链和那支队伍的神经重排器，top-10 只重合 3.3 个文档。一行 RRF 就同时超过两者。常用的默认 k=60 反而更差（0.4621），k=1 才有效，且是留一法选出来的，不是在测试集上挑的。
- 规则冻结迁移之后仍然有效，说明它学到的不是某批查询的偏好。

## 现状

代码还没上来，流水线在整理。会放的：规则生成的 prompt、判官执行脚本、合并/应用那一步、评测脚本。目前以海报为准（[poster.pdf](../poster.pdf)）。

## 引用

Teng Long. *The Renaissance of the Rule-Based Retriever: What Explicit Rules Still Add to a 31B Neural Reranker*. SCALE 2026 workshop poster.

MIT 许可证。
