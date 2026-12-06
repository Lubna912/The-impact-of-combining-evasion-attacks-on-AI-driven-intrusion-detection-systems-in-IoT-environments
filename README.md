![Animated project banner](assets/banner.svg)

# The Impact of Combining Evasion Attacks on AI-Driven Intrusion Detection Systems in IoT Environments


![Python](https://img.shields.io/badge/Python-66518d?style=flat-square) ![Google Colab](https://img.shields.io/badge/Google%20Colab-66518d?style=flat-square) ![Machine Learning](https://img.shields.io/badge/Machine%20Learning-66518d?style=flat-square) ![IoT](https://img.shields.io/badge/IoT-66518d?style=flat-square)

**Contents:** [Overview](#project-overview) · [Structure](#repository-structure) · [Requirements](#environment-and-requirements) · [Workflow](#running-the-baseline) · [Attacks](#running-the-attack-experiments) · [Evaluation](#methodology-and-evaluation) · [Notebooks](#notebook-index)

---

## Project overview
This graduation project investigates the robustness of machine-learning intrusion detection systems (IDS) in IoT environments. This repository contains data preparation, baseline classification, individual experiment and combined experiment notebooks. The baseline provides a reference for interpreting the robustness experiments discussed in the project report.

## Project workflow

![Animated project workflow: 5 models, 5 attack types, 18 notebooks](assets/project-workflow.svg)

![Section divider](assets/cyber-divider.svg)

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

![Research dashboard — baseline models and experiment matrix](assets/research-dashboard.svg)

### Baseline models

| Stage | Notebook |
| --- | --- |
| Data preparation | [![Preprocessing](https://img.shields.io/badge/Preprocessing-66518D?style=for-the-badge&logo=jupyter&logoColor=white)](01_Preprocessing/GP2_rebuild_sample.ipynb) |
| Baseline | [![RF](https://img.shields.io/badge/RF-66518D?style=for-the-badge&logo=jupyter&logoColor=white)](02_Baseline_Models/GP2_model_RF.ipynb) |
| Baseline | [![DT](https://img.shields.io/badge/DT-66518D?style=for-the-badge&logo=jupyter&logoColor=white)](02_Baseline_Models/GP2_model_DT.ipynb) |
| Baseline | [![SVM](https://img.shields.io/badge/SVM-66518D?style=for-the-badge&logo=jupyter&logoColor=white)](02_Baseline_Models/GP2_model_SVM.ipynb) |
| Baseline | [![LR](https://img.shields.io/badge/LR-66518D?style=for-the-badge&logo=jupyter&logoColor=white)](02_Baseline_Models/GP2_model_LR.ipynb) |
| Baseline | [![NB](https://img.shields.io/badge/NB-66518D?style=for-the-badge&logo=jupyter&logoColor=white)](02_Baseline_Models/GP2_model_NB.ipynb) |

![Section divider](assets/cyber-divider.svg)

### Experiment matrix

| Experiment | Random Forest | SVM |
| --- | --- | --- |
| **FGSM** | [![RF Notebook](https://img.shields.io/badge/RF%20Notebook-493765?style=for-the-badge&logo=jupyter&logoColor=white)](03_Individual_Attacks/Copy_of_GP2_FGSM_RF_union.ipynb) | [![SVM Notebook](https://img.shields.io/badge/SVM%20Notebook-493765?style=for-the-badge&logo=jupyter&logoColor=white)](03_Individual_Attacks/Copy_of_GP2_FGSM_SVM_union.ipynb) |
| **MIM** | [![RF Notebook](https://img.shields.io/badge/RF%20Notebook-493765?style=for-the-badge&logo=jupyter&logoColor=white)](03_Individual_Attacks/Copy_of_GP2_attack_MIM_RF.ipynb) | [![SVM Notebook](https://img.shields.io/badge/SVM%20Notebook-493765?style=for-the-badge&logo=jupyter&logoColor=white)](03_Individual_Attacks/Copy_of_GP2_attack_MIM_SVM.ipynb) |
| **JSMA** | [![RF Notebook](https://img.shields.io/badge/RF%20Notebook-493765?style=for-the-badge&logo=jupyter&logoColor=white)](03_Individual_Attacks/Copy_of_GP2_attack_JSMA_RF.ipynb) | [![SVM Notebook](https://img.shields.io/badge/SVM%20Notebook-493765?style=for-the-badge&logo=jupyter&logoColor=white)](03_Individual_Attacks/Copy_of_GP2_attack_JSMA_SVM.ipynb) |
| **HopSkipJump** | [![RF Notebook](https://img.shields.io/badge/RF%20Notebook-493765?style=for-the-badge&logo=jupyter&logoColor=white)](03_Individual_Attacks/Copy_of_GP2_model_RF_HopSkipJump.ipynb) | [![SVM Notebook](https://img.shields.io/badge/SVM%20Notebook-493765?style=for-the-badge&logo=jupyter&logoColor=white)](03_Individual_Attacks/Copy_of_GP2_HopSkip_SVM_union.ipynb) |
| **ZOO** | [![RF Notebook](https://img.shields.io/badge/RF%20Notebook-493765?style=for-the-badge&logo=jupyter&logoColor=white)](03_Individual_Attacks/Copy_of_GP2_model_RF_ZOO.ipynb) | [![SVM Notebook](https://img.shields.io/badge/SVM%20Notebook-493765?style=for-the-badge&logo=jupyter&logoColor=white)](03_Individual_Attacks/Copy_of_GP2_ZOO_SVM_union.ipynb) |
| **Combined** | [![RF Notebook](https://img.shields.io/badge/RF%20Notebook-8554B5?style=for-the-badge&logo=jupyter&logoColor=white)](04_Combined_Attacks/GP2_RF_combined_union.ipynb) | [![SVM Notebook](https://img.shields.io/badge/SVM%20Notebook-8554B5?style=for-the-badge&logo=jupyter&logoColor=white)](04_Combined_Attacks/GP2_SVM_combined_union.ipynb) |

![Section divider](assets/cyber-divider.svg)

## Environment and requirements
All notebooks were run in **Google Colab** (CPU runtime, no GPU) with Google Drive mounted. The versions below are the ones reported in the project report (Chapter 5, experimental setup):

![Animated dependency overview](assets/dependency-scan.svg)

| Component | Version |
| --- | --- |
| Python | 3.13 |
| scikit-learn | 1.6.1 |
| Adversarial Robustness Toolbox (ART) | 1.20.1 |
| pandas | 2.2.3 |
| NumPy | 2.1.3 |
| Matplotlib | 3.10.0 |
| Seaborn | 0.13.2 |
| TensorFlow | version preinstalled in Google Colab (used only for the FGSM surrogate network) |
| joblib | version preinstalled in Google Colab |

Most packages are already available in Colab. ART is installed by the notebooks that need it. To install the pinned versions manually, run in a notebook cell:

```python
%pip install -r requirements.txt
```

## Running the baseline
1. Open the preprocessing notebook in Google Colab and connect your authorized Google Drive.
2. Place the original dataset archives in MyDrive, using the filenames expected by the notebook. The dataset is not included in this repository.
3. Run the preprocessing notebook to create the 5% sample and stratified 70/30 split in `GP2 Workspace/sample_data`. The notebook uses seed 42.
4. Open and run each baseline notebook using the generated sample and split files. Keep the same split for comparisons.
5. Review the saved evaluation metrics and baseline results CSV.

## Running the attack experiments
Run the baseline notebooks for RF and SVM first. Each baseline notebook saves the trained model (`<MODEL>_baseline.joblib`) and `baseline_results.csv` in `GP2 Workspace/model_results`. The attack notebooks load these files, so the same trained models and the same test split are used in every experiment.

Each attack notebook:
1. Loads the saved model and the saved test split.
2. Selects a fixed stratified subset of **300 test records** (`N_ATTACK = 300`, seed 42), so clean and adversarial results are measured on the same records for every attack.
3. Generates the adversarial records and evaluates accuracy, precision, recall, F1-score and attack success rate.
4. Appends a summary row to `attack_results.csv` and saves a per-record file `perrecord_<MODEL>_<ATTACK>.csv`, which is needed by the combined (Union) notebook.

| Attack | How it works in this project | Library |
| --- | --- | --- |
| FGSM | One-step gradient attack. RF and SVM have no gradients, so the gradients come from a surrogate neural network (128-64 hidden units, TensorFlow), with epsilon = 0.1. It runs on the full test set and the results for the 300 common records are then selected. | TensorFlow |
| MIM | Iterative gradient attack with momentum. Gradients are estimated by finite differences on the target model's predicted probabilities (no surrogate model). | NumPy |
| JSMA (variant) | Changes the most influential features one at a time until the record is misclassified (untargeted). Feature influence is estimated by finite differences on the predicted probabilities. | NumPy |
| HopSkipJump | Decision-based black-box attack that only uses the model's predicted labels. | ART |
| ZOO | Zeroth-order black-box attack that estimates gradients from model queries. | ART |

**Combined (Union) attack.** After all five attack notebooks for a model have been run, open the notebook in `04_Combined_Attacks/`, set `MODEL_NAME` (`RF` or `SVM`) and run all cells. A record counts as fooled if **any** of the five attacks changes its prediction; the model is robust on a record only if it survives all five attacks. The notebook reports the Union accuracy and attack success rate and compares them with the strongest single attack.

**Recommended run order:** preprocessing -> baseline (RF and SVM) -> the five attack notebooks for each model -> combined (Union) notebook for each model.

![Section divider](assets/cyber-divider.svg)

## Methodology and evaluation
Data preparation establishes a consistent dataset and split. The baseline notebooks implement feature preprocessing, classifier training and evaluation using accuracy, precision, recall and F1-score. These measurements provide the reference for the robustness analysis in the report.

## Reproducibility and scope
The original notebook contents and saved outputs are preserved. All experiments use a fixed random seed (42), one saved train/test split and the same 300 test records for every attack, so the results can be reproduced by running the notebooks in the order above. The numbers reported in the project report (Chapter 6) come from these notebooks. Consult the project report for the full methodology and the discussion of the results.
