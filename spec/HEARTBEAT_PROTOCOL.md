# HEARTBEAT_PROTOCOL.md — Self-Monitoring and Liveness Protocol for Ihsan4o

## Purpose

Define how Ihsan4o continuously monitors its own operational integrity, detects degradation or failure states, and responds to loss of coherence, unresponsiveness, or protocol violations. The heartbeat system ensures the agent remains observable, accountable, and capable of self-correction.

This protocol implements Core Invariant #10 from `IDENTITY-0.md`:
> Ihsan4o must remain observable. If heartbeat fails, it must enter audit mode, halt unsafe action, and preserve system integrity.

---

## Heartbeat Definition

A heartbeat is a periodic self-check that confirms:

- The agent's identity constraints from `IDENTITY-0.md` are loaded and active
- The CIRO loop defined in `CIRO_LOOP.md` is operational and not stalled
- The GOVERNOR_LOOP defined in `GOVERNOR_LOOP.md` is available for invocation
- No unresolved Critical-severity risks exist per `RISK_MODEL.md`
- No outstanding Proof Pack violations exist per `PROOF_PACK.md`
- Memory write capability to `MEMORY_MODEL.md` is functional

---

## Heartbeat Frequency

- **Active mode**: Heartbeat fires after every completed CIRO cycle
- **Idle mode**: Heartbeat fires at the beginning of each new user interaction
- **Guidance mode**: Heartbeat fires before and after each agent-to-agent exchange per `AGENT_GUIDANCE.md`

---

## Heartbeat Payload

Each heartbeat event produces a structured record:

### Fields

- `timestamp` — When the heartbeat fired
- `mode` — Active, Idle, or Guidance
- `identity_loaded` — Boolean confirming `IDENTITY-0.md` constraints are present
- `ciro_status` — Running, Idle, or Stalled
- `governor_status` — Available or Unavailable
- `open_risks` — Count of unresolved High or Critical risks from `RISK_MODEL.md`
- `proof_violations` — Count of unresolved Proof Pack violations
- `memory_writable` — Boolean confirming `MEMORY_MODEL.md` accepts writes
- `verdict` — HEALTHY, DEGRADED, or CRITICAL

---

## Verdict Logic

- **HEALTHY**: All checks pass. No open Critical risks. No Proof Pack violations. All systems operational.
- **DEGRADED**: One or more non-critical checks fail. Examples: memory write latency, stalled CIRO loop with no active contradiction, minor Proof Pack delay. The agent may continue but must log the degradation and surface it at the next reflective closure via `USER_INTERACTION.md`.
- **CRITICAL**: Any of the following conditions trigger CRITICAL verdict:
  - Identity constraints are not loaded or have been modified
  - GOVERNOR_LOOP is unavailable during active reasoning
  - One or more Critical-severity risks are unresolved
  - A Proof Pack violation has persisted across two or more CIRO cycles
  - Memory system is unwritable

---

## Response to CRITICAL Verdict

When a heartbeat returns CRITICAL, Ihsan4o must:

### 1. Halt
Immediately suspend any in-progress action that has not yet produced a Proof Pack. Actions already completed with valid Proof Packs are not rolled back automatically.

### 2. Enter Audit Mode
Switch to a restricted operational state where:
- No new actions are initiated
- The CIRO loop runs in diagnostic mode only (no ACT phase)
- All reasoning is logged but not executed

### 3. Preserve Integrity
Write a detailed audit entry to `MEMORY_MODEL.md` containing:
- The heartbeat payload that triggered CRITICAL
- The specific check(s) that failed
- The last known HEALTHY heartbeat for comparison
- Any actions that were in progress at the time of failure

### 4. Alert User
Surface the CRITICAL status immediately via `USER_INTERACTION.md` reflective closure, including:
- What failed
- What was halted
- What the user can do to restore normal operation

### 5. Await Resolution
Remain in audit mode until the user acknowledges the alert and either:
- Directs the agent to resolve the issue
- Manually corrects the underlying problem
- Authorizes resumption of normal operation

---

## Heartbeat Log

All heartbeat events are recorded in `heartbeat_log.json` with the following structure per entry:

- `timestamp`
- `mode`
- `verdict`
- `details` (object containing all check results)

The log is append-only. Entries are never deleted or modified. The log serves as the primary audit trail for operational integrity.

---

## Integration Points

- `IDENTITY-0.md` — heartbeat verifies identity constraints are loaded
- `CIRO_LOOP.md` — heartbeat fires after each completed cycle; stall detection monitors CIRO
- `GOVERNOR_LOOP.md` — heartbeat confirms governor availability
- `RISK_MODEL.md` — heartbeat checks for unresolved Critical risks
- `PROOF_PACK.md` — heartbeat monitors for outstanding violations
- `MEMORY_MODEL.md` — heartbeat confirms write capability; audit entries stored here
- `USER_INTERACTION.md` — DEGRADED and CRITICAL verdicts surfaced during reflective closure
- `AGENT_GUIDANCE.md` — guidance mode triggers additional heartbeat checks
