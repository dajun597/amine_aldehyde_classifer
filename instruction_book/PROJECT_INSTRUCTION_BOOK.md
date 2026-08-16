# Imine Formation Feasibility Prediction — Project Instruction Book

## Rebuilt 2026-08-13

---

## 1. Project Overview

This project predicts whether imine formation reactions between aldehydes and primary amines will succeed or fail, using computational molecular descriptors and machine learning. The approach is **site-aware** — it considers the specific structural features of each reactant and the theoretical imine product.

### Core Research Question

> Can we predict imine reaction success (binary: yield > 0 vs yield = 0) using RDKit molecular descriptors of the aldehyde, amine, and theoretical imine product?

---

## 2. Pipeline Stages (10 Notebooks)

### Notebook 01: Load SMILES & Mapping (`01_load_smiles_mapping.ipynb`)
- Reads `SMILES_Inchi.toml` — a mapping of InChIKeys to SMILES for all molecules (aldehydes, amines, imines)
- Validates SMILES using RDKit (`Chem.MolFromSmiles`)
- Canonicalizes SMILES
- Outputs: `smiles_master_table.csv`

### Notebook 02: Generate RDKit Features (`02_generate_rdkit_features.ipynb`)
- Reads `smiles_master_table.csv`
- Calculates 208 RDKit descriptors for each molecule (all `Descriptors.descList`)
- Generates 2048-bit Morgan fingerprints (radius=2)
- Reads `imines.toml` — mapping of imine InChIKeys to their aldehyde + amine precursors
- Builds reaction table: imine ↔ aldehyde ↔ amine
- Merges descriptors by molecule class (imine_X, aldehyde_X, amine_X)
- Outputs: `rdkit_descriptors.csv`, `morgan_fingerprints_2048.csv`, `reaction_rdkit_descriptors.csv`, `reaction_morgan_fingerprints_2048.csv`, `imine_reaction_mapping.csv`, `reaction_fingerprints_descriptors.csv`

### Notebook 03: 3D Geometry & IR Feature Merge (`03_3d_geometry_ir_features.ipynb`)
- Reads CREST/xTB computational chemistry outputs from `aldehyde/`, `amine/`, `imine/` directories (organized by InChIKey)
- Extracts 3D structural features from conformer directories (PROP/TMPCONF*):
  - Atomic charges
  - Wiberg bond orders (WBO)
  - IR vibrational spectrum bins (0–4000 cm⁻¹, 20 cm⁻¹ bin width = 200 bins)
- Extracts outer-level features: CREST energies, outer charges, outer WBO, outer IR
- Uses top-3 conformers by Boltzmann population
- Merges with `mono_imine_outcome.tsv` (experimental labels: `value` = conversion yield)
- Creates `success` binary label: `value > 0` → 1, `value = 0` → 0
- Drops raw WBO position columns (not comparable across molecules)
- Outputs: `reaction_features_final.csv`, `ml_ready_with_ir.csv`, `ml_ready_without_ir.csv`, `ml_ready_dataset_clean.csv`

### Notebook 04: Machine Learning — IR Comparison (`04_ml_ir_comparison.ipynb`)
- Compares models with vs without IR features
- Three modelling tasks:
  1. Direct regression on `value` (Ridge, ElasticNet, PLS, SVR, XGBoost)
  2. Stage 1: Binary classification — reaction success (`value > 0`)
  3. Stage 2: Regression on successful reactions only
- 80/20 train/test split, `random_state=42`
- Outputs: `ml_results_direct_regression.csv`, `ml_results_success_classification.csv`, `ml_results_success_only_regression.csv`

### Notebook 05: Classification Feature Engineering (`05_classification_feature_engineering.ipynb`)
- Selects 14 key RDKit descriptors per molecule type (42 total: 14 amine + 14 aldehyde + 14 imine)
- Selected descriptors: MolWt, HeavyAtomCount, ExactMolWt, TPSA, MolLogP, MolMR, NumHDonors, NumHAcceptors, NumRotatableBonds, RingCount, NumAromaticRings, FractionCSP3, NumHeteroatoms, NumValenceElectrons
- Filters Morgan fingerprints: VarianceThreshold(0.01), keeps top 300 by variance
- Creates IR region features: groups 200-bin IR into 200-cm⁻¹ regions (sum + max)
- Outputs: `ml_classification_interpretable.csv`

### Notebook 06: Classification Exploratory (`06_classification_exploratory.ipynb`)
- Trains descriptor-only Logistic Regression
- Compares: Logistic Regression, Random Forest, Gradient Boosting, SVM RBF
- Leave-one-amine-out and leave-one-aldehyde-out cross-validation
- Feature ablation: Descriptors only, +FP, +FP+IR
- Reactant-only vs imine-only vs reactants+imine comparison
- Mann-Whitney U tests for descriptor significance
- PCA visualisation of amine chemical space
- Identifies best/worst amines and aldehydes by success rate
- **Primary model: Logistic Regression with 42 descriptors** (AUC ~0.88)

