---
article_id: 2026-12-29-vllm-omni-adds-day-0-serving-for-sand-ai-s-482b-parameter-ma
title: vLLM-Omni adds day-0 serving for Sand.ai's 482B-parameter MAGI-2 audio-video
  model
date: '2026-12-29'
source: vLLM Blog
url_original: null
url_canonical: null
url_status: missing
digest_source: digests\raw\2026-12-29_070754_Inbox_Daily AI News Digest - December
  29, 2026.md
content_hash: dfb86da17cc6587a59725c95abe0555e02e6339e17fbc63fa06dd98728ac97d8
normalized_title_hash: 0c47364a9d28aa74
canonical_url_hash: ''
tags:
- New
entities:
- NVIDIA
themes:
- model-capabilities
cross_cutting_topics: []
dedupe_status: duplicate
canonical_article_id: 2026-12-29-sand-ai-s-482b-magi-2-audio-video-model-gets-day-0-serving-s
related_article_ids: []
embedding_id: 2026-12-29-vllm-omni-adds-day-0-serving-for-sand-ai-s-482b-parameter-ma
event_name: ''
---

# vLLM-Omni adds day-0 serving for Sand.ai's 482B-parameter MAGI-2 audio-video model

vLLM-Omni now supports MAGI-2, a 482-billion-parameter mixture-of-experts diffusion transformer that generates video and stereo audio together, using about 26.7 billion parameters per forward pass on the video path. On eight Nvidia B300 GPUs, switching routed experts from BF16 to NVFP4 cut peak memory from 173.42 GiB to 89.41 GiB while generation time stayed roughly flat at about 112 seconds. That makes single-node serving of a frontier-scale open video model practical, though secondary coverage reports a community license that requires separate permission for commercial use. vLLM Blog: MAGI-2 on vLLM-Omni, day-0 support for the largest open-source MoE diffusion model<https://nam06.safelinks.protection.outlook.com/?url=https%3A%2F%2Fvllm.ai%2Fblog%2F2026-12-29-magi2-day0&data=05%7C02%7Cvdesai%40microsoft.com%7Cb9abebf3ef274255b7c108df65bd829b%7C72f988bf86f141af91ab2d7cd011db47%7C1%7C0%7C639341536745246618%7CUnknown%7CTWFpbGZsb3d8eyJFbXB0eU1hcGkiOnRydWUsIlYiOiIwLjAuMDAwMCIsIlAiOiJXaW4zMiIsIkFOIjoiTWFpbCIsIldUIjoyfQ%3D%3D%7C0%7C%7C%7C&sdata=VBd7iBPv4kBWk3X7XjTsx3lR5xtpkAddB4aDtOj7YlQ%3D&reserved=0>

<!-- graph:start -->
## Connections

**Entities:** [[NVIDIA]]
**Topics:** [[Model Breakthroughs]]
**Canonical:** [[2026-12-29-sand-ai-s-482b-magi-2-audio-video-model-gets-day-0-serving-s]]
<!-- graph:end -->
