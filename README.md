# The Renaissance of the Rule-Based Retriever

Query-specific rules, frozen judges, and cited report generation for event-centric video retrieval.

## What it does

For each query, a language model writes a short rulebook — promote / demote / withdraw rules — from the query text alone. Frozen judges execute each rule as a single yes/no decision over the top-50 of an existing ranking. Verdicts merge into promote / hold / demote zones. Ranks 51+ are untouched.

## Rule families

| family | rules |
|---|---|
| promote | exact event identity ∧ requested fact both verify; same fixed camera ∧ later event phase |
| demote | transcript names a different facet; recap-like ∧ editorially dominated ∧ no direct footage |
| withdraw (guards) | re-ask each verdict in new words and withdraw on disagreement; a visual vote needs two independent judges; occlusion checked by plain geometry, no LLM; promote/demote collision returns to neutral |

## Results

nDCG@10 on 222 queries, MultiVENT 2.0 raw (143,288 clips).

| system | nDCG@10 |
|---|---|
| dense baseline | 0.3465 |
| + visual rerank | 0.3911 |
| 31B VL reranker | 0.4272 |
| + rulebook | 0.4367 |
| LSR + neural reranker | 0.4855 |
| rule chain + LSR/neural ranking (RRF, k=1) | 0.5171 |
| Alex claims + Clare summary | 0.5322 |
| replace both with Kimi captions + claims | 0.5436 |
| rules off + all claims (TL31B pool) | 0.548339 |
| all claims + three-run candidate union | 0.5735 |

Rules were tuned on a 31-query pilot, frozen, and applied unchanged to the 222-query set.

The three evidence ablations use the same three-run candidate union. Kimi-only evidence improves the Alex/Clare setup by 0.0114, while keeping all sources improves it by 0.0413. Without the cross-system union, the rules-off + all-claims run is 0.548339.

## Downstream RAG

The same retrieval stack feeds cited report generation. The best citation-first run reaches **0.373 CiteF1**, compared with 0.334 for the best oracle-retrieval entry and 0.174 for the previous non-oracle record; specificity is 0.99.

The retriever returns top-k once. Generation extracts cited atomic facts separately from each clip. A deterministic pass restores retrieval order, removes duplicates, and preserves source citations; it does not run a second report-generation pass.

[Open the RAG result sheet (PDF)](assets/rag-results.pdf).

## Status

Code is not here yet — the pipeline is being cleaned up for release. What will land: rule authoring prompts, judge runners, the merge/apply step, evaluation scripts. The poster is the current reference.

## Links

- Project page: https://tenglon.github.io/rulebased-renaissance/
- Poster: [poster.pdf](poster.pdf)
- 中文说明: [docs/README.zh.md](docs/README.zh.md)

## Citation

If you use this, cite: Teng Long. *The Renaissance of the Rule-Based Retriever: What Explicit Rules Still Add to a 31B Neural Reranker*. SCALE 2026 workshop poster.

MIT license.
