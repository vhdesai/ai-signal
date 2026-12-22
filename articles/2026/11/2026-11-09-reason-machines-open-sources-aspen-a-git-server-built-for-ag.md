---
article_id: 2026-11-09-reason-machines-open-sources-aspen-a-git-server-built-for-ag
title: Reason Machines Open-Sources Aspen, a Git Server Built for Agent Traffic
date: '2026-11-09'
source: MarkTechPost
url_original: null
url_canonical: null
url_status: missing
digest_source: digests\raw\2026-11-09_065118_Inbox_ClawPilot - Daily AI News Digest
  - November 9, 2026.md
content_hash: cfe0d7029608ec167e624a80de1f7c82af0a5e0690ed25a7f3023cafd3d85bbb
normalized_title_hash: becdb66476cff021
canonical_url_hash: ''
tags:
- New
entities:
- OpenAI
themes:
- company-storylines
cross_cutting_topics: []
dedupe_status: canonical
canonical_article_id: null
related_article_ids:
- 2026-11-09-reason-machines-open-sources-aspen-a-git-server-built-for-he
- 2026-11-09-agent-operations-get-their-own-plumbing-and-a-cautionary-tal
embedding_id: 2026-11-09-reason-machines-open-sources-aspen-a-git-server-built-for-ag
event_name: ''
---

# Reason Machines Open-Sources Aspen, a Git Server Built for Agent Traffic

Aspen is a self-hostable Git server, shipped as a single Rust binary, that independently implements the per-branch design OpenAI described for its internal Pando system. Branch state lives in PostgreSQL and packs in object storage, so pushes to different branches never block each other. The team reports 567 pushes per second sustained on one 8-core server, though merges to main run at about 4 per second and the project is still pre-alpha.

<!-- graph:start -->
## Connections

**Entities:** [[OpenAI]]
**Topics:** [[Corporate Moves]]
**Related:** [[2026-11-09-reason-machines-open-sources-aspen-a-git-server-built-for-he]] · [[2026-11-09-agent-operations-get-their-own-plumbing-and-a-cautionary-tal]]
<!-- graph:end -->
