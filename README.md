# Detection versus staging of Alzheimer's disease from connected speech

Code and aggregated results for the manuscript *Detection Versus Staging of Alzheimer's Disease from Connected Speech: A Participant-Grouped Evaluation of Fine-Tuning and Data Augmentation* (under review).

Luis Roberto Garcia-Noguez, Sebastián Salazar-Colores, Siddhartha Mondragón-Rodríguez, Juan Manuel Ramos-Arreguín and Saúl Tovar-Arriaga

The study uses Cookie Theft picture descriptions from the Pitt Corpus to evaluate three tasks: detecting Alzheimer's disease (AD), separating mild from moderate AD, and estimating the MMSE score. It compares RoBERTa fine-tuned with LoRA against classical models on frozen embeddings, with four data augmentation methods.

## Data

**This repository contains no transcripts, synthetic texts or participant-level data.** The Pitt Corpus is password protected. Request access from [DementiaBank](https://talkbank.org/dementia/) and follow the [TalkBank Ground Rules](https://talkbank.org/share/rules.html).

Arrange the files like this:

```
PittCorpus/
├── Pitt.csv                    demographic and MMSE data
└── Transcripts/
    ├── Control/cookie/*.cha    named NNN-V.cha (participant number, visit number)
    └── Dementia/cookie/*.cha
```

`Pitt.csv` is the corpus metadata file saved as CSV. The code needs these columns:

| Column | Content |
|---|---|
| `id` | Participant number |
| `mms`, `mmse2`, `mmse3`, `mmse4`, `mmse5` | MMSE at visits 0 to 4 |
| Any name containing `edu` | Years of education |

Age, sex and diagnosis are read from the `@ID` line of each transcript.

## Contents

| Path | Content |
|---|---|
| `notebooks/01_main_experiments.ipynb` | Cohort, augmentation, training, evaluation and statistical tests |
| `notebooks/02_epoch_selection_and_exploratory.ipynb` | Effect of the epoch-selection rule, and the exploratory analysis |
| `results/main/` | Aggregated tables from the main analysis |
| `results/exploratory/` | Aggregated tables from the second notebook |

## How to run

The notebooks were written for Google Colab with a GPU. The reported results were obtained on a Tesla T4.

1. Open `01_main_experiments.ipynb` and set `ROOT` to the `PittCorpus/` folder.
2. Optionally set `QUICK_MODE = True` to check that everything runs. Those numbers are not valid results.
3. Set `QUICK_MODE = False` and run all cells. Completed runs are saved and are not repeated if the session stops.
4. Run `02_epoch_selection_and_exploratory.ipynb` with the same `ROOT`. It reuses files from the first notebook.

To run outside Colab, install PyTorch for your system and then `pip install -r requirements.txt`.

The notebooks write participant-level predictions and synthetic texts to `ROOT/outputs/`. **Do not share that folder**, and clear the cell outputs before sharing an executed notebook.

## Evaluation protocol

- Five outer folds grouped by participant, identical for all models.
- The LoRA epoch is chosen on an inner validation set, also grouped by participant. The test fold is used only for the final evaluation.
- Augmentation uses training data only.
- Three seeds (0, 1, 2) for each LoRA configuration in the main analysis, and one repetition in the exploratory analysis.
- Confidence intervals come from a participant-level bootstrap, and p values from sign-flip permutation with Holm correction.

All settings are in `results/main/environment.json` and in the configuration cell of each notebook.

## Main results

Mean ± SD over the five folds.

| Task | Model | Accuracy | AUC |
|---|---|---|---|
| Detection | LoRA (LP), no augmentation | 0.830 ± 0.020 | 0.911 ± 0.016 |
| Detection | LoRA (LP) + GPT-2 | 0.831 ± 0.030 | 0.911 ± 0.018 |
| Detection | Gradient boosting on frozen embeddings | 0.833 ± 0.021 | 0.899 ± 0.020 |
| Detection | Logistic regression on frozen embeddings | 0.833 ± 0.022 | 0.905 ± 0.018 |
| Detection | SVM on frozen embeddings | 0.816 ± 0.030 | 0.904 ± 0.036 |
| Detection | Age, sex and education only | 0.647 ± 0.062 | 0.747 ± 0.061 |
| Staging | LoRA (LP), no augmentation | 0.679 ± 0.021 | 0.733 ± 0.051 |
| Staging | LoRA (LP) + GPT-2 | 0.664 ± 0.049 | 0.738 ± 0.068 |
| Staging | Gradient boosting on frozen embeddings | 0.671 ± 0.060 | 0.750 ± 0.092 |
| Staging | Logistic regression on frozen embeddings | 0.680 ± 0.118 | 0.764 ± 0.079 |
| Staging | SVM on frozen embeddings | 0.667 ± 0.057 | 0.753 ± 0.068 |
| Staging | Age, sex and education only | 0.542 ± 0.034 | 0.530 ± 0.070 |

No difference between language models was significant after correction for multiple comparisons. For MMSE regression within AD, the best model was SVR, with an RMSE of 3.77 ± 0.39 and an R² of 0.28 ± 0.08.

## Where each table comes from

| Manuscript | File in `results/` |
|---|---|
| Figure 1 | `main/sample_flow.csv` |
| Table 1 | `main/table1.csv`, `main/table1_tests.csv` |
| Table 3 | `main/detection_performance.csv`, `main/demographic_baseline.csv` |
| Table 4 | `main/paired_comparisons.csv` |
| Table 5 | `main/staging_performance.csv`, `main/demographic_baseline.csv` |
| Table 6 | `main/mmse_regression.csv`, `main/regression_comparisons.csv` |
| Table 7 | `main/paired_comparisons.csv` |
| Table S1 | `main/probable_possible.csv` |
| Table S2 | `main/token_lengths.csv` |
| Table S3 | `main/synthetic_counts.csv` |
| Table S4 | `main/mmse_distribution_shift.csv` |
| Table S5 | `main/synthetic_realism.csv` |
| Table S6 | `main/confusion_detection.csv`, `main/confusion_staging.csv` |
| Table S7 | `main/paired_comparisons.csv` |
| Table S8 | `main/performance_by_mmse.csv` |
| Table S9 | `main/mmse_regression.csv` |
| Table S10 | `exploratory/epoch_selection.csv`, `exploratory/epoch_selection_inflation.csv` |
| Table S11 | `exploratory/nested_results.csv` |
| Table S12 | `exploratory/exploratory_comparisons.csv` and the table `reference_sensitivity`, written by Section 9 of the second notebook |

In these files, p values are rounded to four decimals, so `0.0` means p < 0.0001.

## Acknowledgment of the corpus

Becker, J. T., Boller, F., Lopez, O. L., Saxton, J., and McGonigle, K. L. (1994). The natural history of Alzheimer's disease: description of study cohort and accuracy of diagnosis. *Archives of Neurology*, 51(6), 585–594.

## License

The code is released under the [MIT License](LICENSE). The license does not cover the Pitt Corpus, which is subject to the DementiaBank terms of use.
