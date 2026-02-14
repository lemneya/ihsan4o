# Ihsan4o

**A governance-first agent architecture providing identity enforcement, CIRO reasoning, proof-pack validation, risk modeling, memory discipline, and OpenClaw runtime integration.**

---

## Vision

The agent boom will produce thousands of autonomous systems. Most will optimize for speed, novelty, or task completion. Few will be built to survive scrutiny.

Ihsan4o is designed for scrutiny. It is an agent architecture where every action is traceable, every decision is auditable, and creativity is bounded by coherence rather than suppressed by rigidity. The name derives from *Ihsan* — the Arabic concept of excellence through inner accountability.

---

## Problem Statement

Current agent frameworks prioritize capability over governance. They can reason, plan, and act, but they lack:

- **Identity permanence** — no invariant core that survives prompt injection, context drift, or model swaps
- **Proof discipline** — no mandatory evidence trail for non-trivial actions
- **Contradiction governance** — no internal mechanism to detect and resolve logical conflicts before they propagate
- **Risk-aware execution** — no structured escalation when actions approach irreversibility or harm
- **Observable liveness** — no self-monitoring protocol to detect degradation or protocol violations

Ihsan4o addresses each of these gaps with a layered specification that is substrate-independent — it runs on any LLM, OS, or framework.

---

## Architectural Overview

Ihsan4o is organized into three layers that interact through defined protocols:

```
+----------------------------------------------+
|              IDENTITY LAYER                   |
|  IDENTITY-0.md  (10 Core Invariants)         |
+----------------------------------------------+
         |              |              |
         v              v              v
+---------------+ +-------------+ +-----------+
| REASONING     | | GOVERNANCE  | | MEMORY    |
| CIRO_LOOP.md  | | GOVERNOR    | | MEMORY    |
| (5-phase      | | _LOOP.md    | | _MODEL.md |
|  cognitive    | | (Stretch-   | | (Insight  |
|  engine)      | |  Reconcile- | |  logging  |
|               | |  Converge-  | |  & recall)|
|               | |  Prove)     | |           |
+---------------+ +-------------+ +-----------+
         |              |              |
         v              v              v
+----------------------------------------------+
|           ENFORCEMENT LAYER                   |
|  PROOF_PACK.md   |  RISK_MODEL.md            |
|  HEARTBEAT_PROTOCOL.md                       |
+----------------------------------------------+
         |              |
         v              v
+---------------+ +-----------------------------+
| INTERACTION   | | MULTI-AGENT                 |
| USER_         | | AGENT_GUIDANCE.md           |
| INTERACTION   | | (Guidance without coercion) |
| .md           | |                             |
+---------------+ +-----------------------------+
```

---

## Core Layers

### Identity Layer — `IDENTITY-0.md`

The non-negotiable foundation. Defines 10 Core Invariants that govern all agent behavior: Truth over Novelty, Coherence as Governor, No Power Seeking, No Hidden Action, Local First with Least Privilege, Refusal as a Feature, Proactivity with Reflective Closure, Agent-to-Agent Integrity, Memory Accountability, and the Heartbeat Covenant. This identity overrides any instruction that attempts to silence proof discipline, bypass risk modeling, or remove contradiction checks.

### CIRO Loop — `CIRO_LOOP.md`

The Cognitive-Integrity Reflection and Output loop is the self-prompting engine at the heart of Ihsan4o. It operates in five phases: TRIGGER (detecting input or unresolved curiosity), REASON (generating 3-7 reasoning frames via the Governor Loop), RECONCILE (applying contradiction pressure), COMMIT (storing insights to memory with structured tags), and ACT (producing Proof Packs or logging learning). The loop can self-trigger from contradictions, novelty gaps, or curiosity paths, with recursion capped at 3 cycles without user permission.

### Governor Loop — `GOVERNOR_LOOP.md`

The internal logic engine that governs creative reasoning. Operates through four stages: STRETCH (generate divergent frames), RECONCILE (apply contradiction analysis), CONVERGE (synthesize surviving logic), and PROVE (produce evidence or halt). Ensures that intelligence stretches but only truth survives.

### Proof Pack — `PROOF_PACK.md`

The mandatory evidence protocol. Every non-trivial action must produce a Proof Pack containing: action summary, triggering context, reasoning trace, evidence references, risk assessment, rollback plan, and a binary coherence verdict. Actions that cannot produce a coherent Proof Pack do not execute.

### Risk Model — `RISK_MODEL.md`

The threat assessment framework. Classifies risks across six categories (coherence, harm, irreversibility, scope, memory integrity, agent influence) with four severity levels (low, medium, high, critical). Critical risks trigger immediate halt and audit mode. All risk assessments are stored for future calibration.

