# AGENTS.md

Runtime rules for agents working in this repository. Purpose and constraints are in
[INTENT.md](INTENT.md); architecture and where to find things are in
[CONTEXT.md](CONTEXT.md). Read those two before substantive work.

## Work tracking

- **Sole work tracker:** Backlog.md CLI. Data lives in `backlog/`. Identifiers are
  `TASK-nnn`; milestones are `M0`–`M5`; decisions are `decision-nnn`.
- Start with `backlog agent-instructions`; use `backlog <command> --help` for options.
- Change tasks, milestones, decisions and documents through the `backlog` CLI only.
  Never edit files under `backlog/` by hand.
- A task exists before substantive edits. New work found along the way becomes a
  new task, not extra scope.
- No `PLAN.md`, `ROADMAP.md`, `PROJECT.md` or handwritten backlog file may act as a
  live authority. `docs/plan.md` is a dated planning record being retired (TASK-032).

## Git

- **Integration branch:** `main`. **Repository pattern:** single-package repository
  (RP-04 style: one branch and one pull request per task).
- Branch from a clean, current `main`; name the branch with the task id.
- No force-push, no history rewriting. Synchronise with `main` before review.
- Commit at coherent checkpoints and push; leave no unexplained modified or
  untracked files at a pause or hand-off.
- A task is Done only after its change is merged to `main` and verified there.
- Known deviation, tracked in TASK-033: work up to 2026-12-30 accumulated on one
  branch and tasks were closed before integration.

## Verification

```bash
python -m pytest tests/ -q                 # must pass before any commit that touches src/ or tests/
python scripts/crosscheck_original.py --seconds 5   # needs GNU Octave and the source cache
python scripts/refs.py verify              # cached sources match recorded checksums
```

- An optimisation is accepted only if the oracle equivalence tests still pass.
- Tolerances are loosened only with a written root cause (docs/testing.md).
- Numbers in README, docs and commit messages come from a recorded run under
  `benchmarks/records/` (docs/policies.md).

## Sources and scope

- Cite only sources recorded in `references/manifest.jsonl`. Records with
  `opened: false` are leads, not evidence.
- Copyrighted material stays in the git-ignored `references/cache/`; rebuild it
  with `python scripts/refs.py fetch`. Never commit `spnet.m` or any copy of it.
- This repository owns models, plasticity, simulation engines, virtual circuits,
  experiments, tests and performance. The research framework, strategic roadmap
  and literature synthesis belong to the WBE repository: cross-link, do not duplicate.

## Applicable procedures (owner's Notion workspace)

- SOP: Tracked Work and Git Change Integration — whenever code, tests,
  configuration, integrated docs or the tracker change. Its bounded-autonomy rule
  is in Adaptive Agentic Software Delivery §12; a milestone evaluation is a
  decision point, not an automatic wait.
- Draft SOP: Repository Hygiene Cleanup — when the checkout has mixed, dirty or
  unexplained state.
- Standard: AXON Project Control-Plane Artefact Model — for the roles of README,
  AGENTS, INTENT, CONTEXT and the tracker.

## Releases and deployment

None. There is no deployment, release pipeline or CI yet (TASK-005).
