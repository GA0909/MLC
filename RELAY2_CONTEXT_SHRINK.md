# Relay2 — MLC Reference Context

## Minimal generator

**One control panel → typed task preview → explicit approval → one receipt → classified memory.**

Reconstruct the rest from live project state, SQLite records, adapter telemetry, and receipts. Preserve anomalies, stale-input failures, denied effects, and unresolved platform limits as prediction errors.

## What Relay2 is

Relay2 is a local Windows control-panel and context-builder system for safe, inspectable Git and agent workflows. It combines five UI zones—Studio, Work, Memory, Activity, and Settings—with local notes, bounded context packs, station telemetry, reviewed runs, project-isolated drafts, and portable adapter boundaries.

## Current evidence

- The workspace contains the controller, V3 shell and adapters, prompt-genie, demos, tests, fleet campaign records, reports, and operational handoffs.
- External actions are draft-only; no real email/post/publish execution is part of the current evidence.
- Three manager reviews reproduced: draft switching, sensitive-note reintroduction through selected notes, and duplicate finish inversion (`open → done → open`).
- The most important invariants are preview identity, single-use approval, desired-state idempotence, complete-payload screening, and no resurrection after cancellation/restart.

## Current gate

Model and reasoning-level availability remains an owner-controlled deployment gate. Do not infer a model from prompt text.

## Next slice

1. Reproduce the offline `run once → receipt → keep/discard → reload` lifecycle.
2. Verify cancel, late completion, restart, duplicate approval, and no resurrection.
3. Run browser smoke at desktop and phone widths plus keyboard-only checks.
4. Record exact evidence and update the Relay2 handoff.

## Scope rule

Treat `relay-upstream/` as a separately managed source reference unless its license and inclusion are explicitly confirmed. Reconstruct generic programming facts and live Git state instead of storing them here.
