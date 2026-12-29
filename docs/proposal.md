# Causal faithfulness screening in protein language models

Final consolidated proposal, replacing the original ProteinLens plan. One paper, one claim, one released artifact.

## 1. The idea

Inside ESM-2 sit sparse latent features. For any latent you can ask two questions. The cheap question is what its activation statistics and decoder geometry look like, which costs nothing. The expensive question is how much the model's output actually moves when you ablate it, which is its true causal effect and costs an intervention per latent. Published work has established that the cheap answer is a poor substitute for the expensive one. Nobody has asked whether the cheap answer can stand in for the expensive one *with honest error bars*, or whether such a substitution keeps working when you move to a structurally unfamiliar protein.

**Main line.** Build a complete census of expensive answers on a small protein language model, where an exhaustive sweep is a census rather than an estimate. Fit a predictor from cheap signals to causal effect, and evaluate it as a calibrated predictor rather than a ranking: its stated confidence must mean what it says. Release the census as a dataset with fixed counterfactual pairs.

**The branch.** The decisive experiment is a transfer test. Calibrate the predictor on one structural fold group, then test on another. If a 90% interval still contains the true effect about 90% of the time, the screen transfers. If coverage collapses to something like 55%, the screen silently over-trusts itself on unfamiliar protein families, and anyone using cheap attribution to pick latents in a new family is being misled without knowing it. The first outcome is a modest true result. The second is a warning to the field and the stronger paper. Evidence from language models, where the screening procedure generalized but no single predictor signature did, suggests the second is the likelier outcome.

## 2. Primary research question

Can the causal importance of a sparse latent in a protein language model be predicted from intervention-free signals with calibrated uncertainty, and does that calibration survive a shift in protein structural fold?

The measurable form: empirical coverage of conformal prediction intervals for causal effect magnitude, in distribution and across fold groups, with per-protein model competence controlled.

## 3. Secondary research questions

- Does the discrepancy between activation magnitude and measured causal importance, established on one and two proteins respectively, hold across a fold-stratified sample of proteins? This is the replication both prior causal studies name as their own next step.
- Do raw neurons match sparse latents as a basis for causal explanation in a protein language model, at matched intervention budget, measured by circuit size and recovery? The language-model result predicts they tie; this is a directional prediction the census can confirm or refute as a by-product, since it runs both arms anyway.
- When calibration degrades out of fold, which families of cheap signal stop transferring, and does the failure sit in the signal or in the calibration layer?
- How many interventions does a calibrated screen save, at matched error tolerance, against running sequential confidence sequences directly or against budgeted attribution correction?
- Does interventional evaluation reveal anything that the established correlational concept-alignment protocol does not?

## 4. Related work

### Already done: interpretable features in protein language models

