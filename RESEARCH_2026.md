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
