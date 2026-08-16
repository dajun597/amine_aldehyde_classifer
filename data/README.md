# Data

The contents of this directory are not tracked in git. This file records what belongs
here, where it comes from, and what has to be present before the notebooks in
`pipeline/` will run.

## Why it is not tracked

`data/raw/` holds experimental records from the Szczypinski group at Durham, together
with calculated conformer and spectroscopic output. They are not mine to redistribute.
`data/processed/` is 76 MB and is fully reproducible from `data/raw/`, so tracking it
would add size without adding information.

## What belongs here

### `data/raw/` (7.7 MB) — inputs, not reproducible

Supplied by the group; obtained from the supervisor. Everything downstream is derived
from these.

| File | Contents |
| --- | --- |
| `SMILES_Inchi.toml` | Structure of every molecule in the study, keyed by InChIKey |
| `imines.toml` | The recorded reactions: which aldehyde, which amine, and the measured conversion |
| conformer and spectroscopic output | CREST/xTB ensembles, Boltzmann populations, Wiberg bond orders and simulated infrared spectra, one set of files per molecule |

### `data/processed/` — generated, reproducible

Written by `pipeline/01_assemble_table.ipynb`. The file every later notebook reads is
`R2a_ml_ready_with_ir.csv`, 371 rows by 7,822 columns: one row per recorded reaction,
carrying the descriptors, fingerprints and spectroscopic features of the aldehyde, the
amine and the product, plus the recorded outcome.

Delete the directory and re-run notebook 01 to rebuild it.

### `data/provenance/` — generated

Counts and hashes recording how many rows survived each join in notebook 01, so that any
row loss can be attributed rather than assumed.

## Obtaining the data

The raw files are not public. Requests should go to the project supervisor,
Filip T. Szczypinski, Department of Natural Sciences, Durham University.

## Once the data are in place

Run the notebooks in `pipeline/` in numerical order, 01 through 06. Notebook 01 must run
first; 02 through 06 depend on its output and on each other in order. Each notebook
locates the project root by searching upwards for `data/raw/SMILES_Inchi.toml`, so they
can be run from any working directory.