Sparse autoencoders trained on ESM-2 embeddings yield thousands of interpretable features covering binding sites, structural motifs and functional domains ([Simon & Zou 2025](https://doi.org/10.1038/s41592-025-02836-7), not read in full). Sparse features are more interpretable than ESM2 neurons across all tested layers ([Gujral et al. 2025](https://doi.org/10.1073/pnas.2506316122), not read in full).

Those are annotation-alignment claims, not causal ones, and an earlier draft of this document wrongly treated them as settling whether sparse features are a better basis for causal explanation. The causal comparison has been made, in language models, and it went against SAEs: MLP neurons are as sparse a feature basis as SAEs, neuron-basis circuits reach similar faithfulness and completeness using a similar number of features, and the authors recommend that future SAE work include a neuron-basis baseline ([Arora et al. 2026](https://doi.org/10.48550/arXiv.2601.22594), not read in full). The causal-variable track of the benchmark below found the same, with SAE and PCA features generally not beating plain neurons. The comparison has not been run in a protein language model, which leaves a narrow opening, but the prior from language models is that neurons tie.

### Already done: causal circuits in protein language models

Indirect-effect ranking of SAE latent-token nodes in ESM-2 650M, compared against activation-difference ranking, with the conclusion that activation magnitude does not necessarily reflect causal importance ([Mohanty et al. 2026](https://doi.org/10.64898/2026.08.28.747907), not read in full). Indirect-effect circuits resolved about 88% of cases against about 15% for activation-difference ranking. Limited to one model, one protein, one detailed SAE layer, two representative mutation pairs.

A causal circuit-discovery framework using SAE latents as units of intervention, with contact prediction as the behaviour, on two proteins and the first three SAE layers ([Rojas et al. 2025](https://doi.org/10.1101/2025.08.22.671739), not read in full; DOI taken from the preprint's own page and not independently confirmed).

Cross-layer transcoders that learn sparse latents jointly across layers, recovering 82 to 89 percent of original ESM2 performance on protein family classification and function prediction, motivated explicitly by the claim that existing methods treat each layer independently and so miss cross-layer computation ([Tsui et al. 2026](https://doi.org/10.48550/arXiv.2602.12026), not read in full). The same group has extended this to a generative protein model ([Tsui et al., ProGenMech](https://doi.org/10.48550/arXiv.2606.16044), not read in full). This is an active group publishing serially in exactly this subfield, at main-track venues.

### Already done: attribution-method comparison in a protein language model, at input level

An epitope-grounded residue-level benchmark for attribution faithfulness in protein allergenicity models, testing integrated gradients, occlusion, attention weights, grad-times-input and SmoothGrad-IG across frozen ESM-2, a multi-task ESM-2 variant and DeepPlantAllergy, finding that classification-head explanation signals did not significantly exceed random in alignment with annotated epitopes, while integrated gradients passed a functional masking test ([Mahmud et al. 2026](https://doi.org/10.48550/arXiv.2606.22181), not read in full). Its stated conceptual contribution separates model faithfulness, meaning the highlighted residues causally influence the prediction, from biological faithfulness, meaning they coincide with annotated sites. That is the same distinction this proposal treats as a design requirement, already published in this domain, so it is a citation to engage with rather than a point to introduce. Two things keep an opening: the comparison is at the input-residue level rather than over internal units, and it runs on fine-tuned classification heads rather than native readouts.

### Already done: the statistical machinery, in other domains

Attribution patching as a prefilter with real patching for verification, plus a diagnostic yielding an upper confidence bound on the largest missed false negative ([Kramár et al. 2024](https://doi.org/10.48550/arXiv.2403.00745)). Not a per-node interval and not a calibrated probability; assumes approximate additivity and normality.

Learning attribution-patching error structure from a small pilot of exact measurements and correcting unmeasured estimates, cutting mean absolute error by 17 to 26 percent on large models, with no per-estimate intervals and no coverage claim, and naming sparse features as future work ([Zhang et al. 2026](https://doi.org/10.48550/arXiv.2610.27393)).

Anytime-valid confidence sequences on interventional fidelity scores, with coverage validated empirically and 10 to 30 fold sample reductions, on an MNIST network and GPT-2 attention heads; explicitly addresses estimation rather than identification and does not certify mechanistic truth ([Asiaee 2026](https://doi.org/10.48550/arXiv.2607.08349)).

Generalization bounds and bootstrap concept prediction sets with coverage guarantees for neuron explanations, but entirely correlational with no ablation or patching anywhere, on vision models ([Yan et al. 2025](https://doi.org/10.48550/arXiv.2512.18092)).

Prediction of SAE steering stability and collateral spread from intervention-free statistics, reporting rank correlation with no calibration or prediction intervals, and finding method-level but not mechanism-level transfer ([Duan 2026](https://doi.org/10.48550/arXiv.2606.08365)).

### Already done: benchmarking mechanistic explanations

A mature benchmark with circuit-localization and causal-variable tracks, fixed counterfactual pairs, normalized faithfulness metrics, public leaderboards, a submission portal and a private test set ([Mueller et al. 2025](https://doi.org/10.48550/arXiv.2504.13151)); it covers only large language models and names other modalities as future work. Ground truth by construction exists via semi-synthetic transformers with known circuits ([Gupta et al. 2024](https://doi.org/10.48550/arXiv.2407.14494), not read in full). So the original ProteinCausalBench premise, that quantitative comparison of mechanistic explanations has not been built, does not hold in general.

### Constraints on any version of this work

Circuit faithfulness scores are highly sensitive to ablation methodology, so published scores reflect researcher choices as well as the circuit ([Miller et al. 2024](https://doi.org/10.48550/arXiv.2407.08734), not read in full). Subspace patching can create the variable it appears to localize by activating a dormant pathway ([Makelov et al. 2023](https://doi.org/10.48550/arXiv.2311.17030), not read in full).

### The gap this work closes

Three things, stated narrowly because that is what the evidence supports.

No exhaustive causal-effect census exists for any protein language model. Every published pLM causal study estimates on a handful of proteins.

No calibration work exists in protein language models at all. The statistical machinery above has touched language and vision models only, and the pLM causal studies carry no uncertainty on circuit membership.

Calibration transfer under biologically structured distribution shift has not been studied in any domain. Proteins supply a shift structure, in fold class, family and sequence-identity band, that language tasks cannot easily provide.

The established pLM evaluation protocol, matching features against Swiss-Prot annotations over hundreds of concepts, is correlational. The one interventional attribution comparison in this domain works at input-residue level on fine-tuned heads; no comparison exists over internal units against measured causal effect.

## 5. Design requirements that decide whether it works

**Control model competence per protein.** Fold class is entangled with how well the model handles the family: rare folds have shallower homology. If coverage degrades out of fold, the dull explanation is that the model is simply worse there. Stratify or regress out native task performance and per-protein perplexity, designed into the splits from the start. Without this the headline claim does not survive review.

**Attribute degradation, do not merely report it.** Which signal families stop transferring, and whether the failure is in the signal or the calibration, separates a result from an anecdote.

**Fix and report the ablation convention**, and show the calibration result holds under at least two conventions.

**Check top-ranked latents for dormant pathways.**

**Keep model-internal effect and biological annotation as separate columns** in the released data, with separate documentation, or users will average them.

**Generate counterfactual pairs once** and ship them fixed, never regenerated per method.

## 6. Scope, compute and cuts

Anchor on ESM-2-8M, where published SAEs exist and an exhaustive sweep is affordable, with a subsampled ESM-2-650M sweep as the transfer check. Tasks are the two that prior work has shown support clean intervention: masked-marginal likelihood ratio at a masked position, and contact prediction under progressive unmasking. Protein family classification is not usable, because unrelated proteins of different lengths admit no well-defined position correspondence for patching, and a classification head would mean interpreting your own head rather than the model.

**Open decision, now three-way.** The unit of intervention can be per-layer SAE latents, cross-layer transcoder latents, or raw neurons. Per-layer SAEs are the generation this subfield is moving past; cross-layer transcoders capture computation per-layer methods miss by construction; raw neurons are now an evidenced, far cheaper basis that ties with SAEs on faithfulness in language models. Whichever is chosen as the primary unit, the census should carry a neuron arm, both because reviewers will ask and because a neuron basis in ESM-2 650M is roughly a thousand units per layer against tens of thousands of SAE latents, which directly relieves the compute constraint.

**Cut:** SAE training. The fine-tuned classification head. Multi-model scope at the outset. The toolkit framing. The leaderboard, submission portal, and the word benchmark in the title.

## 7. Venue

**Best fit: MLBio**, the joint meeting of Machine Learning in Computational Biology and Machine Learning in Structural Biology, next edition 2027. Location, dates and call for papers are not yet announced; the organisers direct people to the MLBio Google Group. This is a protein-ML audience that would care about pLM interpretability on its own terms, which matters because the contribution is domain-specific.

**Secondary: BlackboxNLP**, co-located with EMNLP, which carries mechanistic interpretability and meta-evaluation of analysis methods among its topics and runs a special track of up to six pages for papers reproducing established interpretability results. The census and fold-stratified replication fit that track almost exactly. The cost is audience fit: it is an NLP workshop, and a protein paper sits off-centre there even though ESM-2 is a masked language model.

If the transfer result is strong and the competence control is airtight, the work targets a main-track submission instead, and the ICML precedent in this exact subfield shows that is attainable.

## 8. Risks

The calibration method itself is the weakest part of the contribution, since the cheap-estimator-with-error-structure slot is occupied; the paper's weight must sit on the transfer finding and the census. Findings on an 8M model may not carry to 650M. A clean null needs the competence control to be believable at all. An unattributed collapse is an anecdote. The attribution-patching groups name sparse features as their next target, and an active protein-circuits group is publishing serially in this subfield, so the broad space is contested; the calibration and transfer question is the part nobody is currently racing.
