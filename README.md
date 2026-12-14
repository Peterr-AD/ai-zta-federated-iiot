# AI-Driven Zero Trust Architecture with Federated Learning for Mobile Industrial Wireless Networks

Code, notebooks and result files for the paper:

> P. Adepoju and M. Al-Hubaishi, "An AI-Driven Zero Trust Architecture with Federated Learning for Mobile Industrial Wireless Networks: A Leakage-Controlled Multi-Dataset Evaluation." Manuscript submitted for publication.

The paper designs a Zero Trust Architecture (ZTA) that scores every network flow with four learning modules (behavioural analytics, an anomaly-detection ensemble, supervised risk scoring and a GRU continuous-authentication channel), fuses three of them into one trust score, and adds a Federated Averaging (FedAvg) layer. It evaluates the design on three public datasets under one leakage-controlled protocol and measures how much single shortcut columns inflate the results.

## Repository layout

```
notebooks/
  01_RT-IoT2022.ipynb            Phase 1: RT-IoT2022
  02_Edge-IIoTset_FedAvg.ipynb   Phase 2: Edge-IIoTset, including FedAvg (IID and non-IID)
  03_CIC-IDS2017.ipynb           Phase 3: CIC-IDS2017
  04_paper_figures.ipynb         Draws Figures 2 to 15 of the paper from the saved results
results/
  rt-iot2022/      main results (JSON, CSV, figures)
  edge-iiotset/
  cic-ids2017/
  */controlled_experiments/   shortcut ablations, non-IID FedAvg, fusion-weight sensitivity
figures/           the paper's figures as vector PDFs: Figures 2 to 15 made by notebook 04,
                   Figure 1 compiled with pdflatex from Figure_1.tex
requirements.txt   library versions used for the published numbers
```

## Datasets

The datasets are not redistributed here. Download them from the original sources:

| Dataset | Source | File used |
|---|---|---|
| RT-IoT2022 | UCI Machine Learning Repository, https://archive.ics.uci.edu/dataset/942/rt-iot2022 (DOI 10.24432/C5P338) | the single CSV in the archive |
| Edge-IIoTset | Ferrag et al., IEEE Access 10 (2022), DOI 10.1109/ACCESS.2022.3165809 | `ML-EdgeIIoT-dataset.csv` |
| CIC-IDS2017 | Canadian Institute for Cybersecurity, https://www.unb.ca/cic/datasets/ids-2017.html | `MachineLearningCSV.zip` (8 daily CSV files) |

## How to run

The notebooks were written for Google Colab and also run locally with Jupyter.

1. Open a notebook in Colab. For CIC-IDS2017, use a High-RAM runtime.
2. Upload the dataset file. For CIC-IDS2017 you can upload `MachineLearningCSV.zip` directly; the notebook unzips it.
3. Run all cells. The first cell installs the pinned library versions.
4. Check the **Reproducibility check** in the last section (Controlled experiments). It compares your run with the published numbers and should print `OK` on every line.

Each notebook runs the full pipeline for one dataset: leakage audit, split, feature selection, the four ZTA modules and trust-score fusion (plus FedAvg for Edge-IIoTset). Its last section, **Controlled experiments**, adds the robustness results reported in the paper and writes them to `controlled_experiments/`.

### Paper figures

`04_paper_figures.ipynb` draws every data figure in the paper as a PDF in `figures/`, sized for the journal (119 mm wide, 8 to 9 pt lettering, hatch patterns as well as colour). Figures 3, 8, 10, 12 and 13 need only the files in `results/`. For the others it rebuilds each test set with the dataset notebook's own preparation cells and checks that the model reproduces the paper's test macro-F1 before drawing. Set the dataset paths in its first cell, and optionally the paths of the models saved by notebooks 01 to 03 (`phaseN_best_risk_model.pkl`); without them the best model is retrained with the same settings and seed.

### Reproducibility notes

- **Library versions matter.** With scikit-learn 1.7 and XGBoost 3.0, Phase 1 selects a different best model. Use the versions in `requirements.txt`.
- **RT-IoT2022 row index.** Some copies of the file store the row index under a blank column header, which pandas reads as `Unnamed: 0`. The notebook renames it and drops it. If it is left in, macro-F1 rises by about 3.6 points, purely through leakage.
- **Seeds.** All splits and models use seed 42. TensorFlow parts (autoencoder, GRU, FedAvg) can vary slightly between runs and hardware.

## Main results

| | RT-IoT2022 | Edge-IIoTset | CIC-IDS2017 |
|---|---|---|---|
| Risk scoring, 5-fold CV macro-F1 | 0.953 ± 0.011 | 0.825 ± 0.004 | 0.840 ± 0.007 |
| Fused trust score, test binary F1 | 0.998 | 0.983 | 0.992 |
| Shortcut column tested | row index | `tcp.dstport` | `Destination Port` |
| Macro-F1 inflation from that column | +3.6 pp | +5.05 pp | +1.0 pp |

FedAvg on Edge-IIoTset stays within 0.002 binary F1 of centralised training under IID and one-tier-per-client partitions, and within 0.008 under severe Dirichlet label skew (α = 0.1).

## License

Code is released under the MIT License (see `LICENSE`). The datasets keep their original licences.

## Contact

Peter Adepoju, Department of Computer Engineering, Haliç University, Istanbul, Türkiye (peteradepoju07@gmail.com)
