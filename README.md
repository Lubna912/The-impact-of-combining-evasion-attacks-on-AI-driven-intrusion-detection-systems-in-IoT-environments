![Animated project banner](assets/banner.svg)

# The Impact of Combining Evasion Attacks on AI-Driven Intrusion Detection Systems in IoT Environments


![Python](https://img.shields.io/badge/Python-66518d?style=flat-square) ![Google Colab](https://img.shields.io/badge/Google%20Colab-66518d?style=flat-square) ![Machine Learning](https://img.shields.io/badge/Machine%20Learning-66518d?style=flat-square) ![IoT](https://img.shields.io/badge/IoT-66518d?style=flat-square)

**Contents:** [Overview](#project-overview) · [Structure](#repository-structure) · [Requirements](#environment-and-requirements) · [Workflow](#running-the-baseline) · [Evaluation](#methodology-and-evaluation) · [Notebooks](#notebook-index)

---

## Project overview
This graduation project investigates the robustness of machine-learning intrusion detection systems (IDS) in IoT environments. This repository contains data preparation, baseline classification, individual experiment and combined experiment notebooks. The baseline provides a reference for interpreting the robustness experiments discussed in the project report.

## Project workflow

![Animated project workflow: 5 models, 5 attack types, 18 notebooks](assets/project-workflow.svg)

## Repository structure
- `01_Preprocessing/GP2_rebuild_sample.ipynb` — dataset sampling and stratified train/test split.
- `02_Baseline_Models/GP2_model_RF.ipynb` — Random Forest.
- `02_Baseline_Models/GP2_model_DT.ipynb` — Decision Tree.
- `02_Baseline_Models/GP2_model_SVM.ipynb` — Support Vector Machine.
- `02_Baseline_Models/GP2_model_LR.ipynb` — Logistic Regression.
- `02_Baseline_Models/GP2_model_NB.ipynb` — Gaussian Naive Bayes.

- `03_Individual_Attacks/` — ten notebooks covering the five individual experiments for RF and SVM (FGSM, MIM, JSMA, HopSkipJump and ZOO).
- `04_Combined_Attacks/` — `GP2_RF_combined_union.ipynb` and `GP2_SVM_combined_union.ipynb`.

## Notebook index

| Stage | Notebook |
| --- | --- |
| Data preparation | [Preprocessing](01_Preprocessing/GP2_rebuild_sample.ipynb) |
| Baseline | [RF](02_Baseline_Models/GP2_model_RF.ipynb) |
| Baseline | [DT](02_Baseline_Models/GP2_model_DT.ipynb) |
| Baseline | [SVM](02_Baseline_Models/GP2_model_SVM.ipynb) |
| Baseline | [LR](02_Baseline_Models/GP2_model_LR.ipynb) |
| Baseline | [NB](02_Baseline_Models/GP2_model_NB.ipynb) |

| Experiment | Random Forest | SVM |
| --- | --- | --- |
| FGSM | [Notebook](03_Individual_Attacks/Copy_of_GP2_FGSM_RF_union.ipynb) | [Notebook](03_Individual_Attacks/Copy_of_GP2_FGSM_SVM_union.ipynb) |
| MIM | [Notebook](03_Individual_Attacks/Copy_of_GP2_attack_MIM_RF.ipynb) | [Notebook](03_Individual_Attacks/Copy_of_GP2_attack_MIM_SVM.ipynb) |
| JSMA | [Notebook](03_Individual_Attacks/Copy_of_GP2_attack_JSMA_RF.ipynb) | [Notebook](03_Individual_Attacks/Copy_of_GP2_attack_JSMA_SVM.ipynb) |
| HopSkipJump | [Notebook](03_Individual_Attacks/Copy_of_GP2_model_RF_HopSkipJump.ipynb) | [Notebook](03_Individual_Attacks/Copy_of_GP2_HopSkip_SVM_union.ipynb) |
| ZOO | [Notebook](03_Individual_Attacks/Copy_of_GP2_model_RF_ZOO.ipynb) | [Notebook](03_Individual_Attacks/Copy_of_GP2_ZOO_SVM_union.ipynb) |
| Combined | [Notebook](04_Combined_Attacks/GP2_RF_combined_union.ipynb) | [Notebook](04_Combined_Attacks/GP2_SVM_combined_union.ipynb) |

### Experiment notebook descriptions

Each individual experiment has a separate notebook for Random Forest (RF) and Support Vector Machine (SVM). The notebook links above identify the corresponding model and experiment.

| Experiment | Research purpose |
| --- | --- |
| FGSM | Evaluate IDS robustness under the FGSM experiment. |
| MIM | Evaluate IDS robustness under the momentum-based experiment. |
| JSMA | Evaluate IDS robustness under the saliency-based experiment. |
| HopSkipJump | Evaluate IDS robustness under the decision-based experiment. |
| ZOO | Evaluate IDS robustness under the zeroth-order experiment. |
| Combined | Assess the aggregate impact of the individual experiments separately for RF and SVM. |

## Environment and requirements
Python 3 in Google Colab, Google Drive access, NumPy, pandas, scikit-learn and joblib. The notebooks also import TensorFlow and the Adversarial Robustness Toolbox. See [requirements.txt](requirements.txt) for the directly observed third-party dependencies. Colab normally provides the baseline packages. If missing, install them in a notebook cell:

```python
%pip install numpy pandas scikit-learn joblib
```

### Dependency versions

The notebooks identify Python 3 as the runtime. Exact historical package versions are not recorded in the repository.

| Dependency | Recorded version |
| --- | --- |
| Python | 3 (minor version unspecified) |
| NumPy | Not recorded |
| pandas | Not recorded |
| scikit-learn | Not recorded |
| joblib | Not recorded |
| TensorFlow | Not recorded |
| adversarial-robustness-toolbox | Not recorded |

To record the installed versions in the original project environment, use `%pip show numpy pandas scikit-learn joblib tensorflow adversarial-robustness-toolbox` in Colab.

## Running the baseline
1. Open the preprocessing notebook in Google Colab and connect your authorized Google Drive.
2. Place the original dataset archives in MyDrive, using the filenames expected by the notebook. The dataset is not included in this repository.
3. Run the preprocessing notebook to create the 5% sample and stratified 70/30 split in `GP2 Workspace/sample_data`. The notebook uses seed 42.
4. Open and run each baseline notebook using the generated sample and split files. Keep the same split for comparisons.
5. Review the saved evaluation metrics and baseline results CSV.

## Experimental workflow
The individual and combined experiment notebooks are organized separately from baseline training. Their purpose is to support comparison of IDS robustness against the baseline using the evaluation measures described in the report. Consult the report for the experimental design and interpretation of results. 

## Methodology and evaluation
Data preparation establishes a consistent dataset and split. The baseline notebooks implement feature preprocessing, classifier training and evaluation using accuracy, precision, recall and F1-score. These measurements provide the reference for the robustness analysis in the report.

## Reproducibility and scope
The original notebook contents and saved outputs are preserved. The repository includes baseline and experimental notebooks. Consult the project report for the broader experimental methodology and findings.
