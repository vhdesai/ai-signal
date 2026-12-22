---
article_id: 2026-12-04-minimax-details-forge-v2-0-the-rl-system-that-scaled-agentic
title: MiniMax details Forge V2.0, the RL system that scaled agentic training to 3T
  parameters on 10,000 accelerators
date: '2026-12-04'
source: MiniMax
url_original: https://www.minimax.io/blog/forge-v2
url_canonical: https://www.minimax.io/blog/forge-v2
url_status: ok
digest_source: digests\raw\2026-12-06_061743_Inbox_Daily AI News Digest - December
  6, 2026.md
content_hash: ab1271a8e174e39ad6950efd0e78781c75d315ba07bae1dfc5f5bb4cc2ff0b62
normalized_title_hash: 85df8eef920bc666
canonical_url_hash: 59fa74f89a605db1
tags: []
entities: []
themes:
- company-storylines
cross_cutting_topics:
- china-compete
dedupe_status: canonical
canonical_article_id: null
related_article_ids:
- 2026-04-11-minimax-officially-open-sourced-minimax-m2-7-on-hugging-face
- 2026-11-20-open-weight-wave-thinking-machines-inkling-2-mini-baseten-s
- 2026-07-07-llm-as-a-verifier-scaling-verification-as-a-new-axis-for-lar
embedding_id: 2026-12-04-minimax-details-forge-v2-0-the-rl-system-that-scaled-agentic
event_name: ''
---

# MiniMax details Forge V2.0, the RL system that scaled agentic training to 3T parameters on 10,000 accelerators

MiniMax published the reinforcement-learning stack behind its open-weight M4 model, which ran dozens of domain-expert RL and multi-teacher distillation jobs in parallel every day on a 10,000-accelerator cluster with a 1M-token context. The company reports that predictive rollout scheduling raised effective rollout throughput 51% versus a fixed prefill/decode split, that a low-latency engine cut long-tail trajectory inference by about 60%, and that delta-based expert hot-switching brought 3T-parameter weight swaps under 10 seconds. RL post-training at frontier scale is now primarily a systems-engineering problem, and Chinese labs are publishing detailed playbooks for it.

<!-- graph:start -->
## Connections

**Topics:** [[Corporate Moves]] · [[Global AI Race]]
**Related:** [[2026-04-11-minimax-officially-open-sourced-minimax-m2-7-on-hugging-face]] · [[2026-11-20-open-weight-wave-thinking-machines-inkling-2-mini-baseten-s]] · [[2026-07-07-llm-as-a-verifier-scaling-verification-as-a-new-axis-for-lar]]
<!-- graph:end -->
