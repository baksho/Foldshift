# FoldShift

**Calibrated causal-effect screening for protein language model features — and whether it survives a change of fold.**

Inside ESM-2 sit sparse latent features. For any latent you can ask a cheap question (what do its
activation statistics and decoder geometry look like — free) or an expensive one (how much does the
model's output move when you ablate it — the true causal effect, one intervention per latent).

Published work has established that the cheap answer is a poor substitute for the expensive one.
This project asks the two questions nobody has asked:

1. Can the cheap answer stand in for the expensive one **with honest error bars** — intervals whose
   stated confidence means what it says?
2. Does that calibration **survive a shift in protein structural fold**, or does the screen silently
   over-trust itself on unfamiliar protein families?

## Status

Planning. No experiments run. See [`docs/implementation-plan.md`](docs/implementation-plan.md) for the
task list and [`docs/proposal.md`](docs/proposal.md) for the full proposal and related work.

## Outputs this project aims to produce

- An **exhaustive causal-effect census** on a small protein language model — a census rather than an
  estimate, which does not currently exist for any pLM.
- A **calibrated screen** mapping intervention-free signals to causal-effect intervals, evaluated by
  empirical coverage rather than rank correlation.
- A **transfer result**: whether that calibration holds across structural fold groups once
  per-protein model competence is controlled.

## Repository layout

```
docs/          proposal, implementation plan, related work
src/foldshift/
  data/        protein sampling, fold stratification, counterfactual pair construction
  features/    decomposition adapters (per-layer SAE, cross-layer transcoder)
  census/      exhaustive indirect-effect sweep
  signals/     intervention-free predictors
  calibration/ conformal intervals and coverage evaluation
  eval/        competence controls, transfer splits, degradation attribution
configs/       experiment configs
scripts/       entry points for sweeps and analysis
tests/         unit tests
notebooks/     exploration only, nothing load-bearing
results/       gitignored outputs
```

## License

TBD.
