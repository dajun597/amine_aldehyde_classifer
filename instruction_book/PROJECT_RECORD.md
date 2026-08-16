# Project record — decisions, corrections and verified numbers

Written 2026-08-16. This is the working record behind the dissertation: what was decided, what was
found wrong and fixed, and where every number in the text comes from. Read it alongside
`INSTRUCTION_BOOK.md`, which describes how to run the pipeline and how to write the report.

---

## 1. How the project structure changed, and why

The design was reorganised three times. The final one is the only one that should be written up; the
earlier two survive only in `pipeline/archive/`.

| Version | Shape | Why it was abandoned |
|---|---|---|
| Four rounds (R1–R4) | reactant screening → assembly → model interrogation → expert rules | the screening was an opaque filter; nothing about it could be tested |
| Two variable groups (S1–S5) | expert variables + descriptors, fitted together | the "expert variables" turned out to duplicate RDKit descriptors almost entirely |
| **Five steps (01–04)** | **files → table → choose features → build imine → choose model** | **current** |

The decisive objection to the first two was the same, and it is worth remembering: **do not write with
hindsight.** An early draft justified constructing a theoretical imine by saying the model needs imine
descriptors — but at that point in the narrative the model has not been fitted and nobody knows what
it needs. The correct order is: fit the model, observe that imine descriptors survive selection, then
note that an untested pair has no product, and only then construct one.

---

## 2. Errors found and corrected

These matter more than the results; several would have gone into the dissertation as facts.

**The reaction SMARTS never fired on aromatic aldehydes.** The original pattern was
`[C:10][C:1](=O).[N:2] >> [C:10][C:1]=[N:2]`. In SMARTS an upper-case `C` matches an *aliphatic*
carbon only, so `[C:10]` requires the atom next to the carbonyl to be aliphatic — which in an aryl
aldehyde it is not. The pattern produced a product for 20 of 400 recorded pairings and got none of
them right. Since the candidate pool is aryl or heteroaryl by construction, the generator would have
returned nothing for essentially the whole pool. The corrected pattern reproduces all 400 exactly.

**Selection leakage, twice.** Screening columns by their association with the outcome, or keeping the
better-correlated member of a pair, uses the outcome of the very molecule later held out. The first
time this produced 0.983 where the honest figure was 0.929; the second time 0.984 where the honest
figure was 0.951. Rule: *every* selection step goes inside the cross-validation loop.

**Reporting two different feature sets under one name.** "Descriptors + expert" was quoted as both
0.896 and 0.908 because one run de-duplicated columns and the other did not. Fix: fix a convention
and re-run everything under it.

**One corrupted source row.** `SMILES_Inchi.toml` stores, under key `MGNFGAYZLHKHIA-UHFFFAOYSA-N`, a
molecule of 144 Da where `imines.toml` records one of 305 Da for the same key. Found by checking the
mass balance imine = aldehyde + amine − 18.01 on every row: 370 of 371 pass.

**The expert variables were almost all duplicates.** Of 52 hand-defined variables, 16 duplicate the
hand-picked 42 descriptors and **48 duplicate something in the full 651-descriptor block**. Only four
were genuinely new (per-element oxygen, sulfur and nitrogen counts). They were eventually dropped
altogether, because the Lasso finds equivalent information in the 651 by itself.

---

## 3. Verified numbers, and where they come from

Every figure below is reproduced by `pipeline/`. Anything not listed here should be re-derived, not
quoted from memory.

### Source data (`01_assemble_table`)
- 440 molecules: 20 aldehydes, 20 amines, 400 imines. 34,493 files, 1,577 conformer directories.
- Outcomes: 373 attempted reactions, **193 zero and 180 above zero**; non-zero values 2–100, median
  79.5, only 66 distinct values — the reason the outcome is treated as two classes.
- Assembly: 400 pairings → 398 parse → joined to outcomes → **371 rows × 7,822 columns**.
- Reactant pools: 16,026 aldehydes, 56,268 amines.

### Choosing features (`02_choose_features`)
Fingerprint block, used whole, 2,048 bits per molecule:

| Feature block | Columns | Aldehyde AUC | Amine AUC |
|---|---|---|---|
| fingerprints only | 6,144 | 0.903 | 0.873 |
| descriptors + fingerprints | 6,795 | 0.898 | 0.911 |
| **descriptors only** | **651** | **0.916** | **0.937** |

