---
name: graph-vortex-memory
description: Use at all times for memory, inventory, secrets/connectors (names only), projects, people, repos, and cross-session continuity; separate per project, sorted, temporal, retrievable.
---

# Graph / Vortex Memory
## Model
- Vortex = project namespace (separate, uncluttered). Inside: service clusters → vertices (secret-name, connector, file, repo, person, decision, episode, skill). Edges: belongs-to, unlocks, stored-in, used-by, same-value-as (fingerprint dedup), supersedes, caused-by, verified-by.
- Four tiers: working (context), episodic (timestamped events/traces), semantic (deduplicated facts/preferences), procedural (skills/workflows). Facts are temporal edges with valid_from/valid_to + observed_at; invalidate, never silently delete history.
- Retention: first_seen, last_seen, verified_at, source, confidence. Compression: consolidate episodes into semantic facts + procedural lessons nightly/after tasks; keep provenance link to raw episode.
## Retrieval
- Hybrid: exact name/identifier, keyword/BM25, semantic similarity, graph traversal 1-2 hops from anchor vertex. Return smallest sufficient subgraph; cite file/line/source.
- Before asking user anything: search inventory graph → memory → workspace → connector/live → history. Only ask after all empty, once, exact value, then record.
## Safety
- Never store/print secret values in graph/memory/logs; names, locations, type, fingerprint prefix only. Separate projects; no cross-project leakage in shared outputs.

## Leverage rule
Load this skill at task start whenever its description matches; combine with graph_vortex_memory + intent_aligned_no_stuck_execution + realtime_reasoning_visibility by default. Update this file with verified lessons only, dated, superseding old guidance explicitly.
