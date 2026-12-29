# Implementation plan

Phases are gated. If a phase fails its exit criterion, stop and reconsider the direction rather than
proceeding — a later phase built on a failed earlier one produces a result nobody can trust.

## Phase 0 — Settle the open decision

The unit of intervention determines everything downstream, and the choice is three-way. Per-layer
sparse autoencoders are the generation this subfield is moving past. Cross-layer transcoders capture
computation that per-layer methods miss by construction. Raw neurons tie with SAEs on circuit
sparsity and faithfulness in language models and are an order of magnitude cheaper to sweep. Any of
the three is defensible as the primary unit, but the choice must be deliberate and the neuron arm
runs regardless.

- [ ] Read ProtoMech and Arora et al. in full and decide the unit: per-layer SAE, cross-layer transcoder, or raw neurons
- [ ] Commit to carrying a raw-neuron arm through the census regardless of the primary unit
- [ ] If per-layer SAE, write the justification that will appear in the paper
- [ ] Confirm which public decomposition weights exist for the chosen unit at the chosen model scale
- [ ] Write `features/` as an adapter so the other option stays reachable without rewriting the tree

**Exit criterion:** the decomposition is fixed and the choice is written down with its reasoning.

## Phase 1 — Task and counterfactual construction

- [ ] Implement masked-marginal log-likelihood-ratio readout at a masked position
- [ ] Implement contact-prediction readout under progressive unmasking
- [ ] Define the counterfactual pair for each task; generate once, freeze, version, never regenerate
- [ ] Verify each task shows a usable output signal before any intervention work

**Exit criterion:** both readouts run end to end on a handful of proteins with frozen pairs on disk.

## Phase 2 — Fold-stratified protein sample

- [ ] Choose the structural classification source and pull fold assignments
- [ ] Sample proteins stratified by fold group, recording sequence-identity bands
- [ ] Compute per-protein model competence: native task performance and perplexity
- [ ] Check that competence is not collinear with fold group; if it is, redesign the splits now

**Exit criterion:** a protein manifest with fold labels and competence scores, splits defined before
any census is run.

## Phase 3 — The census

- [ ] Implement the indirect-effect sweep with one fixed ablation convention
- [ ] Implement a second ablation convention for the robustness check
- [ ] Run the exhaustive sweep on the small model
- [ ] Validate against the published single-protein results as a correctness check
- [ ] Release the census with model-internal effect and biological annotation as separate columns

**Exit criterion:** an exhaustive census that reproduces known results where they overlap.

## Phase 4 — Replication across folds

- [ ] Reproduce the indirect-effect versus activation-magnitude discrepancy across the sample
- [ ] Report it per fold group, not pooled

**Exit criterion:** the discrepancy holds across folds, or is shown not to. Either is reportable.

## Phase 5 — The calibrated screen

- [ ] Implement intervention-free signal families: decoder geometry, activation statistics,
      co-activation structure, direct-readout footprint
- [ ] Fit the predictor and wrap it in conformal prediction intervals
- [ ] Evaluate in-distribution empirical coverage against nominal
- [ ] Report rank correlation alongside, for comparability with prior work

**Exit criterion:** in-distribution coverage is close to nominal. If it is not, the transfer test is
meaningless and the project stops here.

## Phase 6 — The transfer test

- [ ] Calibrate on one fold group, measure coverage on another; repeat across groups
- [ ] Repeat across sequence-identity bands
- [ ] Re-run with competence controlled by stratification and by regression
- [ ] Attribute any degradation: which signal families stop transferring, and is the failure in the
      signal or in the calibration layer
- [ ] State the failure mechanism in domain-neutral terms if it is domain-neutral; this is what
      separates a specialist result from a general one

**Exit criterion:** coverage degradation measured and attributed, with the competence confound ruled
out as the explanation.

## Phase 7 — Robustness

- [ ] Repeat the headline calibration result under the second ablation convention
- [ ] Dormant-pathway check on top-ranked latents
- [ ] Subsampled sweep on the larger model as a scale-transfer check
- [ ] Interventional versus correlational comparison: does the census show anything the established
      concept-alignment protocol does not

**Exit criterion:** the headline result survives both ablation conventions.

## Phase 8 — Write-up

- [ ] Draft with the transfer finding and the census carrying the weight, not the calibration method
- [ ] Dataset documentation, including the separation of model-internal and biological columns
- [ ] Release census, frozen counterfactual pairs, and code

## Compute notes

The small-model census is the affordable part and the reason the project is feasible at all. The
larger-model subsample is the expensive part and is a check, not a result. Budget accordingly; the
census breadth in Phase 2 is set by available compute rather than by ambition.
