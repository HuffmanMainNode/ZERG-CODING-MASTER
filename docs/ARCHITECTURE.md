# Ecosystem Architecture

## Design boundary

The ecosystem consists of independently usable tools connected through versioned interfaces. No repository requires a hosted Zerg service. Local operation is the default; network access is opt-in and controlled by the integrating runtime.

## Control flow

Human intent -> intent normalization -> task graph -> resource admission -> isolated worker execution -> event capture -> artifact review -> independent verification -> human acceptance -> archival checkpoint.

## Trust boundaries

- Human: sets intent, approval policy, and resource ceilings.
- Orchestrator: schedules work but cannot silently elevate worker permissions.
- Worker: operates only within its task contract.
- Tool: external tools and retrieved content are untrusted inputs.
- Integration: changes enter shared project state only through review gates.
- Archive: corrections are linked records, not silent rewrites.

## Interoperability

Prefer established standards where appropriate: MCP for tool connectivity, A2A for agent communication, and OpenTelemetry for telemetry. Zerg-specific schemas define engineering semantics rather than replacing generic transport standards.

## Release rule

No feature is "implemented" merely because it appears on a roadmap. Capability status must identify behavior, tests run, limitations, and unverified claims.