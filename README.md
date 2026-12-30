# WIDE: ML calibration of CO₂ rovibrational energy levels

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.XXXXXXXX.svg)](https://doi.org/10.5281/zenodo.XXXXXXXX)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
![Python 3.12](https://img.shields.io/badge/python-3.12-blue.svg)
![LightGBM](https://img.shields.io/badge/model-LightGBM-2ea44f.svg)

Code accompanying *WIDE: Machine-learning-assisted calibration of rovibrational energy levels of CO₂ isotopologues* (Ibrahim, Alatoom, El-Kork, Yurchenko & Tennyson).

A LightGBM model learns the correction **ΔE = E<sub>MARVEL</sub> − E<sub>Ames</sub>** for the twelve stable CO₂ isotopologues from eight inputs: the quantum labels *J*, *v*₁, *v*₂, *v*₃, *r*, *p*, the carbon mass and the summed oxygen mass. No energy is used as an input. The corrected energy is E<sub>Ames</sub> + ΔÊ.

Two validation schemes are run:

| Scheme | What is held out | What it measures |
|---|---|---|
| **WIDE** (Withheld Isotopologue Delta Estimation) | One whole isotopologue, excluded from fitting and early stopping | Transfer to an unseen isotopologue |
| **Random** | 20% of the MARVEL-known levels | Interpolation among species already seen |

## Repository contents

| File | Description |
|---|---|
| `WIDE_Random.ipynb` | Complete WIDE and Random training and prediction code. It also lists the Ames assignments changed during data construction and the four MARVEL references set aside |
| `requirements.txt` | Package versions used to verify the published results |
| `CITATION.cff` | Citation metadata |

The data files are archived on Zenodo, [doi:10.5281/zenodo.XXXXXXXX](https://doi.org/10.5281/zenodo.XXXXXXXX):

| File | Description |
|---|---|
| `Input.csv` | 942,022 levels with *J* ≤ 123 and *v*₁+*v*₂+*v*₃ ≤ 8, matched between Ames-2021 and CDSD (AFGL labels from CDSD): 48,166 with MARVEL energies and 893,856 inferred |
| `Predictions.csv` | The same rows and columns, followed by `WIDE_Predictions`, `Ran_Predictions`, `MARVEL_Distance` and `Quality_Flag` |
| `WIDE_Random.ipynb` | The notebook in this repository |
| `README.txt` | Reproduction instructions, column guide and SHA-256 checksums |

## Quick start

```bash
git clone https://github.com/Duniaotoum/WIDE-CO2.git
cd WIDE-CO2
python -m pip install -r requirements.txt
```

1. Download `Input.csv` and `Predictions.csv` from [Zenodo](https://doi.org/10.5281/zenodo.XXXXXXXX) into the repository folder. Do not open and re-save them in a spreadsheet application.
2. Start JupyterLab from this folder and open `WIDE_Random.ipynb`.
3. Choose **Kernel > Restart Kernel and Run All Cells**.

The notebook trains 17 models (12 WIDE + 5 Random) with seed 2023 and writes `Predictions_reproduced.csv`, leaving `Predictions.csv` unchanged. It then compares the two files and reports the largest differences. Training takes several minutes or longer, depending on the computer. To see the scores without training, run only the first and last code cells.

The pooled MAEs against MARVEL, over the 48,166 known levels, are:

| | MAE (cm⁻¹) |
|---|---|
| WIDE, seed 2023 | 0.003511 |
| Random, seed 2023 | 0.001447 |
| Ames-2021 (baseline) | 0.02075 |
| CDSD-296 (reference) | 0.00143 |

Across seeds 2023–2027, the paper reports 0.003434 ± 0.000044 cm⁻¹ for WIDE and 0.001552 ± 0.000155 cm⁻¹ for Random. Other package versions or hardware can change the last digits. The published run was verified with Python 3.12 and six CPU threads.

## Provisional levels

Four states remain in the catalogue as inferred levels. Their MARVEL references were excluded from fitting, early stopping and evaluation, and their predictions are flagged in `Quality_Flag`:

| ISO | Label | Quality_Flag |
|---|---|---|
| 628 | 35-5-1-1-1-2-f | Assignment_review |
| 628 | 37-4-1-1-1-3-f | Transition_review |
| 828 | 33-1-2-2-1-2-e | Uncertain_reference |
| 828 | 34-1-2-2-1-2-f | Uncertain_reference |

All other rows are flagged `Standard`, which does not guarantee accuracy.

## Data columns

| Column | Meaning |
|---|---|
| `ISO` | AFGL isotopologue code, e.g. 626 = ¹⁶O¹²C¹⁶O, 638 = ¹⁶O¹³C¹⁸O |
| `Label` | State label, `J-v1-v2-l2-v3-r-p` |
| `Band` | Vibrational band label, `v1-v2-l2-v3-r-p` |
| `polyad` | Polyad number *P* = 2*v*₁ + *v*₂ + 3*v*₃ |
| `J`, `v1`, `v2`, `l2`, `v3`, `r`, `p` | AFGL quantum numbers; *r* is the Fermi rank, *p* the e/f parity, and ℓ₂ = *v*₂ |
| `EAmes` | Original Ames-2021 variational energy (cm⁻¹) |
| `ECDSD` | CDSD energy (cm⁻¹), used for comparison only |
| `EMARVEL` | MARVEL energy (cm⁻¹); blank if not measured or set aside |
| `Unc`, `Trs` | MARVEL uncertainty (cm⁻¹) and number of transitions |
| `WIDE_Predictions`, `Ran_Predictions` | Corrected energies E<sub>Ames</sub> + ΔÊ (cm⁻¹), seed 2023 |
| `MARVEL_Distance` | Distance to the nearest measured vibrational triplet (see below) |
| `Quality_Flag` | `Standard` or one of the provisional flags above |

MARVEL energies are never substituted for predictions: every row has both predictions, including measured levels. To identify measured levels, check whether `EMARVEL` is present.

## Method details

**Mass features.** For an AFGL code `ISO = abc`, *a* and *c* identify the two oxygen atoms and *b* the carbon atom. The notebook computes `m_C = C_MASS[b]` and `m_O_sum = O_MASS[a] + O_MASS[c]`, in u. They are not read from `Input.csv`. For example, 626 gives `m_C` = 12.0000000 and `m_O_sum` = 31.98982924. The digit alone does not identify an isotope (2 can mean ¹²C or deuterium), so set the masses carefully if you adapt the code to another molecule.

**WIDE.** For each isotopologue in turn, the model is trained on the MARVEL-known levels of the other eleven and predicts every level of the withheld one.

**Random.** Five shuffled folds of the MARVEL-known levels. Each measured level is predicted by the fold model that excluded it. Each unmeasured level receives the mean of the five fold models.

In both schemes, each training set is split 80/20 for fitting and early stopping, with no refit afterwards.

**`MARVEL_Distance`** is the smallest Manhattan distance, |Δ*v*₁| + |Δ*v*₂| + |Δ*v*₃|, from a level's vibrational triplet to any triplet with MARVEL data in the same isotopologue. 0 means the triplet is measured (this does not mean the level itself is measured); 1, 2, … are total quantum steps away; `N/A` means the isotopologue has no MARVEL data. It ignores *J*, ℓ₂, *r* and parity. It is descriptive metadata, not a model input or an uncertainty estimate.

## Configuration

All settings are in the first code cell: the directory (`Path.cwd()` by default), file names, quantum-number columns, parity map, isotope masses, seed and LightGBM parameters. The benchmark settings are Huber loss with α = 0.02 cm⁻¹, learning rate 0.05, maximum depth 4, at least 10 levels per leaf, and early stopping after 200 rounds without improvement, with up to 50,000 trees.

The five-seed summaries, hyperparameter search, multiple-isotopologue and band-withholding tests and error-injection analyses are separate from this notebook.

## Citation

If you use this code or data, please cite the paper and the Zenodo archive. GitHub's **Cite this repository** button provides the citation in BibTeX and APA.

## License

The code is released under the [MIT License](LICENSE). The data on Zenodo carry their own licence.
