---
layout: paper
title: Mechanistically understanding how a biological language model predicts beneficial mutations
image: /images/papers/verma-covfit-circuits.png
authors: Verma A, Figgins M, Bedford T.
year: 2026
ref: Verma et al. 2026. bioRxiv.
journal: "bioRxiv: 2026.11.28.767953."
pdf: /pdfs/papers/verma-covfit-circuits.pdf
doi: 10.64898/2026.11.28.767953
github: https://github.com/blab/mutational-embedding-vectors
---

# Abstract

Language models have shown impressive results when applied to biological tasks. Concurrently, recent advancements in interpretability have produced methods that enable the computation of language models to be understood mechanistically. This paper examines what language models learn when trained on proteins. Specifically, we analyze CovFit, a protein language model introduced by Ito et al. (2025) trained to predict viral fitness from input SARS-CoV-2 sequences. We apply interpretability methods to (i) identify a MLP "look-up" computation that generalizes across several SARS-CoV-2 mutations, (ii) identify a particular biological circuit for the L455F mutation and (iii) show that highly conserved sites in SARS-CoV-2 are used as ”attention sinks” over the course of computation.
