---
article_id: 2026-11-13-google-open-sources-tpu-sync-to-speed-up-kv-cache-and-weight
title: Google Open-Sources TPU Sync to Speed Up KV Cache and Weight Transfers on TPUs
date: '2026-11-13'
source: MarkTechPost
url_original: null
url_canonical: null
url_status: missing
digest_source: digests\raw\2026-11-13_064942_Inbox_ClawPilot - Daily AI News Digest
  - November 13, 2026.md
content_hash: 1562dac34d2e08d796fcf4325414548c6e635925c980c5065048f0dc633f62be
normalized_title_hash: c0265064bff3d47d
canonical_url_hash: ''
tags:
- New
entities:
- Google
themes:
- company-storylines
cross_cutting_topics: []
dedupe_status: duplicate
canonical_article_id: 2026-11-13-google-open-sources-tpu-sync-to-move-kv-caches-and-weights-b
related_article_ids: []
embedding_id: 2026-11-13-google-open-sources-tpu-sync-to-speed-up-kv-cache-and-weight
event_name: ''
---

# Google Open-Sources TPU Sync to Speed Up KV Cache and Weight Transfers on TPUs

Google Cloud released TPU Sync, an Apache-2.0 C++ library with PyTorch and JAX bindings that moves KV caches and model weights across TPU memory, host DRAM, storage and the data center network using asynchronous DMA. In Google's internal tests on 235B–480B-parameter mixture-of-experts models, it cut KV transfer latency by more than 90%, shrinking a Qwen3 235B transfer from several seconds to about 230 ms. It targets disaggregated prefill/decode serving and RL weight broadcast on TPU v7x and v6e, though Google says it is not yet recommended for general use.

<!-- graph:start -->
## Connections

**Entities:** [[Google]]
**Topics:** [[Corporate Moves]]
**Canonical:** [[2026-11-13-google-open-sources-tpu-sync-to-move-kv-caches-and-weights-b]]
<!-- graph:end -->
