---
article_id: 2026-11-02-an-independent-developer-released-qwengpu-mit-license-which
title: An independent developer released qwenGPU (MIT license), which adds 45 compiler-generated,
  untrained layers to…
date: '2026-11-02'
source: Daily AI News Digest
url_original: null
url_canonical: null
url_status: missing
digest_source: digests\raw\2026-11-02_060532_Inbox_Daily AI News Digest - November
  2, 2026.md
content_hash: 07397a22bed19a234b9520a1ab0ed8bc6a110e71e878f2c9aece5f4ecac9f7bb
normalized_title_hash: ac4acf2a3df8d2fd
canonical_url_hash: ''
tags: []
entities:
- Tesla
themes:
- datacenter-infrastructure
- model-capabilities
- company-storylines
cross_cutting_topics: []
dedupe_status: canonical
canonical_article_id: null
related_article_ids:
- 2026-11-02-qwengpu-builds-a-working-gpu-into-qwen3-5-2b-s-weights-that
- 2026-05-17-an-open-source-project-called-orthrus-qwen3-claims-up-to-7-8
- 2026-08-23-27b-open-model-reverse-engineered-a-licensed-app-in-30-minut
- 2026-12-26-agents-clone-audacity-and-zotero-without-source-code-in-prog
- 2026-05-23-the-alibaba-qwen-team-released-qwen3-7-max-a-proprietary-mod
embedding_id: 2026-11-02-an-independent-developer-released-qwengpu-mit-license-which
event_name: ''
---

# An independent developer released qwenGPU (MIT license), which adds 45 compiler-generated, untrained layers to…

An independent developer released qwenGPU (MIT license), which adds 45 compiler-generated, untrained layers to Qwen3.5-2B that act as a 4-lane SIMT processor executing CUDA compiled to PTX inside the model's forward passes. The developer reports exact results on all tested launches and matching a real Tesla T4 on 49 of 49 kernels, with negligible drift in text output. It is a research curiosity at 10–15 tokens per second, but it shows a path to exact computation inside a pretrained LLM rather than via external tools.

<!-- graph:start -->
## Connections

**Entities:** [[Tesla]]
**Topics:** [[Infrastructure & Compute]] · [[Model Breakthroughs]] · [[Corporate Moves]]
**Related:** [[2026-11-02-qwengpu-builds-a-working-gpu-into-qwen3-5-2b-s-weights-that]] · [[2026-05-17-an-open-source-project-called-orthrus-qwen3-claims-up-to-7-8]] · [[2026-08-23-27b-open-model-reverse-engineered-a-licensed-app-in-30-minut]] · [[2026-12-26-agents-clone-audacity-and-zotero-without-source-code-in-prog]] · [[2026-05-23-the-alibaba-qwen-team-released-qwen3-7-max-a-proprietary-mod]]
<!-- graph:end -->
