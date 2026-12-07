# BMEN 519 – Shared Autonomy for Human-Prosthetic Interaction

**Authors:** Lisa Unruh and Connor McCormac  

## Project overview

This project develops and evaluates a five-level adaptive shared autonomy framework for myoelectric prosthetic control. The framework adjusts control authority between the wearer and the automated controller based on prediction confidence, expected risk, task phase, and user authorization. It also includes rules for transitions between automation levels, conflict handling, and user override.

The framework is evaluated using recorded EMG data from NinaPro DB3 and simulated contextual predictions and grip force inputs. Team utility is the primary performance metric, with task success, simulated harm, completion time, and HOLD rate used as additional metrics.

## Repository contents

- `BMEN519_Final_Code.ipynb` – Complete research notebook, including data preprocessing, controller implementation, simulations, statistical analysis, verification tests, and figure generation.
- `README.md` – Project overview and instructions for running the notebook.

## Dataset

The notebook uses Exercise 2 of the NinaPro DB3 dataset, including 12 grasp classes (movement labels 18–29) from 11 participants with transradial amputation. EMG data are sampled at 2,000 Hz. Repetitions 1, 3, 4, and 6 are used for training and calibration, and repetitions 2 and 5 are held out for testing.

Download DB3 from the [NinaPro website](https://ninapro.hevs.ch/). The dataset is not included in this repository.

Place the participant ZIP archives in Google Drive using the following folder structure. Keep the original archive names; the notebook searches for these archives and extracts the Exercise 2 MATLAB files automatically.

```text
MyDrive/
└── BMEN519_Ninapro/
    └── DB3/
        ├── S1_0.zip
        ├── S2_0.zip
        ├── ...
        └── S11_0.zip
```

## Requirements

The notebook is designed to run in Google Colab using Python 3. It uses the following libraries:

- NumPy
- pandas
- SciPy
- scikit-learn
- Matplotlib
- IPython

These are typically available in Google Colab. If needed, install them using:

```python
%pip install numpy pandas scipy scikit-learn matplotlib ipython
```

## How to run the notebook

1. Download `BMEN519_Final_Code.ipynb` from this repository and open it in [Google Colab](https://colab.research.google.com/).
2. Download the NinaPro DB3 data and organize the archives in Google Drive as shown above.
3. Connect Google Drive by running the first code cell and granting access.
4. Set `REUSE_DECODER = False` in Section 1 to recompute EMG decoding results from the dataset. If compatible results from a previous run are available, set `REUSE_DECODER = True` to reuse them. The notebook looks for saved results in its output directory or copies them from `BMEN519_DB3_results/validation1`.
5. Select **Runtime → Run all** to execute the notebook sequentially.

The default simulation seed is 519. Bootstrap resampling also uses seed 519. The notebook requires all 11 participants and 12 selected grasp classes to be available for the controller simulations.

## Notebook organization

| Section | Description |
| --- | --- |
| 1. Setup | Connect to Google Drive, import libraries, define output locations, and set figure formatting. |
| 2. Validation 1 – EMG decoding and calibration | Check data quality, preprocess EMG signals, extract time-domain features, train participant-specific shrinkage LDA classifiers, and calibrate confidence using temperature scaling. |
| 3. Validation 2 – Controller performance | Compare the adaptive framework, five automation-level caps (L0–L4), and four baseline controllers under matched simulation inputs. |
| 4. Statistical analysis | Calculate participant-level paired differences, Wilcoxon signed rank tests, Holm adjusted p-values, paired effect sizes, and 95% percentile bootstrap confidence intervals using 10,000 resamples. |
| 5. Validation 3 – Controller rule verification | Check controller rules using scenario tests, simulation logs, and tests below, at, and above numerical thresholds. |
| 6. Expected risk threshold sensitivity | Compare adaptive controller performance at risk thresholds of 0.10, 0.20, and 0.30. |
| 7. Controlled stress test | Evaluate performance across combinations of contextual reliability and EMG prediction degradation. |
| 8. Verification summary and output files | Summarize verification and statistical test results and display saved output locations. |

## Controller evaluation

Ten controller configurations are evaluated:

- Adaptive shared autonomy framework.
- Five automation-level caps (L0, L1, L2, L3, L4).
- Four baselines: user-only, autonomy-only, simple blend, and oracle.

Each configuration is evaluated with and without task delegation across eight experimental conditions: nominal, uncertain context, context errors, EMG shift, high risk, combined shift, force errors, and user override. The main evaluation includes 264 held-out movement trials and 42,240 simulation runs when all data are available.

Team utility is calculated as task success minus the time penalty (0.02 per 200 ms decision window) and accumulated simulated harm.

The controlled stress test evaluates 25 combinations of contextual reliability (0.30, 0.55, 0.70, 0.90, 1.00) and EMG degradation (0, 0.15, 0.30, 0.45, 0.60), with and without delegation. The expected risk threshold remains at 0.20 and force inputs are held at their nominal trial specific values. Utility differences are compared against each baseline, particularly user-only control.

## Saved results

The notebook generates results in the following Google Drive directory:

```text
MyDrive/BMEN519_Final_Organized_results/
├── validation1/                 # EMG predictions, decoder metrics and quality control
├── validation2/                 # Trial outcomes, decision logs, statistics and rule verification
├── additional_analyses/         # Bootstrap results, threshold tests, risk sensitivity and stress tests
└── final_publication_figures/    # Figures and supporting exports
```

Key numerical outputs include `heldout_predictions.csv`, `decoder_metrics.csv`, `qc_report.csv`, `trials.csv`, `decision_logs.csv.gz`, `paired_comparisons.csv`, `verification.csv`, `numerical_boundary_verification.csv`, `risk_sensitivity_summary.csv`, and `stress_sweep_utility_differences.csv`. Figures are exported in PNG, PDF, and SVG formats. Subsequent runs may overwrite files in the final output directory; use a different output path to retain separate runs.

## Limitations

Contextual predictions, force inputs, and harm penalties are simulated. The evaluation uses recorded EMG data and does not involve real time prosthesis operation or physical safety testing. Verification results describe the implemented controller rules under the tested conditions and do not establish clinical safety. Unexercised checks are not treated as passes. Bootstrap intervals are not adjusted for multiple comparisons, and stress-test crossover intervals describe sampled values rather than exact crossover points or statistical significance.
