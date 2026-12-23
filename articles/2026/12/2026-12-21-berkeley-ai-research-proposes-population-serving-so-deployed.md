---
article_id: 2026-12-21-berkeley-ai-research-proposes-population-serving-so-deployed
title: Berkeley AI Research proposes "population serving" so deployed models can keep
  learning from live traffic
date: '2026-12-21'
source: BAIR Blog
url_original: https://bair.berkeley.edu/blog/2026/12/21/population-serving/
url_canonical: https://bair.berkeley.edu/blog/2026/12/21/population-serving/
url_status: ok
digest_source: digests\raw\2026-12-22_065026_Inbox_ClawPilot - Daily AI News Digest
  - December 22, 2026.md
content_hash: e0346ef80a11b0ce874b8d0bc8adcf9bf941052617c05b949ceef4c9aa6ed80e
normalized_title_hash: 23ba789769396706
canonical_url_hash: 3486b989550363b7
tags:
- New
entities: []
themes:
- model-capabilities
cross_cutting_topics: []
dedupe_status: canonical
canonical_article_id: null
related_article_ids:
- 2026-12-21-berkeley-s-population-serving-lets-models-learn-from-live-tr
- 2026-12-21-berkeley-s-population-serving-lets-deployed-llms-keep-learni
- 2026-05-26-uc-berkeley-bair-posts-work-on-verifier-models-for-agentic-c
- 2026-07-02-openai-reportedly-cuts-inference-costs-by-more-than-50-throu
- 2026-08-24-google-research-and-usc-introduce-me-pois-folding-human-mobi
embedding_id: 2026-12-21-berkeley-ai-research-proposes-population-serving-so-deployed
event_name: ''
---

# Berkeley AI Research proposes "population serving" so deployed models can keep learning from live traffic

Instead of serving every user identical weights, the method serves a population of slightly perturbed copies of one model, scores each copy on the real traffic it handles, and periodically merges them into a new base model. Because it uses gradient-free optimization, the model learns using only the compute already spent serving users, without making inference more expensive.

<!-- graph:start -->
## Connections

**Topics:** [[Model Breakthroughs]]
**Related:** [[2026-12-21-berkeley-s-population-serving-lets-models-learn-from-live-tr]] · [[2026-12-21-berkeley-s-population-serving-lets-deployed-llms-keep-learni]] · [[2026-05-26-uc-berkeley-bair-posts-work-on-verifier-models-for-agentic-c]] · [[2026-07-02-openai-reportedly-cuts-inference-costs-by-more-than-50-throu]] · [[2026-08-24-google-research-and-usc-introduce-me-pois-folding-human-mobi]]
<!-- graph:end -->
