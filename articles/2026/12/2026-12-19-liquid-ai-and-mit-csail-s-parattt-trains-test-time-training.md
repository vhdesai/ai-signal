---
article_id: 2026-12-19-liquid-ai-and-mit-csail-s-parattt-trains-test-time-training
title: Liquid AI and MIT CSAIL's ParaTTT trains test-time-training layers 7.3× faster
date: '2026-12-19'
source: MarkTechPost
url_original: https://www.marktechpost.com/2026/12/19/liquid-ai-parattt-parallel-test-time-training/
url_canonical: https://www.marktechpost.com/2026/12/19/liquid-ai-parattt-parallel-test-time-training/
url_status: broken
digest_source: digests\raw\2026-12-20_061638_Inbox_Daily AI News Digest - December
  20, 2026.md
content_hash: 57f9ac3aba6d0006e1dd4576c12d964a79c6b69d7b5e7f63b107af638efc1ebd
normalized_title_hash: 47819e6090322558
canonical_url_hash: 97b002130b3ccef7
tags:
- New
entities: []
themes:
- model-capabilities
cross_cutting_topics: []
dedupe_status: duplicate
canonical_article_id: 2026-12-19-liquid-ai-and-mit-csail-release-parattt-speeding-up-test-tim
related_article_ids: []
embedding_id: 2026-12-19-liquid-ai-and-mit-csail-s-parattt-trains-test-time-training
event_name: ''
---

# Liquid AI and MIT CSAIL's ParaTTT trains test-time-training layers 7.3× faster

Test-time-training layers store context in a small neural network that updates token by token, which is expressive but hard to parallelize. ParaTTT guesses the whole sequence of updates at once and refines it in two parallel rounds; a 340M-parameter model trained 7.3× faster than TTT-MLP and beat Gated DeltaNet and Mamba-2 on recall benchmarks. It still trails same-size Transformers on recall (62.8% vs 75.3% on SWDE at 1.3B). Co-authors include Daniela Rus's group at MIT CSAIL.

<!-- graph:start -->
## Connections

**Topics:** [[Model Breakthroughs]]
**Canonical:** [[2026-12-19-liquid-ai-and-mit-csail-release-parattt-speeding-up-test-tim]]
<!-- graph:end -->
