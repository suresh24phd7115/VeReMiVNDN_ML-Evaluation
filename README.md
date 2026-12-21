# Does It Detect the Attack or the Attacker? Shortcut Learning in VNDN Misbehavior Detection

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25485182.svg)](https://doi.org/10.5281/zenodo.25485182)

Code and results for the paper:

> G. R. Karri and V. S. Reddy, "Does It Detect the Attack or the Attacker? Shortcut Learning in Misbehavior Detection for Vehicular Named Data Networking," submitted to *IEEE Access*, 2026.

This repository contains six Google Colab notebooks that reproduce every result in the paper, and the result files from our own runs. The notebooks evaluate machine-learning misbehavior detectors on **VeReMiVNDN v1.0.0**, the first public dataset for misbehavior detection in Vehicular Named Data Networking (VNDN).

## Summary

A standard XGBoost detector reaches an F1 score of 0.82 on VeReMiVNDN and passes the usual leakage checks. But attackers in the dataset are always the earliest vehicles to enter the simulation, and several features grow over a vehicle's lifetime, so a detector can recognize attackers without observing any attack.

Runs that share a traffic density and a random seed replay identical vehicle movements, while the set of attackers changes with the attacker ratio. We use this to compare each vehicle with itself while attacking and while honest (the **matched-vehicle comparison**). Under this test:

| Finding | Value |
| --- | --- |
| Name Prefix Hijacking, matched AUC (XGBoost, Random Forest, GRU) | 0.50 (chance level) |
| Honest low-index vehicles falsely flagged by the naive detector | 11.6% of their samples |
| Features constant in every attack run | 9 of 27 |
| Distinct signals among the 27 NDN features | 12 |

Our identity-robust detector, using eight robust features and each vehicle's last 30 seconds of history, reaches:

| Measure | Naive XGBoost (27 features) | Robust XGBoost + history (44 features) |
| --- | --- | --- |
| F1 | 0.818 | 0.792 |
| Precision | 0.888 | 0.956 |
| Low-index false alarms | 11.6% | 0.0% |
| Routing Information Flood, matched AUC | 0.671 | 0.893 |

The dataset authors have confirmed the underlying findings in the simulator source and released a corrected version, [v1.1.0](https://github.com/Muhammaduazir69/VeReMiVNDN-dataset/releases/tag/v1.1.0), on 18 December 2026. Our results apply to v1.0.0 only.

## Dataset

The notebooks download VeReMiVNDN v1.0.0 directly from its authors' GitHub release and verify the checksums:

- Repository: https://github.com/Muhammaduazir69/VeReMiVNDN-dataset
- Release: v1.0.0 (simulator source at commit `b2fa8c6a`)
- License: CC BY 4.0 (data), MIT (simulator)
- Size: about 350 MB compressed; 225 runs, 5,989,800 samples

The dataset is not redistributed here. Please cite its authors (see [Citation](#citation)).

## Repository contents

| File | Contents |
| --- | --- |
| `VeReMiVNDN_baseline_nb1.ipynb` | Leakage-free baseline (XGBoost, Random Forest), leakage checks, held-out density, attacker ratio and attack type, multi-class, feature importance |
| `VeReMiVNDN_audit_nb2.ipynb` | Matched-vehicle audit over five seeds and two models; validity checks; feature screen; robust 8-feature detector |
| `VeReMiVNDN_history_shap_nb3.ipynb` | Per-vehicle history features, threshold tuning, class weighting as a control, SHAP attribution |
| `VeReMiVNDN_final_results_nb4.ipynb` | One protocol for all five detectors (including GRU), bootstrap confidence intervals, paired tests, the five paper figures |
| `VeReMiVNDN_robustness_nb5.ipynb` | Sensitivity analysis, five-class results, stabilized GRU with three random starts |
| `VeReMiVNDN_supplementary_nb6.ipynb` | Supplementary checks behind numbers quoted in the text (identity audit, matched effect sizes); writes `identity_audit.csv` and `matched_effects.csv` |
| `Mine_baseline_results.csv` | Results of notebook 1 from our run |
| `Mine_audit_results.zip` | Results of notebook 2 from our run |
| `Mine_nb3_results.zip` | Results of notebook 3 from our run |
| `Mine_nb4_results.zip` | Results and figures (PNG and PDF) of notebook 4 from our run |
| `Mine_nb5_results.zip` | Results of notebook 5 from our run |
| `Mine_nb6_results.zip` | Results of notebook 6 from our run |

The notebooks name their output archives `audit_results.zip`, `nb3_results.zip`, `nb4_results.zip` , `nb5_results.zip` and `nb6_results.zip`; the files here carry a `Mine_` prefix to mark them as our reference runs.

## How to run

1. Open a notebook in Google Colab (File > Upload notebook, or open it from this repository).
2. Choose Runtime > Change runtime type > **T4 GPU**. Every notebook also runs on CPU, more slowly; each detects the device by itself.
3. Choose Runtime > Run all.
4. When it finishes, download the results archive from the Colab file panel (`/content/vndn/`).

Each notebook is self-contained: it downloads the dataset, converts it to a single Parquet file (`/content/vndn/all.parquet`), and skips both steps if they have already been done in the same Colab session. Peak memory stays under about 6 GB, within Colab's standard 12.7 GB.

| Notebook | Approximate time, T4 GPU | Approximate time, CPU |
| --- | --- | --- |
| 1 | 15–20 min | 25–35 min |
| 2 | 30–45 min | 45–60 min |
| 3 | 30–45 min | 45–60 min |
| 4 | 15 min | 45–60 min |
| 5 | 20 min | about 2 h (set `RUN_GRU = False` in section 1 to skip the GRU part, about 40 min) |
| 6 | about 10 min (no GPU needed) | about 10 min |

Times include the download and conversion, which take about 10 minutes the first time in a session.

## Reproducibility

All results in the paper were produced twice, independently, and agree:

- XGBoost results match within 0.006 on every metric in every fold; GPU and CPU training differ very slightly.
- Random Forest, SHAP and the model-free analyses (matched effect sizes, feature screen, validity checks) match exactly.
- The stabilized GRU (notebook 5) varies by at most 0.006 in F1 across 15 independent trainings.

Main libraries: Python 3, pandas, NumPy, PyArrow, scikit-learn, XGBoost, PyTorch, SciPy, Matplotlib (the versions preinstalled in Google Colab in November 2026).

## Evaluation protocol in brief

- **Split by seed.** Each of the five seeds is the test set once; three seeds train and one sets the decision threshold (1% false-positive rate). A seed fixes the mobility trace, so no vehicle trajectory appears in both training and test data.
- **Attack runs only.** Metrics are computed on attack runs, because benign runs differ from attack runs in ways unrelated to attacks (no Data packets in attack runs; a PIT counter bug in benign runs).
- **Identity-aware metrics.** Matched AUC, net detection (flag rate of a vehicle attacking minus the same vehicle honest), and false alarms on honest low-index vehicles.

## Citation

If you use this code, please cite our paper, this code archive and the dataset:

```bibtex
@article{reddy2026shortcut,
  author  = {Reddy, Vanga Suresh and Karri, Ganesh Reddy},
  title   = {Does It Detect the Attack or the Attacker? Shortcut Learning in Misbehavior Detection for Vehicular Named Data Networking},
  journal = {IEEE Access},
  year    = {2026},
  note    = {Submitted}
}

@software{reddy2026code,
  author    = {Reddy, Vanga Suresh and Karri, Ganesh Reddy},
  title     = {{VeReMiVNDN} {ML} Evaluation: Code and Results},
  version   = {v1.0.0},
  publisher = {Zenodo},
  year      = {2026},
  doi       = {10.5281/zenodo.25485182},
  url       = {https://doi.org/10.5281/zenodo.25485182}
}

@article{aldahlan2026veremivndn,
  author  = {Aldahlan, B. G. and Uzair, M.},
  title   = {{VeReMiVNDN}: A Dataset for Misbehavior Detection in Vehicular Named Data Networking Using the {JubST} {SUMO} Scenario},
  journal = {IEEE Access},
  volume  = {14},
  pages   = {55744--55763},
  year    = {2026},
  doi     = {10.1109/ACCESS.2026.3681896}
}
```

## Acknowledgment

We thank the authors of VeReMiVNDN for releasing the dataset and simulator openly, and Muhammad Uzair for checking and confirming our findings against the simulator source.

## License

- Notebooks: [MIT License] (see `LICENSE`).
- Result files (`Mine_*`): [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- The VeReMiVNDN dataset is not included in this repository. It is distributed by its authors under [CC BY 4.0] (https://creativecommons.org/licenses/by/4.0/) ; see their repository for its terms.

## Contact
- Ganesh Reddy Karri (corresponding author), School of Computer Science and Engineering, VIT-AP University, India — ganesh.reddy@vitap.ac.in
- Vanga Suresh Reddy, School of Computer Science and Engineering, VIT-AP University, India — suresh.24phd7115@vitap.ac.in