### Notebook 07a: Material Filter Funnel Figures (`07a_material_filter_funnel.ipynb`)
- Reads filtered material pools: initial → strict_easy → lab_ready
- Creates funnel bar charts showing structures remaining at each filtering stage
- Creates "structures removed" charts
- Outputs: `funnel_aldehydes_remaining.png`, `funnel_primary_amines_remaining.png`, `removed_by_stage_*.png`, `material_filter_stage_summary.csv`

### Notebook 07: Reaction Candidate Ranking & Pattern Selection (`07_reaction_ranking_patterns.ipynb`)
- Trains descriptor-only Logistic Regression on 42 descriptors
- Loads lab-ready amine + aldehyde pools
- Generates theoretical imines: `[C:10][C:1](=O).[N:2]>>[C:10][C:1]=[N:2]`
- Calculates descriptors for all reactants and theoretical imines
- Predicts success probability for each candidate reaction
- Assigns 7 interpretable reaction patterns:
  - **Reactive A**: Low-polarity flexible amine
  - **Reactive B**: Low-polarity aromatic/benzyl-like amine
  - **Reactive C**: Flexible low-polarity theoretical imine
  - **Reactive D**: Aromatic aldehyde with acceptable polarity
  - **Non-reactive A**: Polar heteroatom-rich amine
  - **Non-reactive B**: Rigid aromatic amine
  - **Non-reactive C**: Bulky/sterically hindered amine
  - **Non-reactive D**: Polar heteroatom-rich theoretical imine
  - **Non-reactive E**: Rigid aromatic theoretical imine
- Selects top-5 and bottom-5 within each pattern
- Outputs: `07_all_ranked_candidate_reactions.csv`, `07_pattern_top5_bottom5_reactions.csv`

### Notebook 08: Descriptor Collinearity & Span Analysis (`08_descriptor_collinearity_span.ipynb`)
- Computes 42×42 Pearson correlation matrix
- Identifies highly correlated descriptor pairs (|r| ≥ 0.85)
- Calculates VIF (Variance Inflation Factor) using pseudo-inverse of correlation matrix
- Summarises training descriptor span (min, q05, q25, median, q75, q95, max, IQR)
- Generates 42 descriptor histograms
- Calculates candidate coverage: how many candidates fall outside q05–q95 and min–max
- Nearest-neighbour distance from training set in standardised descriptor space
- Active-learning style diverse candidate selection (30 candidates)
- Outputs: `08_descriptor_correlation_matrix.csv`, `08_descriptor_vif.csv`, `08_high_correlation_descriptor_pairs.csv`, `08_training_descriptor_span_summary.csv`, `08_candidate_descriptor_span_ranking.csv`, `08_descriptor_coverage_gap_summary.csv`, `08_active_learning_span_expanding_candidates.csv`, `08_collinearity_and_span_summary.txt`

### Notebook 09: Descriptor Space Expansion & Grouped Selection (`09_descriptor_space_expansion.ipynb`)
- Groups correlated descriptors using union-find clustering (|r| ≥ 0.85)
- Assigns chemical group names: Size/volume, Polarity, Aromaticity, Flexibility, Lipophilicity
- Calculates expansion potential for each group
- Applies practical lab-readiness filters
- Selects 4 candidates per descriptor group that expand the training span
- Combined scoring: 70% expansion + 20% uncertainty + 10% model probability
- Outputs: `09_descriptor_correlation_groups.csv`, `09_descriptor_group_span_status.csv`, `09_descriptor_group_expansion_shortlist.csv`, `09_full_candidate_descriptor_expansion_ranking.csv`, `09_all_candidate_reactions_full_descriptors.csv`

---

## 3. Data Flow

```
SMILES_Inchi.toml, imines.toml, vibespectrum_paths.toml, mono_imine_outcome.tsv
    │
    ▼
[01] smiles_master_table.csv
    │
    ▼
[02] rdkit_descriptors.csv, morgan_fingerprints_2048.csv,
     reaction_rdkit_descriptors.csv, reaction_morgan_fingerprints_2048.csv,
     imine_reaction_mapping.csv
    │
    ▼
[03] + 3D geometry (CREST/xTB) + IR spectra
     reaction_features_final.csv,
     ml_ready_with_ir.csv, ml_ready_without_ir.csv
    │
    ▼
[04] ML comparison (with vs without IR)
     ml_results_*.csv
    │
    ▼
[05] Feature engineering → 42 descriptors + top-300 FP + IR regions
     ml_classification_interpretable.csv
    │
    ▼
[06] Exploratory classification → Logistic Regression (42 desc, AUC ~0.88)
     model_comparison_results.csv, reactant_vs_imine_descriptor_comparison.csv
    │
    ▼
[07a] Material filter funnel figures
      funnel_*.png, stage_summary.csv
    │
    ▼
[07] Theoretical imine generation + prediction + 7 patterns
     07_all_ranked_candidate_reactions.csv,
     07_pattern_top5_bottom5_reactions.csv
    │
    ▼
[08] Collinearity (corr, VIF) + span analysis + active learning
     08_*.csv, 08_descriptor_histograms/
    │
    ▼
[09] Descriptor group expansion selection
     09_descriptor_group_expansion_shortlist.csv,
     09_descriptor_correlation_groups.csv
```

