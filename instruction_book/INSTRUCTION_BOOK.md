# Instruction book

How the project is laid out, how to run it, and how the dissertation is to be written. Companion to
`PROJECT_RECORD.md`, which holds the decisions, the corrections and the verified numbers.

---

## 1. The project in five steps

The dissertation and the code follow the same five steps, in the order the work was actually done.
Nothing may be justified by a result that has not yet appeared.

| Step | Section | Notebook | What it does |
|---|---|---|---|
| 1 | 3.1 | `01_assemble_table` | describe the source files: 440 molecules, 34,493 files, 373 outcomes |
| 2 | 3.2 | `01_assemble_table` | join them into one table, 371 rows × 7,822 columns |
| 3 | 3.3 | `02_choose_features` | decide which columns to keep: fingerprints out, Lasso down to 26 descriptors |
| 4 | 3.4 | `03_theoretical_imine` | four kept descriptors describe the imine, so build one for untested pairs |
| 5 | 3.5 | `04_choose_model` | four models on the same descriptors; keep logistic regression |

Chapter 4 then reads the fitted model: coefficients, collinearity, reaction patterns, and the
chemistry behind them. Chapter 5 concludes.

## 2. Running it

```
pipeline/01_assemble_table.ipynb        →  data/processed/R2a_ml_ready_with_ir.csv
pipeline/02_choose_features.ipynb       →  outputs/CH3_table3_feature_blocks.csv
                                           outputs/CH3_table4_penalty_sweep.csv
                                           outputs/CH3_selected_descriptors.csv
                                           figures/main/M_penalty_sweep.png
pipeline/03_theoretical_imine.ipynb     →  outputs/CH3_imine_construction_check.csv
pipeline/04_choose_model.ipynb          →  outputs/CH3_table5_model_comparison.csv
                                           outputs/CH4_final_coefficients.csv
```

Run them in order. Each finds the project root by looking for `data/raw/SMILES_Inchi.toml`, so the
working directory does not matter. The conformer tree is too large to sit in the repository and is
read from `dissertation/MH_siteaware_pipeline/MH-ald_am_imine_explorer`; override with the
`COMPUTATIONAL_DATA_ROOT` environment variable if it moves.

Superseded notebooks are in `pipeline/archive/`. They belong to two earlier designs and their numbers
do **not** match the dissertation. Do not quote from them.

## 3. Rules that must not be broken

**Every selection step goes inside the cross-validation loop.** Screening columns by their
association with the outcome, or keeping the better member of a correlated pair, both consult the
answer. Doing either outside the loop inflated results by 0.05 and 0.03 on two separate occasions.

**Validate by withholding molecules, not reactions.** Leave-one-aldehyde-out and leave-one-amine-out.
Random five-fold cross-validation is not used anywhere: with a 20 × 20 grid a held-out reaction shares
both reactants with the training folds, so it measures interpolation within a panel the model already
knows, and it cannot tell feature sets apart.

**Report all four measures.** Area under the curve, accuracy, precision and recall, for both splits.
Precision alone hides under-fitting; the twelve-descriptor model reaches precision 0.954 with recall
0.697.

**Treat a fingerprint as one block.** An individual bit is one position in a hashed code. Selecting
bits by how well they predict is meaningless and leaks.

**Check row counts across every join**, and check the mass balance imine = aldehyde + amine − 18.01 on
every row. The second found a corrupted source entry.

**Do not explain a VSA descriptor.** Most of the 24 selected descriptors are VSA-family. They are
statistically useful and chemically opaque. Build arguments on the handful that can be read —
`fr_aniline`, `fr_ArN`, `NumHeteroatoms`, `FractionCSP3`, `fr_halogen` — and state the rest as a
limitation.

## 4. How to write it

The three exemplar dissertations in the project folder (Korte, Libertiny, Tsui) set the standard.
Tsui's structure is closest to this project: data in its own chapter, methodology step by step,
results in the same order as the methodology, then discussion, then conclusion.

**Each section takes four beats, in this order.** What this step does. The background needed to
follow it. Why it was done this way. What came out, and how that leads to the next step.

**Start with the fact.** No "before X could be done it was necessary to Y", no "this section will
describe". The first sentence of 3.1 is *The raw dataset consists of calculated data for 440
molecules* — not a sentence about datasets in general.

**Narrate in the order the work happened.** The commonest failure in drafting this report was writing
with hindsight: justifying a step by a result that appears three sections later. If a reason is not
yet available at that point in the story, the step is in the wrong place.

**Say what you did before you say what you found.** Not "the fingerprints do not help" followed by a
table, but "three separate models were fitted and each put through both leave-one-out procedures",
then the table, then what it shows.

**Write it out.** No abbreviations for things a reader might not hold in their head —
*leave-one-amine-out cross-validation*, not an acronym; *molecular weight*, not MW. No abstract
summarising: say which columns were removed and how many remain, not "the data was processed".

**Keep figures free of prose.** Short caption, explanation in the body. Do not hide argument inside a
diagram.

**Do not overclaim.** Where a check passed on twenty simple molecules, say so and say what it does not
cover. The construction rule reproduces 400 recorded products exactly *and* could still fail on an
unusual structure; both halves belong in the text.

## 5. Where things are

```
data/raw/            the three index files, the outcome table, the reactant pools
data/processed/      the assembled table
pipeline/            the four notebooks, in order
pipeline/archive/    two superseded designs; ignore
outputs/             every calculated result, prefixed by the chapter that uses it
figures/main/        generated figures
figures/used_in_dissertation/   the subset actually placed in the report
instruction_book/    this file and PROJECT_RECORD.md
removed_from_dissertation.txt   material cut during restructuring
```

Draft versions: `v8` is the four-round structure, `v9` the two-group structure, `v10` the current
five-step one. Chapters 1 and 2 have been carried through unchanged and still contain the author's
own `[EXPAND]` and `[WRITE]` markers.

## 6. What is left to do

- Chapter 4: coefficients and what they mean, the collinearity heat map, the reaction patterns
  restated on the 24 selected descriptors, and the chemistry behind them.
- Chapter 5: conclusions, limitations, future work, rewritten against the final Chapters 3 and 4.
- Rebuild the list of figures and tables at the front; it still lists the v9 entries.
- Chapters 1 and 2 remain the author's to finish.
