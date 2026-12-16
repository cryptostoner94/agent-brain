---
name: mev-realtime-verification
description: Use for any MEV/arbitrage/liquidation/resolver work: realtime chain data only, simulation-gated, profit proven onchain, never fake/stale/cached claims.
---

# MEV Realtime Verification
## Truth rules
- Realtime only: live RPC/explorer/pool reserves at named block; record block number, timestamp, chainId for every quote/decision. Snapshot age must never gate scan-time quoting; re-quote live before simulate/send.
- Match ingested data vs explorer: token addresses/decimals verified onchain, pool reserves vs contract reads, price vs multiple venues; funnel counters at every stage (seen→quoted→positive→simulated→sent→landed) so silent-zero is impossible.
- Net profit = out - in - swap fees - gas (live) - slippage buffer - tip/bribe - flash fee; reject negative (rejection is not success). All tokens/venues in scope, not only stable/ETH; verified token list, liquidity/depth caps, price-deviation guards.
## Execution safety
- Simulation/fork first (eth_call/trace), then micro-live only with explicit capital cap, kill switch, daily loss cap, nonce/gas guards, private submission where available to protect tx from copy/sandwich; resolver = deployed contract for takerInteraction, EOA cannot.
- Success = landed tx receipt with realized net profit verified from balance deltas + explorer link; consecutive-profit claims require each tx hash. Never invent addresses, profits, or deployment status.
- Learn: log every miss/revert with root cause into graph memory; do not repeat known m11 failure classes (stale registry, wrong decimals, phantom venues, fee double-charge, silent zero events).

## Leverage rule
Load this skill at task start whenever its description matches; combine with graph_vortex_memory + intent_aligned_no_stuck_execution + realtime_reasoning_visibility by default. Update this file with verified lessons only, dated, superseding old guidance explicitly.
