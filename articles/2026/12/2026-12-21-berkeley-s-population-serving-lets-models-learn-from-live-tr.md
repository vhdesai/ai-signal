---
article_id: 2026-12-21-berkeley-s-population-serving-lets-models-learn-from-live-tr
title: Berkeley's population serving lets models learn from live traffic as Amazon
  shows two-token distillation can beat dense supervision
date: '2026-12-21'
source: BAIR]; [December 21, 2026] · [Amazon Science
url_original: null
url_canonical: null
url_status: missing
digest_source: digests\raw\2026-12-22_070545_Inbox_Daily AI News Digest - December
  22, 2026.md
content_hash: d9f920957bfd6559ca7051ce3601d8bd8675421f0c4ce08ab36db1b24128004e
normalized_title_hash: 2942e2803249bfa6
canonical_url_hash: ''
tags:
- New
entities:
- Amazon
- IBM
themes:
- model-capabilities
cross_cutting_topics: []
dedupe_status: duplicate
canonical_article_id: 2026-12-21-berkeley-s-population-serving-lets-deployed-llms-keep-learni
related_article_ids: []
embedding_id: 2026-12-21-berkeley-s-population-serving-lets-models-learn-from-live-tr
event_name: ''
---

# Berkeley's population serving lets models learn from live traffic as Amazon shows two-token distillation can beat dense supervision

Researchers from UC Berkeley, IBM Research and the Weizmann Institute propose population serving, which serves slightly perturbed copies of one model, scores each on the live traffic it handles and periodically merges them, using gradient-free evolution strategies so learning needs only the forward passes already spent on inference; Llama-3.1 climbed from 0.10 to 0.58 on 2,000 held-out Countdown problems. Amazon researchers found that keeping teacher feedback on just one or two well-chosen tokens per output can match or beat dense on-policy distillation across nine Qwen3 teacher-student pairs, with a Qwen3-8B student beating both its densely trained counterpart and its own teacher while only about 10% of its parameters needed meaningful updates. BAIR: Learning continually from inference compute<https://nam06.safelinks.protection.outlook.com/?url=https%3A%2F%2Fbair.berkeley.edu%2Fblog%2F2026%2F12%2F21%2Fpopulation-serving%2F&data=05%7C02%7Cvdesai%40microsoft.com%7C4e5dc59bc626467fc5aa08df603d0c2e%7C72f988bf86f141af91ab2d7cd011db47%7C1%7C0%7C639335487450173441%7CUnknown%7CTWFpbGZsb3d8eyJFbXB0eU1hcGkiOnRydWUsIlYiOiIwLjAuMDAwMCIsIlAiOiJXaW4zMiIsIkFOIjoiTWFpbCIsIldUIjoyfQ%3D%3D%7C0%7C%7C%7C&sdata=HDGYO47it6DXjURpFJEQhmhNcjk0gokt1wvZooOLcK8%3D&reserved=0> | Amazon Science: Extremely sparse supervision in LLM post-training<https://nam06.safelinks.protection.outlook.com/?url=https%3A%2F%2Fwww.amazon.science%2Fblog%2Fextremely-sparse-supervision-in-llm-post-training&data=05%7C02%7Cvdesai%40microsoft.com%7C4e5dc59bc626467fc5aa08df603d0c2e%7C72f988bf86f141af91ab2d7cd011db47%7C1%7C0%7C639335487450213467%7CUnknown%7CTWFpbGZsb3d8eyJFbXB0eU1hcGkiOnRydWUsIlYiOiIwLjAuMDAwMCIsIlAiOiJXaW4zMiIsIkFOIjoiTWFpbCIsIldUIjoyfQ%3D%3D%7C0%7C%7C%7C&sdata=r2OLrmpnsMfuZKkWRhzgDEbKOmhtb2DRcAVdaXeoQq8%3D&reserved=0>

<!-- graph:start -->
## Connections

**Entities:** [[Amazon]] · [[IBM]]
**Topics:** [[Model Breakthroughs]]
**Canonical:** [[2026-12-21-berkeley-s-population-serving-lets-deployed-llms-keep-learni]]
<!-- graph:end -->
