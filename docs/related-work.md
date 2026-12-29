# Related work

Condensed. Full citations and the reasoning behind the gap statement are in `proposal.md`.

## Interpretable features in pLMs — done

Sparse autoencoders on ESM-2 recover thousands of interpretable features (binding sites, structural
motifs, functional domains), and sparse features are more interpretable than ESM2 neurons across all
tested layers. Public SAEs exist at 8M and 650M. The question of whether sparse features beat
individual neurons is closed.

## Causal circuits in pLMs — done, narrowly

Indirect-effect ranking compared against activation-difference ranking in ESM-2 650M, concluding that
activation magnitude does not necessarily reflect causal importance — on one protein, one detailed
layer, two representative mutation pairs. A second framework uses SAE latents as units of
intervention for contact prediction, on two proteins and the first three layers. Cross-layer
transcoders learn sparse latents jointly across layers and recover 82–89% of ESM2 performance on
family classification and function prediction, explicitly motivated by the claim that per-layer
methods miss cross-layer computation; the same group has extended this to a generative protein model.

## The statistical machinery — done, in other domains

Bounded attribution error via a false-negative confidence bound. Learned error correction from a
pilot of exact measurements, with no per-estimate intervals and sparse features named as future work.
Anytime-valid confidence sequences on interventional fidelity, addressing estimation rather than
identification. Coverage guarantees on neuron explanations that are entirely correlational, with no
ablation or patching. Pre-intervention prediction of steering side effects, reporting rank
correlation and explicitly not predicting attribution faithfulness, finding method-level but not
mechanism-level transfer.

## Benchmarking mechanistic explanations — done

A mature two-track benchmark with fixed counterfactual pairs, normalized faithfulness metrics, public
leaderboards and a private test set, covering only large language models and naming other modalities
as future work. Ground truth by construction exists via semi-synthetic transformers with known
circuits.

## Constraints

Circuit faithfulness scores are highly sensitive to ablation methodology. Subspace patching can
create the variable it appears to localize by activating a dormant pathway.

## The gap

- No exhaustive causal-effect census exists for any protein language model.
- No calibration work exists in protein language models at all.
- Calibration transfer under biologically structured distribution shift is unstudied in any domain.
- The established pLM evaluation protocol is correlational; there is no interventional counterpart.
