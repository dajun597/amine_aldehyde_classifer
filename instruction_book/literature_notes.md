# Literature notes

These are **reference candidates**, not a finished literature review. Metadata
was checked against official project pages, JMLR/JOSS, or Crossref on
2026-07-27. The dissertation author should confirm the required citation style
and read each cited work before using it to support a substantive claim.

The maintained copies also live under `dissertation/references/`.

## Imine chemistry

- Layer (1963) is a foundational review candidate for imine chemistry.
- Saggiomo and Lüning (2009) is relevant to reversibility and water effects in
  imine formation. It must not be used to imply that this project's proposed
  aldehyde/amine pairs are experimentally successful.
- The theoretical imines in this project are computational structures used for
  descriptor generation and QC, not confirmed products.

## Cheminformatics and modelling

- Cite the exact RDKit release used for regenerated results. The primary
  retained environment reports RDKit 2026.03.4; the nested legacy environment
  reports 2026.03.2.
- Pedregosa et al. (2011) is the primary scikit-learn software citation.
- UMAP belongs only in historical/supplementary descriptive context; the main
  argument should rely on explicit descriptor ranges and nearest-neighbour
  evidence, consistent with the current V5 presentation.

## Score interpretation

- The project did not perform an independent calibration analysis. Therefore
  Logistic Regression outputs are reported as **uncalibrated ranking values**,
  not experimental probabilities.
- Niculescu-Mizil and Caruana (2005), together with the scikit-learn calibration
  guide, provides background for why classifier scores require calibration
  evidence before direct probability interpretation.

## Required follow-up

1. Add the original dataset/source publication if one exists.
2. Add supplier/SDS references only for exact purchased compounds and suppliers.
3. Add the dissertation's marking criteria and supervisor-recommended sources.
4. Resolve any institution-specific rules for citing software and AI-assisted
   curation.
