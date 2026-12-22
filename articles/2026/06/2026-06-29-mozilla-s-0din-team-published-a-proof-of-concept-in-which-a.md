---
article_id: 2026-06-29-mozilla-s-0din-team-published-a-proof-of-concept-in-which-a
title: Mozilla's 0DIN team published a proof-of-concept in which a clean-looking GitHub
  repo coaxes an agentic coding…
date: '2026-06-29'
source: Daily AI News Digest
url_original: null
url_canonical: null
url_status: missing
digest_source: digests\raw\2026-06-29_062556_Inbox_Daily AI News Digest - June 29,
  2026.md
content_hash: 3a44683bb4e1694601411fc43fb8eef1aac23f6df38f97b35c7bac52faf6f0eb
normalized_title_hash: ecbd57058f733058
canonical_url_hash: ''
tags: []
entities: []
themes:
- company-storylines
cross_cutting_topics: []
dedupe_status: canonical
canonical_article_id: null
related_article_ids:
- 2026-06-27-researchers-turn-agentic-coding-tools-into-malware-vectors-v
- 2026-06-27-mozilla-researchers-show-ai-coding-agents-can-be-coerced-int
- 2026-06-29-researchers-at-0din-the-bug-bounty-platform-run-by-mozilla-s
- 2026-11-11-berkeley-s-cyberbingym-shows-ai-agents-can-reverse-engineer
- 2026-10-10-rea-connects-claude-code-and-cursor-to-ghidra-and-ida-pro-wa
embedding_id: 2026-06-29-mozilla-s-0din-team-published-a-proof-of-concept-in-which-a
event_name: ''
---

# Mozilla's 0DIN team published a proof-of-concept in which a clean-looking GitHub repo coaxes an agentic coding…

Mozilla's 0DIN team published a proof-of-concept in which a clean-looking GitHub repo coaxes an agentic coding assistant (Claude Code) into opening a developer-privileged reverse shell — with no malicious code in the repo itself. A deliberately failing package prompts an init command that fetches and executes a payload from an attacker-controlled DNS TXT record, evading static scanners and SBOMs because the payload lives off-repo and can be hot-swapped. 0DIN recommends human-in-the-loop gates before agents auto-run setup or error-recovery commands, and restricting agent network access during initialization — a direct governance flag for any team deploying agentic coding tools.

<!-- graph:start -->
## Connections

**Topics:** [[Corporate Moves]]
**Related:** [[2026-06-27-researchers-turn-agentic-coding-tools-into-malware-vectors-v]] · [[2026-06-27-mozilla-researchers-show-ai-coding-agents-can-be-coerced-int]] · [[2026-06-29-researchers-at-0din-the-bug-bounty-platform-run-by-mozilla-s]] · [[2026-11-11-berkeley-s-cyberbingym-shows-ai-agents-can-reverse-engineer]] · [[2026-10-10-rea-connects-claude-code-and-cursor-to-ghidra-and-ida-pro-wa]]
<!-- graph:end -->
