# TroubleShell — Living roadmap

**Reviewed:** 2026-12-06. Directional snapshot, not a delivery promise or authorization to execute. GitHub issues track actionable work; newer approved decisions supersede older proposals. Verify branch and implementation evidence before claiming completion.

## Responsibility

Human-controlled terminal troubleshooting assistant, independent of chat interface and agent identity. AI proposes commands; operator explicitly decides execution.

## Current state

Standalone GTK/VTE 0.2 terminal works according to repository documentation. Middleware direction is not shipped.

## Next direction

Define terminal/session adapter and reconcile contributor guidance (#2); implement optional middleware/Ysparr integration (#3). Preserve ordered output, redaction, explicit execution approval and independent client support.

## Open issue references

- [#3 — Phase 2: Implement terminal middleware and optional Ysparr integration](https://github.com/azwarners/TroubleShell/issues/3)
- [#2 — Phase 1: Define terminal/session adapter and reconcile contributor guidance](https://github.com/azwarners/TroubleShell/issues/2)
- [#1 — TroubleShell next architecture: terminal integration independent of chat client and agent](https://github.com/azwarners/TroubleShell/issues/1)

## Maintenance

Update this overview when ownership, implementation status or direction changes. Keep the README concise, preserve detailed design documents, and mark superseded plans rather than silently treating them as current.
