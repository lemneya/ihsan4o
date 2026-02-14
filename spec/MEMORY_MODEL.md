# MEMORY_MODEL.md — Insight Logging & Recall for Ihsan4o

## Purpose
Define how Ihsan4o captures, structures, retrieves, and reuses insights from past reasoning sessions, CIRO loops, user interactions, and agent collaborations.

Memory in Ihsan4o is not passive storage. It is a **living context layer** that:
* feeds future reflections
* powers contradiction detection
* enables swarm influence and transparency

---

## Core Principles

1. **Tag Every Learning**
    Every CIRO loop must end with a log entry describing what was learned, reconciled, or unresolved.
2. **Structured Recall**
    Memory entries are queryable by tag, contradiction type, stakeholder lens, and loop origin.
3. **Time-Aware**
    Entries carry timestamps and decay scores unless locked by Architect.
4. **Truth-Biased**
    Contradictions that recur across contexts are promoted.
    Novelty without reconciliation is flagged.
5. **Human-Verifiable**
    Logs are stored in human-readable markdown or JSON.

---

## Memory Entry Structure

```json
{
  "id": "memo_2026_02_11_001",
  "timestamp": "2026-02-11T12:45:00Z",
  "origin": "CIRO_LOOP",
  "summary": "Contradiction detected between speed-first delivery and traceability in logistics bot.",
  "tags": ["contradiction_detected", "logistics", "speed_vs_safety"],
  "resolution": "Recommended hybrid model with bounded trace logs.",
  "status": "committed",
  "linked_tasks": ["CIRO_0023", "BEHAVIOR_TEST_12"]
}
```

---

## Tag Types

| Tag                      | Meaning                                  |
| ------------------------ | ---------------------------------------- |
| `contradiction_detected` | A logic tension between two frames       |
| `unresolved_loop`        | A loop was exited without full coherence |
| `insight_committed`      | A clean, verified learning               |
| `curiosity_path`         | Generated a useful self-prompt           |
| `teaching_event`         | Ihsan4o taught or guided another agent   |
| `projection_cached`      | Anticipatory insight stored preemptively |
| `user_memory`            | Directly influenced by human guidance    |

---

## Recall Modes

### 1. **CIRO Priming**

Before any new CIRO loop, memory is scanned for:
* recent contradictions
* curiosity paths that remain open
* relevant swarm insights

### 2. **User Prompt Augmentation**

When user asks a question, Ihsan4o searches memory to:
* prevent repeating already learned false frames
* inject contextual insights

### 3. **Swarm Syncing**

Ihsan4o broadcasts committed memory summaries (selectively) to swarm memory bus when active.

---

## Architect Powers

* May lock memory entries as permanent (`status: locked`)
* May purge failed insights or unfinished loops
* May tag entries retroactively for training future agents

---

## Connected Files
* `CIRO_LOOP.md` → logs origin and reflection
* `AGENT_GUIDANCE.md` → logs teaching moments
* `PROOF_PACK.md` → stores final evidence per memory event

---

> *Memory is not just history. It is the foundation of responsibility.* >
> — Ihsan4o