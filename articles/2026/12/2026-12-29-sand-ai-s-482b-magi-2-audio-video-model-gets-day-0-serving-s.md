---
article_id: 2026-12-29-sand-ai-s-482b-magi-2-audio-video-model-gets-day-0-serving-s
title: Sand.ai's 482B MAGI-2 audio-video model gets day-0 serving support in vLLM-Omni
date: '2026-12-29'
source: vLLM Blog
url_original: https://vllm.ai/blog/2026-12-29-magi2-day0
url_canonical: https://vllm.ai/blog/2026-12-29-magi2-day0
url_status: ok
digest_source: digests\raw\2026-12-29_061723_Inbox_Daily AI News Digest - December
  29, 2026.md
content_hash: 03315c3de30bb0d8fc2f22d3c5c4d9f33a3606cb48974be6c2b85a2970e46700
normalized_title_hash: 53bba49ee0a32eee
canonical_url_hash: 3ee7af849234569c
tags: []
entities:
- NVIDIA
themes:
- datacenter-infrastructure
- model-capabilities
- company-storylines
cross_cutting_topics: []
dedupe_status: canonical
canonical_article_id: null
related_article_ids:
- 2026-12-29-vllm-omni-adds-day-0-serving-for-sand-ai-s-482b-parameter-ma
- 2026-08-01-minimax-releases-h3-an-omni-modal-model-that-generates-2k-vi
- 2026-04-11-minimax-officially-open-sourced-minimax-m2-7-on-hugging-face
- 2026-08-11-ltx-2-5-launches-as-an-nvidia-accelerated-open-weights-world
embedding_id: 2026-12-29-sand-ai-s-482b-magi-2-audio-video-model-gets-day-0-serving-s
event_name: ''
---

# Sand.ai's 482B MAGI-2 audio-video model gets day-0 serving support in vLLM-Omni

vLLM-Omni now supports MAGI-2, a 482-billion-parameter mixture-of-experts diffusion transformer that generates video and stereo audio jointly, with 26.72 billion parameters used per forward pass on the video path. On eight Nvidia B300 GPUs, switching routed experts from BF16 to NVFP4 cut peak GPU memory by 84.01 GiB (173.42 to 89.41 GiB) while generation time barely moved (113.36 to 111.58 seconds); the team notes each configuration was timed once. The result makes single-node serving of a frontier-scale open video model practical; secondary coverage reports a community license that requires separate permission for commercial use, so check terms before deployment. Products & Tools NEWAgentsCloud

<!-- graph:start -->
## Connections

**Entities:** [[NVIDIA]]
**Topics:** [[Infrastructure & Compute]] · [[Model Breakthroughs]] · [[Corporate Moves]]
**Related:** [[2026-12-29-vllm-omni-adds-day-0-serving-for-sand-ai-s-482b-parameter-ma]] · [[2026-08-01-minimax-releases-h3-an-omni-modal-model-that-generates-2k-vi]] · [[2026-04-11-minimax-officially-open-sourced-minimax-m2-7-on-hugging-face]] · [[2026-08-11-ltx-2-5-launches-as-an-nvidia-accelerated-open-weights-world]]
<!-- graph:end -->
