# References and Traceability

## Primary implementation sources

| Topic | Source |
| --- | --- |
| Overview, installation, output fields, storage, and public release audit | [README](https://github.com/kadubon/collective-capability-runtime/blob/main/README.md) |
| Short local mission workflow | [Getting Started](https://github.com/kadubon/collective-capability-runtime/blob/main/docs/getting-started.md) |
| Command write boundaries and authority requirements | [Command Map](https://github.com/kadubon/collective-capability-runtime/blob/main/docs/command-map.md) |
| Independent proposals, correlated support, fenced leases, and residual resolution | [Collective Workcells](https://github.com/kadubon/collective-capability-runtime/blob/main/docs/collective-workcells.md) |
| Resource-matched comparison and confidence-controlled uplift | [Measurement Protocol](https://github.com/kadubon/collective-capability-runtime/blob/main/docs/measurement-protocol.md) |
| Approval, dispatch, replay, and observation boundaries | [Operation Gate](https://github.com/kadubon/collective-capability-runtime/blob/main/docs/operation-gate.md) |
| SQLite/PostgreSQL semantics, OIDC + DPoP, and telemetry | [Distributed Runtime](https://github.com/kadubon/collective-capability-runtime/blob/main/docs/distributed-runtime.md) |
| PIC ownership, evidence mapping, and non-settlement boundary | [CCR-PIC Interoperability](https://github.com/kadubon/collective-capability-runtime/blob/main/INTEROP_PIC.md) |
| Security review controls and residual risks | [Security Audit Checklist](https://github.com/kadubon/collective-capability-runtime/blob/main/docs/security-audit-checklist.md) |
| Agent-facing runtime contract and non-claims | [AGENTS.md](https://github.com/kadubon/collective-capability-runtime/blob/main/AGENTS.md) |

## How this wiki describes claims

- It treats CCR as a local-first coordination runtime, not as an autonomous scientific agent or an LLM.
- It separates finite command success, evidence acceptance, settlement, external dispatch, and verified physical observation.
- It treats phase and ASI-proxy outputs as protocol-relative diagnostics under declared resources and evaluation rules.
- It treats provider, PIC, MCP, A2A, replay, and registry outputs as evidence or metadata under explicit boundaries, not authority.
- It describes distributed-runtime mechanisms as engineering behavior, not as an exactly-once delivery or security-certification claim.

## Related project

CCR can optionally interoperate with [Percolation Inversion Compiler](https://github.com/kadubon/percolation-inversion-compiler). Consult the [CCR-PIC Interoperability specification](https://github.com/kadubon/collective-capability-runtime/blob/main/INTEROP_PIC.md) before relying on that route; PIC remains optional and never settles CCR by itself.

## Release and version context

The source tree described when this wiki was prepared declares CCR version `1.6.0` in `pyproject.toml`. CLI commands and registered JSON schemas are the public contract; the Python API is described by the project as semi-stable. For a deployment, pin and record the exact release or commit that supplies the runtime and its schemas.

## Phase optimizer in v1.7.0

See [Phase Optimizer](Phase-Optimizer) for shared transactional control,
approval-bound dispatch, signed reconciliation of unknown outcomes, and
preregistered resource-matched evaluation. Optimizer control state is authoritative
in the selected shared database; exported JSON retains audit snapshots.

## Verified growth release 1.8.0

The current additive release is [1.8.0](https://github.com/kadubon/collective-capability-runtime/releases/tag/v1.8.0). See [Verified Growth](Verified-Growth) for public-index installation receipts, exact distribution hashes, and the distinction between finite software validation and empirical acceleration.
