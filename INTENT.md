# INTENT.md

> **Status: draft for owner confirmation (TASK-031).** Written on 2026-12-30 from
> the owner's stated requests in the project's working sessions. Nothing here is
> binding until the owner confirms or corrects it.

## Objective

Build an efficient, scalable and scientifically disciplined simulator of spiking
neural networks with biologically grounded plasticity, as the model and simulation
workstream of the WBE research programme.

## Desired outcomes

1. A faithful, verified replication of Izhikevich's spiking network with
   spike-timing-dependent plasticity (`spnet`).
2. A plasticity framework that supports Hebbian learning beyond pair STDP:
   short-term plasticity and neuromodulator-gated rules.
3. A virtual Aplysia withdrawal-reflex circuit that reproduces Kandel's core
   learning experiments in simulation: habituation, sensitization and classical
   conditioning, each compared with published measurements.
4. An architecture that scales from a laptop CPU to rented GPUs when a measured
   need exists.

## Health measures

- Every result is reproducible from a recorded command and seed.
- Every number published in the repository traces to a recorded run.
- Every cited source is in the reference manifest and marked opened or unopened.
- The fast kernel matches the reference transcription exactly.

## Constraints

- Correct before fast. Nothing is claimed that was not measured.
- CPU first; GPU work only on a measured shortfall.
- Token and compute cost matter: prefer the cheapest capable model and machine.
- No copyrighted source material is committed to this public repository.
- Implementation lives here; research framing, roadmap and literature synthesis
  live in the WBE repository.

## Decision autonomy

Agents may, without asking: implement, test and document within an existing task;
create tasks for discovered work; record measurements; commit and push to a task
branch.

Agents must ask the owner before: changing the reference model or a milestone's
goal; changing the licence; changing a cloud environment or credentials; opening
or merging a pull request where authority is reserved; moving material between
this repository and WBE; any action that raises an approval prompt.

## Stop rules

- Stop and report when a validation result contradicts a published one and the
  cause is not understood.
- Stop when a source needed for a requirement cannot be opened.
- Stop when work would cross into the WBE repository's remit.
