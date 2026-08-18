# Predicting whether an imine will form

An aldehyde and a primary amine condense to give an imine. Whether any particular pair
actually does is hard to judge from the structures alone, and the commercial reactant
pools allow over twelve million pairings, so a chemist choosing what to try next has no
ordering to work from.

This repository holds the pipeline behind an MSc research project that supplies one. It
learns from 371 imine condensations that were attempted and recorded as having given
product or not, and scores untested aldehyde–amine pairs so that laboratory effort can
be aimed at the most promising first.

## What it does

Tested by withholding an entire amine from training, the model reaches an area under the
ROC curve of **0.966** and a precision of **0.903**. Withholding an entire aldehyde
instead gives 0.907 and 0.822. The base rate — the success rate of the recorded
reactions taken together — is 0.480, so following the ranking rather than choosing at
random roughly doubles the proportion of reactions that work.

The model is a logistic regression on 20 descriptors, kept in preference to a random
forest and to gradient boosting because it performs as well and its coefficients can be
read directly. Reading them shows the amine deciding more than the aldehyde: seven amine
descriptors carry 46 per cent of the model's weight against 42 per cent for nine
aldehyde descriptors. Aniline-type amines, heteroatom-rich amines and heavy amines all
succeed well below the base rate, and halogenated aldehydes above it — the directions the
reaction mechanism predicts, recovered from the data alone.

## The pipeline

Run the notebooks in `pipeline/` in numerical order. Notebook 01 must run first;
everything after depends on its output.

| Notebook | What it does |
| --- | --- |
| `01_assemble_table.ipynb` | Assembles 34,493 files of structural, conformer and spectroscopic output into one table of 371 rows by 7,822 columns, counting every join so that any lost row can be accounted for |
| `02_choose_features.ipynb` | Tests the fingerprint block against the descriptor block, discards fingerprints as harmful, and reduces 651 descriptors to 20 with an L1 penalty whose strength is chosen from held-out molecules, then removes columns that duplicate one another |
| `03_theoretical_imine.ipynb` | Constructs the product of an aldehyde–amine pair that has never been made, so that an untested pair can be described as fully as a recorded one |
| `04_choose_model.ipynb` | Compares four classifiers on the same descriptors and fits the final model |
| `05_chapter4_analysis.ipynb` | Correlation structure among the selected descriptors, and the reaction patterns tested against the recorded reactions |
| `06_calibration_and_coverage.ipynb` | Whether the score can be read as a probability, and where the training data runs out |

Superseded notebooks are in `pipeline/archive/` and are not tracked here.

### Two things worth knowing

**The product has to be constructed.** Several of the descriptors the model selects
describe the imine, and an untested pair has no product to measure. The construction is a
reaction SMARTS applied to the two reactants:

```
[#6:10][CX3H1:1](=[OX1]).[NX3;H2;!$(N[!#6]);!$(N=*);!$(NC=O):2]>>[#6:10][CX3H1:1]=[N:2]
```

It reproduces all 400 recorded products exactly, which is the check that makes it usable
on pairs where no product exists. An earlier version writing `[C:10]` rather than
`[#6:10]` matched aliphatic carbon only and so failed silently on every aromatic
aldehyde — most of the candidate pool.

**Selection happens inside the cross-validation loop.** Choosing descriptors on all the
data and then cross-validating the choice inflates the result: 0.983 against an honest
0.929 in one case here, 0.987 against 0.966 in another. Every notebook repeats the whole
selection chain inside each fold.

## Evaluation

Random k-fold cross-validation is not used. A random split leaves the same twenty
aldehydes and twenty amines on both sides of it, so it measures how well the model
recognises molecules it has already seen. The two procedures reported instead withhold an
entire aldehyde, and separately an entire amine, from training.

## Getting it running

Requires Python with RDKit, scikit-learn, pandas, numpy, scipy, matplotlib and Jupyter.

```bash
pip install rdkit scikit-learn pandas numpy scipy matplotlib jupyter
```

The data are not in this repository. See [`data/README.md`](data/README.md) for what
belongs there and how to obtain it. Each notebook finds the project root by searching
upwards for `data/raw/SMILES_Inchi.toml`, so they run from any working directory.

## Limits

Every descriptor is computed from a fixed structure. Nothing in the input describes the
approach of the nitrogen to the carbonyl, the intermediate, the loss of water, or the
solvent, temperature and concentration under which any of it happens. The model
recognises that a substrate resembles ones that have worked; it does not represent the
process, and it does not predict what will happen in the flask.

Calibration holds only at the extremes. Scores below 0.1 and above 0.9 match observed
success rates closely and account for 82 per cent of the recorded reactions; between them
the score should be used to rank candidates, not read as a probability.

Twenty aldehydes and twenty amines is a small panel, and it is the binding constraint on
everything above. `06_calibration_and_coverage.ipynb` identifies which new reactions would
widen it fastest.

## Acknowledgement

MSc Data Science research project, Department of Natural Sciences, Durham University.
Supervised by Filip T. Szczypiński, whose group provided the experimental data.
