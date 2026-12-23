---
article_id: 2026-11-09-amazon-s-hope-prunes-half-of-a-mixture-of-experts-model-by-m
title: Amazon's HOPE Prunes Half of a Mixture-of-Experts Model by Modeling How Experts
  Cooperate
date: '2026-11-09'
source: Hugging Face Blog
url_original: null
url_canonical: null
url_status: missing
digest_source: digests\raw\2026-11-09_065118_Inbox_ClawPilot - Daily AI News Digest
  - November 9, 2026.md
content_hash: 96a540b502a427b1bb31a5a49798cd2c4613c4aad29275391bede0ae54f329a0
normalized_title_hash: 1b823b0c7aa498f2
canonical_url_hash: ''
tags:
- New
entities:
- Amazon
themes:
- model-capabilities
cross_cutting_topics: []
dedupe_status: canonical
canonical_article_id: null
related_article_ids:
- 2026-11-09-amazon-s-hope-prunes-half-of-a-mixture-of-experts-model-with
- 2026-05-16-allen-institute-uc-berkeley-emo-architecture-cuts-moe-infere
- 2026-12-21-amazon-one-or-two-teacher-tokens-per-trajectory-can-match-or
- 2026-10-12-amazon-science-reports-priming-method-to-alter-model-archite
embedding_id: 2026-11-09-amazon-s-hope-prunes-half-of-a-mixture-of-experts-model-by-m
event_name: ''
---

# Amazon's HOPE Prunes Half of a Mixture-of-Experts Model by Modeling How Experts Cooperate

Amazon researchers introduced HOPE (Higher-Order Pruning of Experts), a second-order method that accounts for pairwise interactions between experts when deciding which ones to delete from MoE models. Expert weights dominate MoE memory, about 95% of Qwen3.5-122B's roughly 250 GB footprint, yet only 8 of 256 experts per layer fire for each token. At 50% pruning HOPE posts the best average rank of the methods tested, with gains of up to 6.1% on agentic coding tasks over the next-best approach, and it requires no retraining.

<!-- graph:start -->
## Connections

**Entities:** [[Amazon]]
**Topics:** [[Model Breakthroughs]]
**Related:** [[2026-11-09-amazon-s-hope-prunes-half-of-a-mixture-of-experts-model-with]] · [[2026-05-16-allen-institute-uc-berkeley-emo-architecture-cuts-moe-infere]] · [[2026-12-21-amazon-one-or-two-teacher-tokens-per-trajectory-can-match-or]] · [[2026-10-12-amazon-science-reports-priming-method-to-alter-model-archite]]
<!-- graph:end -->
