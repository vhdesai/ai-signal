---
article_id: 2026-12-22-nvidia-releases-dory2-0-4b-an-open-looped-model-that-trades
title: Nvidia releases Dory2.0 4B, an open looped model that trades compute for accuracy
date: '2026-12-22'
source: NVIDIA Research
url_original: https://research.nvidia.com/labs/nemotron/dory2.0/
url_canonical: https://research.nvidia.com/labs/nemotron/dory2.0/
url_status: ok
digest_source: digests\raw\2026-12-24_061805_Inbox_Daily AI News Digest - December
  24, 2026.md
content_hash: 5b53bb0784e5ba24665f1c006335873301c11e8246b5d50208d0cb04e2940dc5
normalized_title_hash: 339d50f97f1b5a57
canonical_url_hash: 44414b11020eced0
tags:
- New
entities:
- NVIDIA
themes:
- model-capabilities
cross_cutting_topics: []
dedupe_status: canonical
canonical_article_id: null
related_article_ids:
- 2026-08-12-nvidia-reportedly-developing-nemotron-4-a-1-trillion-paramet
- 2026-12-24-open-weight-wave-tencent-s-hy4-1-flash-zhipu-s-754b-glm-5-4
- 2026-06-26-nvidia-ships-a-nemotron-3-ultra-nvfp4-checkpoint-that-runs-o
embedding_id: 2026-12-22-nvidia-releases-dory2-0-4b-an-open-looped-model-that-trades
event_name: ''
---

# Nvidia releases Dory2.0 4B, an open looped model that trades compute for accuracy

The 4B-parameter model reruns a shared block of layers one to four times per token, so a single checkpoint can serve several compute budgets. Nvidia reports that going from one to four loops raises AIME25 from 74.8 to 94.6 and SWE-bench Verified from 47.1 to 65.5. The model uses a hybrid Gated DeltaProduct and attention design, supports a 256K-token context, and ships open weights in BF16, NVFP4 and GGUF. The benchmarks are vendor-reported, but the approach matters for lower-cost edge and on-device inference.

<!-- graph:start -->
## Connections

**Entities:** [[NVIDIA]]
**Topics:** [[Model Breakthroughs]]
**Related:** [[2026-08-12-nvidia-reportedly-developing-nemotron-4-a-1-trillion-paramet]] · [[2026-12-24-open-weight-wave-tencent-s-hy4-1-flash-zhipu-s-754b-glm-5-4]] · [[2026-06-26-nvidia-ships-a-nemotron-3-ultra-nvfp4-checkpoint-that-runs-o]]
<!-- graph:end -->
