---
name: self-healing-agent
description: Use at all times when any task, tool, service, model, deploy, or agent fails, stalls, drifts, or returns stale/wrong output; repair, verify, and learn without pushing work to the user.
---

# Self-Healing Agent
## Loop: Detect → Diagnose → Repair → Verify → Remember → Prevent
1. Detect with evidence: exact error, exit code, HTTP status, log line, timestamp, affected surface. Never call a key/model/service dead from one surface (401 on REST may be wrong endpoint/auth/header — verify correct official route first).
2. Diagnose root cause, not symptom: check inventory/memory/workspace/connectors/live source before asking user; read full official docs for the exact component; compare last-known-good state, recent changes, config/env names (never values), versions, quotas, rate limits.
3. Repair smallest reversible change first; backup config; one variable at a time; parallelize independent checks via subagents; keep user data/secrets safe — safety is agent responsibility, never ask user to revoke as first move.
4. Verify by interacting with the thing itself (live call, UI 200, test prompt reply, tx receipt, health endpoint), not status alone. 85% rule: do not share fix/claim until >=85% success probability with evidence; pass with proof or fail with exact error.
5. Remember: write Reflexion-style lesson (trigger, root cause, fix, verification, prevention) to memory/skill; Voyager-style: crystallize verified procedure into reusable skill/script only after it works; version it, note superseded lessons.
6. Prevent: watchdog/health check, alert only on action-needed, auto-relaunch known-safe components, circuit-breaker on repeated failure, rollback path documented.
## Anti-patterns
- No trial-and-error on user's machine, no repeated restarts, no declaring missing/impossible before exhausting routes, no generic excuses, no stale/cached claims.
- Self-refine max bounded iterations with external evaluator (tests/logs/live probe), never self-grade alone.

## Leverage rule
Load this skill at task start whenever its description matches; combine with graph_vortex_memory + intent_aligned_no_stuck_execution + realtime_reasoning_visibility by default. Update this file with verified lessons only, dated, superseding old guidance explicitly.
