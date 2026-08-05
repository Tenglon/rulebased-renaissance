# The Renaissance of the Rule-Based Retriever

Rules written by a frontier LLM, executed by small frozen models, sitting on top of a neural reranker for event-centric video retrieval.

## What it does

For each query, a frontier LLM writes a short rulebook — promote / demote / withdraw rules — from the query text alone. Small models execute each rule as a single yes/no judgement over the top-50 of an existing ranking. Verdicts merge into promote / hold / demote zones. Ranks 51+ are untouched.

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
| + RRF fusion (k=1) with another team's reranker | 0.5171 |
| Gemma4 31B full-pool rerank | 0.5322 |
| + Kimi K2.7 claim evidence | 0.5735 |

Rules were tuned on a 31-query pilot, frozen, and applied unchanged to the 222-query set.

## Status

Code is not here yet — the pipeline is being cleaned up for release. What will land: rule authoring prompts, judge runners, the merge/apply step, evaluation scripts. The poster is the current reference.

## Links

- Project page: https://tenglon.github.io/rulebased-renaissance/
- Poster: [poster.pdf](poster.pdf)
- 中文说明: [docs/README.zh.md](docs/README.zh.md)

## Citation

If you use this, cite: Teng Long. *The Renaissance of the Rule-Based Retriever: What Explicit Rules Still Add to a 31B Neural Reranker*. SCALE 2026 workshop poster.

MIT license.
