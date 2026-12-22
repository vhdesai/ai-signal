---
article_id: 2026-12-17-mit-csail-s-lars-method-cuts-fine-tuning-memory-for-on-devic
title: MIT CSAIL's LARS method cuts fine-tuning memory for on-device AI
date: '2026-12-17'
source: MIT News
url_original: https://news.mit.edu/2026/to-adapt-ai-model-to-small-device-keep-training-notes-concise-1217
url_canonical: https://news.mit.edu/2026/to-adapt-ai-model-to-small-device-keep-training-notes-concise-1217
url_status: broken
digest_source: digests\raw\2026-12-18_061717_Inbox_Daily AI News Digest - December
  18, 2026.md
content_hash: ffaec58c9f1df9e9b829cc44d6e6b0670d0e76c7068f3ff58ecb781cf8d1101e
normalized_title_hash: 642265b29623437f
canonical_url_hash: b1fba7af952dba66
tags: []
entities: []
themes:
- model-capabilities
cross_cutting_topics: []
dedupe_status: duplicate
canonical_article_id: 2026-12-17-mit-csail-s-lars-cuts-the-memory-needed-to-fine-tune-ai-mode
related_article_ids: []
embedding_id: 2026-12-17-mit-csail-s-lars-method-cuts-fine-tuning-memory-for-on-devic
event_name: ''
---

# MIT CSAIL's LARS method cuts fine-tuning memory for on-device AI

Researchers at MIT CSAIL and Harvard developed LARS (Low-memory Activation Rank Subspace). Instead of storing every intermediate calculation during fine-tuning, it keeps a compact summary of them. Compared with leading parameter-efficient methods, it reduces memory use by more than 23% on GPUs and about 47% on CPUs. On a Raspberry Pi 5 it saved 9% more memory than LoRA at a 128,000-token context. The trade-off is slightly lower accuracy than LoRA. The approach makes fine-tuning on phones and edge hardware more practical.

<!-- graph:start -->
## Connections

**Topics:** [[Model Breakthroughs]]
**Canonical:** [[2026-12-17-mit-csail-s-lars-cuts-the-memory-needed-to-fine-tune-ai-mode]]
<!-- graph:end -->
