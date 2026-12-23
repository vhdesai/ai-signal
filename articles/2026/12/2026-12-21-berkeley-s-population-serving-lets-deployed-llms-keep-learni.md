---
article_id: 2026-12-21-berkeley-s-population-serving-lets-deployed-llms-keep-learni
title: Berkeley's "population serving" lets deployed LLMs keep learning from the compute
  already spent answering requests
date: '2026-12-21'
source: BAIR Blog
url_original: https://bair.berkeley.edu/blog/2026/12/21/population-serving/
url_canonical: https://bair.berkeley.edu/blog/2026/12/21/population-serving/
url_status: ok
digest_source: digests\raw\2026-12-22_060140_Inbox_Daily AI News Digest - December
  22, 2026.md
content_hash: 2c75ce4b185d46387ca20f012afcefa619ca09a10b936c50aeb6991ee02e3ec2
normalized_title_hash: b8f47e2a81bc3904
canonical_url_hash: 3486b989550363b7
tags:
- Trending
entities:
- IBM
themes:
- model-capabilities
cross_cutting_topics: []
dedupe_status: canonical
canonical_article_id: null
related_article_ids:
- 2026-12-21-berkeley-s-population-serving-lets-models-learn-from-live-tr
- 2026-12-21-berkeley-ai-research-proposes-population-serving-so-deployed
- 2026-10-21-llm-d-1-0-lands-as-a-production-distributed-inference-stack
- 2026-12-20-stanford-finds-1-538-terms-of-service-clauses-that-could-blo
- 2026-05-26-uc-berkeley-bair-posts-work-on-verifier-models-for-agentic-c
embedding_id: 2026-12-21-berkeley-s-population-serving-lets-deployed-llms-keep-learni
event_name: ''
---

# Berkeley's "population serving" lets deployed LLMs keep learning from the compute already spent answering requests

Instead of serving a single model, the system serves slightly perturbed copies of a shared model, scores each copy on the live traffic it handles and periodically merges them into an improved model. Because the method is gradient-free (evolution strategies), it needs only the forward passes already used for inference. In tests, Llama-3.1 improved from 0.10 to 0.58 on 2,000 held-out Countdown problems, with anchored weight decay limiting regressions on general benchmarks. Read more: BAIR Blog (UC Berkeley, IBM Research, Weizmann Institute)<https://nam06.safelinks.protection.outlook.com/?url=https%3A%2F%2Fbair.berkeley.edu%2Fblog%2F2026%2F12%2F21%2Fpopulation-serving%2F&data=05%7C02%7Cvdesai%40microsoft.com%7C0cbeb4b8bf144dfc711508df603418b1%7C72f988bf86f141af91ab2d7cd011db47%7C1%7C0%7C639335449000217271%7CUnknown%7CTWFpbGZsb3d8eyJFbXB0eU1hcGkiOnRydWUsIlYiOiIwLjAuMDAwMCIsIlAiOiJXaW4zMiIsIkFOIjoiTWFpbCIsIldUIjoyfQ%3D%3D%7C0%7C%7C%7C&sdata=DhJJfazKreuiTdScg7e53j6wsZv5JmlDEmVFtC40jSY%3D&reserved=0>

<!-- graph:start -->
## Connections

**Entities:** [[IBM]]
**Topics:** [[Model Breakthroughs]]
**Related:** [[2026-12-21-berkeley-s-population-serving-lets-models-learn-from-live-tr]] · [[2026-12-21-berkeley-ai-research-proposes-population-serving-so-deployed]] · [[2026-10-21-llm-d-1-0-lands-as-a-production-distributed-inference-stack]] · [[2026-12-20-stanford-finds-1-538-terms-of-service-clauses-that-could-blo]] · [[2026-05-26-uc-berkeley-bair-posts-work-on-verifier-models-for-agentic-c]]
<!-- graph:end -->
