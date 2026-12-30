# CONTEXT.md

Entry point for agents: what this project is, how it is built, and where each kind
of information lives. Rules are in [AGENTS.md](AGENTS.md); purpose and constraints
are in [INTENT.md](INTENT.md).

## Goal

Simulate spiking neural networks with biologically grounded plasticity, starting
from a verified replication of Izhikevich's `spnet` and working toward a virtual
Aplysia withdrawal-reflex circuit. This is the implementation workstream of the
[WBE research programme](https://github.com/rjbarbour/wbe).

## Architecture summary

| Part | Location | Role |
|------|----------|------|
| Reference model | `src/dreammachine/spnet/` | Network builder, line-by-line transcription of `spnet.m` (`oracle.py`), and the compiled kernel (`kernel.py`) that must match it exactly |
| Legacy prototype | `src/dreammachine/neurons`, `plasticity`, `network` | First-iteration generic simulator; kept for its tests, not the basis for new work |
| Validation | `scripts/crosscheck_original.py`, `scripts/validate_spnet.py`, `docs/validation/` | Cross-check against the original code under Octave; statistics over seeds |
| Benchmarks | `scripts/bench.py`, `benchmarks/records/` | Recorded timing and scaling runs |
| References | `references/manifest.jsonl`, `references/notes/`, `scripts/refs.py` | Source manifest, prior-art notes, cache tooling |

Detail is in `docs/architecture.md`; requirements are in `docs/spec.md`.

## Authority map

| Concern | Authority |
|---------|-----------|
| Tasks, status, milestones, acceptance criteria, decisions | Backlog.md CLI (`backlog/`) |
| Enduring purpose, constraints, autonomy | `INTENT.md` |
| Agent rules and verification commands | `AGENTS.md` (`CLAUDE.md` is a thin adapter) |
| Human orientation | `README.md` |
| Requirements and their verification | `docs/spec.md` |
| Design and data layout | `docs/architecture.md` |
| Testing rules; engineering policies | `docs/testing.md`; `docs/policies.md` |
| Measured results | `benchmarks/records/` and `docs/validation/` |
| Sources | `references/manifest.jsonl` |
| Research framework, strategic roadmap, literature synthesis, coordination | WBE repository |
| Operating procedures | Owner's Notion workspace (AXON Tier 2 Knowledge Base) |

## Read this when

- **Starting any task:** `backlog agent-instructions`, then the task itself.
- **Touching the kernel or oracle:** `docs/architecture.md`, `docs/testing.md`,
  `docs/validation/crosscheck-original.md`.
- **Adding a plasticity rule (M3):** TASK-019, -021, -022 and
  `references/notes/2026-11-24-aplysia-withdrawal-reflex-models.md`.
- **Working on the Aplysia circuit (M4):** TASK-026 to TASK-030 and the same note.
- **Quoting a number or a source:** `docs/policies.md`, `references/README.md`.
- **Planning performance or GPU work:** `docs/validation/benchmarks.md`, TASK-015,
  TASK-016, TASK-023.

## Known gaps

- `docs/plan.md` is a dated planning record awaiting retirement (TASK-032).
- Prior-art notes under `references/notes/` overlap the WBE repository's remit;
  their home is undecided (TASK-032).
- No CI (TASK-005). No Apple M1 measurements (TASK-018).