Adding fingerprints makes the model worse on both splits. They were removed.

Lasso sweep, selection repeated inside every fold. Chosen: **C = 0.15, 26 descriptors per fold**
(24 when fitted on all the data), the highest average of the two leave-one-out results.

| C | Kept | Aldehyde AUC | Amine AUC | Average |
|---|---|---|---|---|
| 0.05 | 12 | 0.889 | 0.905 | 0.897 |
| **0.15** | **26** | **0.911** | 0.961 | **0.936** |
| 0.50 | 35 | 0.897 | 0.967 | 0.932 |
| 2.00 | 60 | 0.868 | 0.941 | 0.904 |

Under-fitting at C = 0.05 shows as recall 0.697; over-fitting above C = 0.5 shows as the aldehyde AUC
falling from 0.911 to 0.868 and precision from 0.920 to 0.790.

### Theoretical imine (`03_theoretical_imine`)
Corrected pattern applied to all 400 recorded pairings: **400 produced a product, 400 matched by
InChIKey, none produced more than one.**

### Choosing the model (`04_choose_model`)

| Model | Aldehyde AUC | Amine AUC | Amine precision | Average AUC |
|---|---|---|---|---|
| **Logistic regression** | 0.907 | **0.966** | **0.903** | **0.937** |
| Random forest | **0.924** | 0.934 | 0.857 | 0.929 |
| Gradient boosting | 0.918 | 0.931 | 0.828 | 0.924 |
| Support vector machine | 0.890 | 0.946 | 0.893 | 0.918 |

Not a clean sweep: the tree models win on the aldehyde split. Logistic regression wins on the amine
split, on the average, and gives readable coefficients.

### Final coefficients (Chapter 4 input)
24 descriptors. Weight by molecule: **amine 46.4 % on 9 descriptors, aldehyde 42.4 % on 11, imine
11.1 % on 4** — so the amine carries more weight using fewer descriptors (mean |coefficient| 0.80
against 0.60). The single largest coefficient is nevertheless an aldehyde one.

Chemically readable coefficients, which are the ones to build any argument on:

| Descriptor | Coefficient | Reading |
|---|---|---|
| `amine_fr_aniline`, `amine_fr_ArN` | −1.17 | aniline-type nitrogen; lone pair delocalised into the ring, poor nucleophile |
| `amine_NumHeteroatoms` | −0.77 | electron-withdrawing neighbours leave the nitrogen electron-poor |
| `aldehyde_FractionCSP3` | −0.63 | sp3-rich aldehydes lack conjugative stabilisation |
| `aldehyde_fr_halogen` | +0.59 | halogens withdraw electrons, making the carbonyl carbon more electrophilic |

**Caution.** Most of the 24 are VSA-family descriptors (`SlogP_VSA1`, `SMR_VSA10`, `PEOE_VSA4`,
`EState_VSA10`). These bin atomic surface area by some property and sum it; they are statistically
useful but have no one-sentence chemical reading. Do not invent explanations for them. That they
dominate the selected set is itself worth stating as a limitation.

---

## 4. Things checked and found to be false alarms

- **The 651-descriptor result is not unstable.** Suspected because it was the only block where the
  amine split beat the aldehyde split. Checked across four penalties: per-fold standard deviation
  0.061–0.079, all 40 fits converged, and it is *more* stable than the 94-column set (0.077–0.116).
- **The 42-descriptor set never "dropped" to 0.875.** It gives 0.875 in three independent runs. The
  higher number remembered was random five-fold cross-validation, 0.963.

---

## 5. Facts that shape what can be claimed

- The 371 reactions come from **40 distinct molecules** in a near-complete 20 × 20 grid. Leaving one
  amine out withholds one of twenty, not one of hundreds.
- Random five-fold cross-validation is meaningless here and was removed from the dissertation. A
  held-out reaction shares both reactants with the training folds, so it measures interpolation
  within a known panel. It also fails to separate feature sets: all eight combinations landed between
  0.960 and 0.973, against a five-times-wider spread under leave-one-amine-out.
- Predicting a new aldehyde is easier than predicting a new amine in six of eight feature blocks.
- Structures absent from all 371 reactions — amide, epoxide, terminal alkyne, thiol, Michael
  acceptor, second ketone — cannot be given a coefficient. They belong in an applicability-domain
  check, not in the model.
