# Research — Advanced Self-Healing Agents, Memory, Skills (checked 2026-12-16)

Scope: official docs, papers, reputable web only. No dark web / illicit sources.

## Agent Skills standard
- Anthropic introduced Agent Skills Oct 2025, open standard Dec 2025 (agentskills.io); SKILL.md = YAML name+description + Markdown body, optional scripts/references/assets. Progressive disclosure: ~100 tokens metadata always, body <5k tokens on trigger, resources on demand. Description is the trigger — vague/overlapping descriptions cause missed/wrong loads.
  Sources: https://theaiengineering.com/articles/agent-skills ; https://safeguard.sh/resources/blog/agent-skills-explained-skill-md-format-progressive-disclosure-and-how-to-vet-third-party-skills ; https://aitanyan.com/wiki/concepts/agent-skills/

## Self-improving / self-healing agents
- Reflexion (Shinn et al., NeurIPS 2023, arXiv:2303.11366): verbal self-reflection stored in episodic memory, no weight update; gains depend on evaluator quality.
- Self-Refine (Madaan et al., arXiv:2303.17651): iterative feedback/rewrite, bounded iterations, weak on pure maths/small models.
- Voyager (Wang et al., arXiv:2305.16291): executable skill library indexed by embedding, automatic curriculum, environment feedback; skills compound — and so do mistakes, needs review/versioning/rollback.
- Generative Agents (Park et al., arXiv:2304.03442): memory stream + periodic reflection.
- Synthesis: https://safeguard.sh/resources/blog/self-improving-ai-agents-explained-reflection-skill-libraries-and-memory ; https://haozhe-xing.github.io/agent_learning/en/chapter_self_evolution/02_self_evolution_agent.html

## Memory architectures
- Taxonomy converged 2025-2026: working / episodic / semantic / procedural.
- Letta (MemGPT): OS-style hierarchical memory, in-context blocks + archival + recall log, agent edits own memory.
- Zep/Graphiti: bi-temporal knowledge graph, facts as edges with validity windows, invalidated not deleted, hybrid semantic+keyword+graph retrieval.
- Mem0: extracted facts, vector+BM25+entity, lightweight layer. Cognee: schema-validated graph pipelines.
  Sources: https://www.llms.blog/posts/agent-memory-frameworks-in-production-comparing-mem0-letta-zep-graphiti-and-cognee-architecture-entity-extraction-temporal-graph-indexing-and-serving-economics ; https://infranodus.com/docs/llm-memory-tools-comparison ; https://zylos.ai/research/2026-04-05-ai-agent-memory-architectures-persistent-knowledge/ ; https://drydock.si/guides/ai-agent-memory-mem0-vs-letta-vs-zep

## Applied here
Skills created encode: Reflexion lessons + Voyager crystallization + external-evaluator verification; vortex graph = project namespaces + temporal edges (Graphiti) + four-tier memory (Letta/Mem0 taxonomy); progressive-disclosure SKILL.md format; watchdog/rollback/circuit-breaker self-healing; realtime visibility + intent alignment; MEV realtime verification (live reserves, funnel counters, simulation gate, realized-profit proof).

## Addendum — deep research agent (2026-12-16)
- Agent Skills spec (updated 2026-08-04): https://agentskills.io/specification — name matches directory, description=trigger, progressive disclosure, references one level deep.
- MCP architecture: https://modelcontextprotocol.io/docs/draft/learn/architecture — Tools/Resources/Prompts, elicitation, progress/notifications, subscriptions.
- Anthropic Building Effective Agents: workflows vs agents, prompt chaining/routing/parallelization/orchestrator-workers/evaluator-optimizer.
- LangGraph checkpointers: https://docs.langchain.com/oss/javascript/langgraph/checkpointers — super-step snapshots, resume/time-travel, pending writes preserved.
- Zep temporal KG arXiv:2501.13956 https://arxiv.org/html/2501.13956 — episode/semantic/community tiers, bi-temporal edges, invalidation not deletion. Note: "vortex" is our typed hub pattern, not an external standard.
- Letta sleep-time compute: https://www.letta.com/blog/sleep-time-compute/ — async consolidation off latency path.
- OpenAI Agents SDK HITL: https://openai.github.io/openai-agents-js/guides/human-in-the-loop/ — needsApproval interruptions, fail-closed malformed args, serialized RunState resume.
- Intent science arXiv:2604.25000 — intent compilation, closure gaps, delegation envelope.
- MEV: Flashbots mev_simBundle https://docs.flashbots.net/flashbots-mev-share/searchers/debugging ; Tenderly bundle simulation block semantics https://docs.tenderly.co/node-rpc/guides/simulate-bundle-json-rpc ; 1inch Fusion intent/Dutch auction/resolver https://help.1inch.com/en/articles/6796085-what-is-1inch-fusion-and-how-does-it-work
