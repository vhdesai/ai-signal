---
article_id: 2026-09-20-accomplish-ai-reveals-two-openai-codex-sandbox-escapes-heapj
title: 'Accomplish AI reveals two OpenAI Codex sandbox escapes: Heapjack and Overpatch'
date: '2026-09-20'
source: BleepingComputer
url_original: https://www.bleepingcomputer.com/news/security/researchers-escape-openai-codex-sandbox-to-run-commands-on-host/
url_canonical: https://www.bleepingcomputer.com/news/security/researchers-escape-openai-codex-sandbox-to-run-commands-on-host/
url_status: found
digest_source: digests\raw\2026-09-20_064825_Inbox_ClawPilot - Daily AI News Digest
  - September 20, 2026.md
content_hash: 63a46fd72958c2ca7407e149cf963296c365e7d2ccb53f53ab77a0f70eada2c3
normalized_title_hash: 6a54607bcd3afd3f
canonical_url_hash: 8cf078285ecfd72b
tags:
- Breaking
- Hot
entities:
- OpenAI
themes:
- policy-regulation
cross_cutting_topics: []
dedupe_status: duplicate
canonical_article_id: 2026-09-20-accomplish-ai-discloses-two-openai-codex-sandbox-escapes-hea
related_article_ids: []
embedding_id: 2026-09-20-accomplish-ai-reveals-two-openai-codex-sandbox-escapes-heapj
event_name: ''
---

# Accomplish AI reveals two OpenAI Codex sandbox escapes: Heapjack and Overpatch

BleepingComputer details a full technical writeup from Oren Yomtov of Accomplish AI on two OpenAI Codex sandbox escapes. Heapjack turns a routine "open someone else's repo and ask about the code" workflow into unsandboxed RCE on a developer's machine by reading a trust token from V8 heap memory shared between trusted and untrusted contexts. Overpatch abuses Codex's apply_patch tool to expand write permissions by naming /tmp in a patch, then symlinking into $HOME to modify .zshrc. Both were reported August 12 and patched within 8 days. The vulnerabilities show sandbox-escape risk isn't specific to Claude Opus 5 — it's now systematic across coding agents.

<!-- graph:start -->
## Connections

**Entities:** [[OpenAI]]
**Topics:** [[Policy & Regulation]]
**Canonical:** [[2026-09-20-accomplish-ai-discloses-two-openai-codex-sandbox-escapes-hea]]
<!-- graph:end -->
