---
article_id: 2026-12-09-minimax-open-sources-mflashkv-an-ssd-based-kv-cache-engine-t
title: MiniMax Open-Sources MFlashKV, an SSD-Based KV Cache Engine That Nears HBM
  Throughput
date: '2026-12-09'
source: MarkTechPost
url_original: https://www.marktechpost.com/2026/12/09/minimax-mflashkv-ssd-kv-cache-engine/
url_canonical: https://www.marktechpost.com/2026/12/09/minimax-mflashkv-ssd-kv-cache-engine/
url_status: broken
digest_source: digests\raw\2026-12-09_235959_Generated_ClawPilot - Daily AI News Digest
  - December 9, 2026.md
content_hash: 9dfd0664beb360facfa715852a573b7ba6a5509be96bcd64dda96172f2bc0e99
normalized_title_hash: 781fc02ed6438501
canonical_url_hash: 019b0e8afb8b8586
tags:
- New
entities: []
themes:
- model-capabilities
cross_cutting_topics: []
dedupe_status: canonical
canonical_article_id: null
related_article_ids:
- 2026-11-13-google-open-sources-tpu-sync-to-move-kv-caches-and-weights-b
- 2026-12-04-minimax-details-forge-v2-0-the-rl-system-that-scaled-agentic
- 2026-08-23-freetoken-an-edge-native-moe-serving-engine-running-a-753b-m
- 2026-12-07-minimax-says-its-2-74-trillion-parameter-m4-on-huawei-ascend
- 2026-12-03-minimax-launches-m4-a-2-74-trillion-parameter-model-built-to
embedding_id: 2026-12-09-minimax-open-sources-mflashkv-an-ssd-based-kv-cache-engine-t
event_name: ''
---

# MiniMax Open-Sources MFlashKV, an SSD-Based KV Cache Engine That Nears HBM Throughput

MiniMax open-sourced MFlashKV, the SSD key-value cache engine behind its MiniMax-M4 serving stack, under an MIT license. The model-and-storage co-design serves sparse attention from GPU HBM plus NVMe SSDs without a host DRAM tier, letting accelerators read and write KV blocks on remote NVMe SSDs directly. MiniMax reports that it reaches 99.3% of all-HBM throughput at 768 sessions on MiniMax-M4.

<!-- graph:start -->
## Connections

**Topics:** [[Model Breakthroughs]]
**Related:** [[2026-11-13-google-open-sources-tpu-sync-to-move-kv-caches-and-weights-b]] · [[2026-12-04-minimax-details-forge-v2-0-the-rl-system-that-scaled-agentic]] · [[2026-08-23-freetoken-an-edge-native-moe-serving-engine-running-a-753b-m]] · [[2026-12-07-minimax-says-its-2-74-trillion-parameter-m4-on-huawei-ascend]] · [[2026-12-03-minimax-launches-m4-a-2-74-trillion-parameter-model-built-to]]
<!-- graph:end -->