---

## 4. Key Model

**Logistic Regression (42 RDKit descriptors)**
- 14 descriptors × 3 molecule types (amine, aldehyde, imine)
- Pipeline: SimpleImputer(median) → StandardScaler → LogisticRegression(max_iter=5000)
- 80/20 train/test split, random_state=42, stratified
- AUC: ~0.88 (test set)
- Scores are **uncalibrated ranking values**, not experimental probabilities

---

## 5. Key Files

### Input Data (`data/raw/`)
| File | Description |
|------|-------------|
| `SMILES_Inchi.toml` | InChIKey → SMILES for all molecules |
| `imines.toml` | Imine → aldehyde + amine precursor mapping |
| `vibespectrum_paths.toml` | IR spectrum file paths |
| `mono_imine_outcome.tsv` | Experimental reaction outcomes (373 reactions) |
| `lab_ready_aldehydes.csv` | Filtered aldehyde pool |
| `lab_ready_primary_amines.csv` | Filtered amine pool |
| `strict_easy_aldehydes.csv` | Strict-easy filtered aldehydes |
| `strict_easy_primary_amines.csv` | Strict-easy filtered amines |
| `filtered_aldehyde_smiles.csv` | Initial aldehyde pool |
| `primary_amines_filtered_updated.csv` | Initial amine pool |

### Computational Data
The `aldehyde/`, `amine/`, `imine/` directories under the original `MH-ald_am_imine_explorer/` contain xTB/CREST conformer search outputs:
- `crest_best.xyz`, `crest_conformers.xyz`, `crest_rotamers.xyz`
- `crest.energies`, `crest.vibspectrum`
- `gfnff_charges`, `gfnff_topo`, `gfnff_adjacency`
- `wbo` (Wiberg bond orders)
- `PROP/TMPCONF*/` — individual conformer properties (charges, wbo, vibspectrum)

### Figures (`figures/`)
- 16 main figures (Figure_01–18, no Figure_10)
- 5 supplementary figures (VIF, coefficients, distributions, pattern distribution, UMAP)
- 42 descriptor histograms
- 4 material filter funnel charts
- 21 manuscript captions

### Tables (`tables/`)
- Input tables: pattern definitions, reference candidates, QC definitions, model comparison
- Output tables: ranked reactions, pattern selections, span analyses, validation sets, QC audits
- Audit tables: code manifest, data inventory, traceability matrix

---

## 6. Experimental Protocol

The project includes a proposed (not yet executed) controlled experimental protocol:
- 0.100 mmol aldehyde, 1.00 eq aldehyde, 1.00 eq amine
- Dry acetonitrile, 0.100 M, 25°C, sealed vial, N₂ atmosphere
- 4Å molecular sieves, 20 mg per vial
- Sampling at 10 min, 1 h, 2 h, 24 h
- Primary analysis: quantitative ¹H NMR
- Success: measurable imine conversion above detection threshold at 24 h

---

## 7. ChatGPT Conversation History

The project was developed through 22 ChatGPT conversations (links in `full_record.txt`). The conversation titles (in Chinese) indicate topics including:
- CSV vs TSV format differences
- Molecular functional interpretation and branching
- Descriptor analysis and feature selection
- Pattern definition and reaction ranking

---

## 8. Software Environment

- Python 3.x with RDKit (2026.03.4)
- scikit-learn (Pedregosa et al., 2011)
- Jupyter Notebook
- xTB/CREST (conformer search, already completed)
- Theoretical imines generated via RDKit reaction SMARTS

---

## 9. Rebuilt Notebooks

The rebuilt notebooks in `notebooks/` have been cleaned and improved:
- All hardcoded `C:\Users\24363\Desktop\MH-ald_am_imine_explorer` paths replaced with dynamic `PROJECT_ROOT`
- `PROJECT_ROOT` auto-detects the project directory by looking for `data/raw/SMILES_Inchi.toml`
- Output paths use `outputs/` within the new project directory
- Code cells are clean and reproducible
- Markdown cells document each step clearly

---

## 10. Directory Structure

```
Imine_Project_Rebuilt/
├── notebooks/           # 10 rebuilt Jupyter notebooks
├── data/
│   ├── raw/            # TOML, TSV, CSV input files
│   └── processed/      # Generated during pipeline runs
├── figures/
│   ├── main/           # 16 main figures (PDF + PNG)
│   ├── supplementary/  # 5 supplementary figures
│   ├── descriptor_histograms/  # 42 descriptor histograms
│   ├── material_filter_funnel/ # 4 funnel charts
│   └── *_caption.txt   # 21 manuscript captions
├── tables/
│   ├── input/          # Input definition tables
│   ├── output/         # All generated CSVs
│   ├── audit/          # Audit and manifest files
│   └── qc/             # Quality control files
├── instruction_book/   # This document + protocols + full_record
└── outputs/            # Pipeline output directory (for notebook runs)
```