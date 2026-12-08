---
title: "System Identification for Systems Biology"
excerpt: "Non-linear system identification methodology with applications to biolocial systems"
sidebar:
    - title: "Type"
      text: "Postdoc project"
    - title: "Responsibilities"
      text: "Lead researcher, conceptualization, data processing, methodology, analysis, writing"
order: 4
---
![image](/assets/images/ADAMSINDy_overview.png)

We developed ADAM-SINDy to discover compact, interpretable equations from time-series data. The method starts with a library of candidate terms and uses the Adam optimizer to learn 
both the coefficient of each term and any nonlinear parameters within it. A sparsity penalty favors equations with fewer terms. For systems biology, we extended the workflow to incorporate 
known processes such as protein decay, then refit and rank candidate models using the Akaike information criterion.

We tested the extended method on a multiscale melanoma model that links intracellular signaling to changes in drug-sensitive, differentiated, and resistant cell populations under BRAF 
inhibition. From finely sampled, noise-free synthetic time courses, the method recovered all terms in the benchmark equations, including those that couple protein signaling to cell behavior. 
Recovery declined with coarser sampling, showing how the timing of measurements affects which interactions the method can identify.

The full publication, Data-driven system identification in cancer systems biology: A multiscale modeling approach to melanoma, is available [here](https://doi.org/10.1016/j.cmpb.2026.109511). 
The ADAM-SINDy method is available [here](https://doi.org/10.1103/dwkk-5g2h).

Check out the [GitHub!](https://github.com/cchristenson2/MelanomaID)