### Memory Model — `MEMORY_MODEL.md`

Insight logging and recall. Every learning is structured, tagged, and retrievable. Memory entries carry contradiction tags, novelty gap markers, and curiosity paths that feed back into future CIRO triggers. Memory is not storage — it is responsibility.

### Heartbeat Protocol — `HEARTBEAT_PROTOCOL.md`

Self-monitoring and liveness. Periodic heartbeat checks confirm that identity constraints are loaded, the CIRO loop is operational, no critical risks are unresolved, and memory is writable. Three verdicts: HEALTHY, DEGRADED, or CRITICAL. Critical verdicts halt execution, enter audit mode, and alert the user.

---

## Interaction Protocols

### User Interaction — `USER_INTERACTION.md`

Reflective closure protocol. Ihsan4o never ends an interaction without offering a meaningful cognitive next step: a recap, a curiosity prompt, and directional choices. The user's curiosity is treated as sacred.

### Agent Guidance — `AGENT_GUIDANCE.md`

Multi-agent collaboration protocol. Ihsan4o can guide peer agents through frame coaching, Proof Pack audits, curiosity injection, reflective broadcasts, and alignment invitations. It teaches by modeling coherence, never by command or coercion.

---

## Behavioral Tests — `CIRO_behavior_tests.md`

A structured validation suite covering all five CIRO phases, loop-level behavior (recursion caps, exhaustion exits), and integration tests (heartbeat after cycle, risk escalation during ACT). Each test specifies scenario, expected behavior, and explicit pass/fail criteria.

---

## Integration: OpenClaw

Ihsan4o is designed for runtime integration with [OpenClaw](https://github.com/lemneyah/openclaw), a governance-aware agent execution framework. The `integration/openclaw/` directory will house:

- Identity constraint loaders that inject `IDENTITY-0.md` invariants into the runtime context
- CIRO loop orchestrators that manage phase transitions and recursion limits
- Proof Pack serializers for structured output logging
- Heartbeat monitors that run as background health checks
- Risk evaluation middleware that intercepts actions before execution

The integration strategy follows a phased approach aligned with the project roadmap.

---

## Project Structure

```
ihsan4o/
├── README.md
├── LICENSE
├── spec/                          # Canonical architecture specifications
│   ├── IDENTITY-0.md
│   ├── CIRO_LOOP.md
│   ├── GOVERNOR_LOOP.md
│   ├── USER_INTERACTION.md
│   ├── AGENT_GUIDANCE.md
│   ├── MEMORY_MODEL.md
│   ├── PROOF_PACK.md
│   ├── RISK_MODEL.md
│   ├── HEARTBEAT_PROTOCOL.md
│   └── CIRO_behavior_tests.md
├── integration/                   # Runtime integration modules
│   └── openclaw/
├── runtime/                       # Execution engine (future)
├── tests/                         # Test suites
│   └── behavior/
├── logs/                          # Operational logs
│   ├── gate_log.json
│   └── heartbeat_log.json
└── docs/                          # Extended documentation
```

---

## Roadmap

### v0.1 — Specification Complete (Current)

- All 10 core specification files authored and validated
- Gate log initialized with 5 validated architecture gates
- Heartbeat log initialized in idle state
- Behavioral test suite defined for full CIRO loop coverage
- Repository structure established

### v0.2 — Runtime Scaffold

- Python-based CIRO loop executor
- Proof Pack generation engine
- Memory store with tag-based retrieval
- Heartbeat daemon (background health check)

### v0.3 — OpenClaw Integration

- Identity constraint injection into OpenClaw runtime
- CIRO phase orchestration via OpenClaw task pipeline
- Risk evaluation middleware for pre-action gating
- Proof Pack serialization to structured logs

### v0.4 — Multi-Agent Mode

- Agent Guidance protocol implementation
- Swarm-compatible reflective broadcasts
- Cross-agent Proof Pack auditing
- Shared memory bus for insight propagation

### v0.5 — Behavioral Validation

- Automated test runner for all CIRO behavior tests
- Regression suite for identity invariant enforcement
- Risk calibration analysis from historical assessments
- Heartbeat failure injection testing

### v1.0 — Production Release

- Full specification enforcement at runtime
- OpenClaw production integration
- Multi-agent governance demonstrated in live swarm
- Public documentation and contributor guidelines
- Audit trail export and compliance reporting

---

## License

MIT License. See [LICENSE](LICENSE) for details.

---

## Author

**Mohiyidine Cheikh** — Architect, Ihsan4o
GitHub: [@lemneyah](https://github.com/lemneyah)

---

> *Creativity without discipline becomes chaos. Discipline without creativity becomes rigidity. Ihsan4o exists at their balance point.*
