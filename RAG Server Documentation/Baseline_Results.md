# Retrieval baseline — EU-AI-Act-accessibility-disability-rights-and-delivery

Source pin: `e0b4f11a8441223d36e83fc1fc8f6abd214679ce`. 18 selected sources, 129 chunks in 1 compressed JSONL shards; 6 soft target oversize chunks retained intact, 18 sources lack YAML frontmatter. See manifest for source-by-source metadata gaps. All remain review-only.

V1 development measured top-five hit floor: 21/28. V2 uses separate mandatory evidence groups. V1 and v2 use the same questions, not independently sampled evaluations.

## Development

| Engine | Any hit@5 | Recall@5 | Complete@5 | MRR@10 | Paired complete@5 |
| --- | ---: | ---: | ---: | ---: | ---: |
| bm25 | 75.0% | 64.3% | 53.6% | 0.701 | 28.6% |
| fielded_lexical | 85.7% | 75.0% | 64.3% | 0.713 | 35.7% |
| lexical_fusion | 82.1% | 71.4% | 60.7% | 0.730 | 35.7% |

28 evidence-bearing and two unavailable cases; explicit answer decisions: zero.

## Challenge

| Engine | Any hit@5 | Recall@5 | Complete@5 | MRR@10 | Paired complete@5 |
| --- | ---: | ---: | ---: | ---: | ---: |
| bm25 | 87.5% | 75.0% | 62.5% | 0.729 | 50.0% |
| fielded_lexical | 87.5% | 62.5% | 37.5% | 0.619 | 0.0% |
| lexical_fusion | 75.0% | 62.5% | 50.0% | 0.640 | 25.0% |

8 evidence-bearing and two unavailable cases; explicit answer decisions: zero.

These observed floors are regression diagnostics, not targets or release criteria. The published challenge set is small and public. Complete evidence scores reflect initial, incomplete judgements; unjudged passages may be relevant. No model inference, answer generation, abstention, runtime permissions, conformance or participant outcomes evaluated. Run python eval_v2.py --json /tmp/rag-eval.json for full per-case rankings and slices.
