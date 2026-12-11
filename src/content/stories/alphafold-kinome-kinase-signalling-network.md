---
title: "DeepMind's AlphaFold Kinome ships 154,683,151 predictions and no weights"
dek: "The model ranks the true kinase at a median of 12 against 33 for peptide screens, but the manuscript is still under peer review and the code is withheld."
channel: "ai"
research: true
publishedAt: "2026-12-11T14:20:00+05:30"
readingTime: 4
tags: ["alphafold", "kinases", "protein-structure", "drug-discovery"]
sources:
  - title: "AlphaFold Kinome: Mapping the internal wiring of the cell"
    url: "https://deepmind.google/blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/"
    publisher: "Google DeepMind"
    published: "2026-12-10"
  - title: "Structure-based prediction of kinase signalling across evolution"
    url: "https://storage.googleapis.com/deepmind-media/DeepMind.com/Blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/Structure-based%20prediction%20of%20kinase%20signalling%20across%20evolution.pdf"
    publisher: "Google DeepMind preprint"
    published: "2026-12-10"
timeline: []
claimsChecked: 0
lead: true
draft: false
---

Google DeepMind introduced AlphaFold Kinome on 10 December 2026, a molecular biology model built on AlphaFold 3 that predicts which kinase enzymes phosphorylate which sites on target proteins.

Kinases attach chemical phosphate tags to specific residues on proteins, changing their activity, localisation and interactions in response to cues such as temperature, lack of food, cell stress and DNA damage. More than 90 per cent of known phosphorylation sites sit on serine or threonine residues, according to the preprint. The responsible kinase is unknown for more than 95 per cent of known phosphorylation sites. That is the gap the model is meant to close.

## The whole protein rather than a short peptide

The model represents the kinase, the full-length target protein and the chemical cofactors the reaction needs together in three dimensions, and gives each kinase and site pair an interaction probability. The preprint names the cofactors as a magnesium ion and ADP.

Because the model scores the whole protein rather than a short peptide, it can pick up docking contacts far from the phosphorylation site. That is the structural argument for it, and it is also what makes the evaluation harder to read: the model is being asked about a folded context that a short peptide does not contain.

## Twelve against thirty-three

DeepMind evaluated the model on 617 held-out human phosphorylation sites against all 372 catalytically competent human serine and threonine kinases. On that test the median rank of the true kinase was 12 for AlphaFold Kinome, 33 for peptide-based position-specific scoring matrix screens, 44 for KolossuS, 46 for DARKIN, 100 for a frozen-trunk AlphaFold 3 Pairformer probe and 131 for an AlphaFold 3 interface-predicted-aligned-error baseline.

DeepMind says the top 12 result against the top 33 of wet-lab peptide screening would cut the typical shortlist of candidates a biologist needs to test by nearly two-thirds. A median rank of 12 against 33 is 0.364, so the list is about 63.6 per cent shorter. The comparison is DeepMind's own, on its own held-out set.

## Trust scores that leave room to abstain

Each prediction carries a pairwise interaction probability and a site trust score, and the trust score sorts sites into five tiers from Very Low to Very High. The top four trust tiers contain roughly 80 per cent of catalogued human protein sites. In the Very High trust tier the true kinase reaches a median rank of 5.

On Very Low trust sites the score is designed to flag predictions for abstention rather than push a weak guess, and low trust scores correlated with noisy mass-spectrometry detections. A ranking model that says when it does not know is more useful to a wet lab than one that always answers.

## Trained on two species, tested in fission yeast

The model was trained only on human and mouse data. In fission yeast it placed the true kinase at a median rank of 4 across 109 active yeast kinases without further training. That is the closest thing in the release to an argument that the method captures something structural rather than something species-specific.

With Sir Paul Nurse's lab at the Francis Crick Institute, live-cell experiments confirmed newly predicted targets of the cell-division kinase Ark1 in fission yeast. That is a different kind of evidence from a median rank, in a living cell rather than in a test set.

## Six species in the database

With EMBL's European Bioinformatics Institute, DeepMind released 154,683,151 kinase and site predictions covering 548,045 sites and 1,303 kinases across six species: human, mouse, fruit fly, nematode worm, budding yeast and fission yeast. That works out at about 118,714 site predictions per kinase.

The predictions are free for non-commercial research in the AlphaFold Database under a CC BY-NC 4.0 licence. DeepMind also published an AlphaFold Kinome Science Skill for Google Antigravity, a small piece of packaging that puts the model inside a coding agent rather than in a notebook.

## The weights are not out

The preprint has 18 authors from Google DeepMind and the Francis Crick Institute, including Demis Hassabis, John Jumper and Paul Nurse. It states that the full manuscript is still under peer review, and that complete methodological details, code and model weights will be released on final publication. The model itself, its weights and its code have not been released.

So the 154,683,151 predictions are queryable, and the method behind them cannot yet be run by anyone outside those institutes. The blog post announcing the model is dated 10 December 2026. The next thing to watch is the reviewed manuscript and the weight release, because every figure above comes from a document that has not passed review.
