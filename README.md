![Animated project banner](assets/banner.svg)

# The Impact of Combining Evasion Attacks on AI-Driven Intrusion Detection Systems in IoT Environments


![Python](https://img.shields.io/badge/Python-66518d?style=flat) ![Google Colab](https://img.shields.io/badge/Google%20Colab-66518d?style=flat) ![Machine Learning](https://img.shields.io/badge/Machine%20Learning-66518d?style=flat) ![IoT](https://img.shields.io/badge/IoT-66518d?style=flat)

**Contents:** [![Overview](assets/nav-overview.svg)](#project-overview) · [![Structure](assets/nav-structure.svg)](#repository-structure) · [![Requirements](assets/nav-requirements.svg)](#environment-and-requirements) · [![Workflow](assets/nav-workflow.svg)](#running-the-baseline) · [![Attacks](assets/nav-attacks.svg)](#running-the-attack-experiments) · [![Evaluation](assets/nav-evaluation.svg)](#methodology-and-evaluation) · [![Notebooks](assets/nav-notebooks.svg)](#notebook-index)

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

![Section divider](assets/cyber-divider.svg)

## Notebook index

### Data Preparation

[![GP2_rebuild_sample.ipynb](assets/card-prep.svg)](01_Preprocessing/GP2_rebuild_sample.ipynb) [![Open in Colab](https://img.shields.io/badge/Colab-66518D?style=flat&logo=googlecolab)](https://colab.research.google.com/github/Lubna912/The-impact-of-combining-evasion-attacks-on-AI-driven-intrusion-detection-systems-in-IoT-environments/blob/main/01_Preprocessing/GP2_rebuild_sample.ipynb)

### Baseline models

[![RF](assets/card-rf.svg)](02_Baseline_Models/GP2_model_RF.ipynb) [![Open in Colab](https://img.shields.io/badge/Colab-66518D?style=flat&logo=googlecolab)](https://colab.research.google.com/github/Lubna912/The-impact-of-combining-evasion-attacks-on-AI-driven-intrusion-detection-systems-in-IoT-environments/blob/main/02_Baseline_Models/GP2_model_RF.ipynb) [![DT](assets/card-dt.svg)](02_Baseline_Models/GP2_model_DT.ipynb) [![Open in Colab](https://img.shields.io/badge/Colab-66518D?style=flat&logo=googlecolab)](https://colab.research.google.com/github/Lubna912/The-impact-of-combining-evasion-attacks-on-AI-driven-intrusion-detection-systems-in-IoT-environments/blob/main/02_Baseline_Models/GP2_model_DT.ipynb)

[![SVM](assets/card-svm.svg)](02_Baseline_Models/GP2_model_SVM.ipynb) [![Open in Colab](https://img.shields.io/badge/Colab-66518D?style=flat&logo=googlecolab)](https://colab.research.google.com/github/Lubna912/The-impact-of-combining-evasion-attacks-on-AI-driven-intrusion-detection-systems-in-IoT-environments/blob/main/02_Baseline_Models/GP2_model_SVM.ipynb) [![LR](assets/card-lr.svg)](02_Baseline_Models/GP2_model_LR.ipynb) [![Open in Colab](https://img.shields.io/badge/Colab-66518D?style=flat&logo=googlecolab)](https://colab.research.google.com/github/Lubna912/The-impact-of-combining-evasion-attacks-on-AI-driven-intrusion-detection-systems-in-IoT-environments/blob/main/02_Baseline_Models/GP2_model_LR.ipynb)

[![NB](assets/card-nb.svg)](02_Baseline_Models/GP2_model_NB.ipynb) [![Open in Colab](https://img.shields.io/badge/Colab-66518D?style=flat&logo=googlecolab)](https://colab.research.google.com/github/Lubna912/The-impact-of-combining-evasion-attacks-on-AI-driven-intrusion-detection-systems-in-IoT-environments/blob/main/02_Baseline_Models/GP2_model_NB.ipynb)

### Experiment matrix

| Attack | RF | SVM | Union |
| --- | --- | --- | --- |
| FGSM | [![RF Notebook](assets/card-rf-exp.svg)](03_Individual_Attacks/Copy_of_GP2_FGSM_RF_union.ipynb) [![Open in Colab](https://img.shields.io/badge/Colab-66518D?style=flat&logo=googlecolab)](https://colab.research.google.com/github/Lubna912/The-impact-of-combining-evasion-attacks-on-AI-driven-intrusion-detection-systems-in-IoT-environments/blob/main/03_Individual_Attacks/Copy_of_GP2_FGSM_RF_union.ipynb) | [![SVM Notebook](assets/card-svm-exp.svg)](03_Individual_Attacks/Copy_of_GP2_FGSM_SVM_union.ipynb) [![Open in Colab](https://img.shields.io/badge/Colab-66518D?style=flat&logo=googlecolab)](https://colab.research.google.com/github/Lubna912/The-impact-of-combining-evasion-attacks-on-AI-driven-intrusion-detection-systems-in-IoT-environments/blob/main/03_Individual_Attacks/Copy_of_GP2_FGSM_SVM_union.ipynb) | — |
| MIM | [![RF Notebook](assets/card-rf-exp.svg)](03_Individual_Attacks/Copy_of_GP2_attack_MIM_RF.ipynb) [![Open in Colab](https://img.shields.io/badge/Colab-66518D?style=flat&logo=googlecolab)](https://colab.research.google.com/github/Lubna912/The-impact-of-combining-evasion-attacks-on-AI-driven-intrusion-detection-systems-in-IoT-environments/blob/main/03_Individual_Attacks/Copy_of_GP2_attack_MIM_RF.ipynb) | [![SVM Notebook](assets/card-svm-exp.svg)](03_Individual_Attacks/Copy_of_GP2_attack_MIM_SVM.ipynb) [![Open in Colab](https://img.shields.io/badge/Colab-66518D?style=flat&logo=googlecolab)](https://colab.research.google.com/github/Lubna912/The-impact-of-combining-evasion-attacks-on-AI-driven-intrusion-detection-systems-in-IoT-environments/blob/main/03_Individual_Attacks/Copy_of_GP2_attack_MIM_SVM.ipynb) | — |
| JSMA | [![RF Notebook](assets/card-rf-exp.svg)](03_Individual_Attacks/Copy_of_GP2_attack_JSMA_RF.ipynb) [![Open in Colab](https://img.shields.io/badge/Colab-66518D?style=flat&logo=googlecolab)](https://colab.research.google.com/github/Lubna912/The-impact-of-combining-evasion-attacks-on-AI-driven-intrusion-detection-systems-in-IoT-environments/blob/main/03_Individual_Attacks/Copy_of_GP2_attack_JSMA_RF.ipynb) | [![SVM Notebook](assets/card-svm-exp.svg)](03_Individual_Attacks/Copy_of_GP2_attack_JSMA_SVM.ipynb) [![Open in Colab](https://img.shields.io/badge/Colab-66518D?style=flat&logo=googlecolab)](https://colab.research.google.com/github/Lubna912/The-impact-of-combining-evasion-attacks-on-AI-driven-intrusion-detection-systems-in-IoT-environments/blob/main/03_Individual_Attacks/Copy_of_GP2_attack_JSMA_SVM.ipynb) | — |
| HopSkipJump | [![RF Notebook](assets/card-rf-exp.svg)](03_Individual_Attacks/Copy_of_GP2_model_RF_HopSkipJump.ipynb) [![Open in Colab](https://img.shields.io/badge/Colab-66518D?style=flat&logo=googlecolab)](https://colab.research.google.com/github/Lubna912/The-impact-of-combining-evasion-attacks-on-AI-driven-intrusion-detection-systems-in-IoT-environments/blob/main/03_Individual_Attacks/Copy_of_GP2_model_RF_HopSkipJump.ipynb) | [![SVM Notebook](assets/card-svm-exp.svg)](03_Individual_Attacks/Copy_of_GP2_HopSkip_SVM_union.ipynb) [![Open in Colab](https://img.shields.io/badge/Colab-66518D?style=flat&logo=googlecolab)](https://colab.research.google.com/github/Lubna912/The-impact-of-combining-evasion-attacks-on-AI-driven-intrusion-detection-systems-in-IoT-environments/blob/main/03_Individual_Attacks/Copy_of_GP2_HopSkip_SVM_union.ipynb) | — |
| ZOO | [![RF Notebook](assets/card-rf-exp.svg)](03_Individual_Attacks/Copy_of_GP2_model_RF_ZOO.ipynb) [![Open in Colab](https://img.shields.io/badge/Colab-66518D?style=flat&logo=googlecolab)](https://colab.research.google.com/github/Lubna912/The-impact-of-combining-evasion-attacks-on-AI-driven-intrusion-detection-systems-in-IoT-environments/blob/main/03_Individual_Attacks/Copy_of_GP2_model_RF_ZOO.ipynb) | [![SVM Notebook](assets/card-svm-exp.svg)](03_Individual_Attacks/Copy_of_GP2_ZOO_SVM_union.ipynb) [![Open in Colab](https://img.shields.io/badge/Colab-66518D?style=flat&logo=googlecolab)](https://colab.research.google.com/github/Lubna912/The-impact-of-combining-evasion-attacks-on-AI-driven-intrusion-detection-systems-in-IoT-environments/blob/main/03_Individual_Attacks/Copy_of_GP2_ZOO_SVM_union.ipynb) | — |
| Combined | — | — | [![RF Notebook](assets/card-rf-union.svg)](04_Combined_Attacks/GP2_RF_combined_union.ipynb) [![Open in Colab](https://img.shields.io/badge/Colab-66518D?style=flat&logo=googlecolab)](https://colab.research.google.com/github/Lubna912/The-impact-of-combining-evasion-attacks-on-AI-driven-intrusion-detection-systems-in-IoT-environments/blob/main/04_Combined_Attacks/GP2_RF_combined_union.ipynb) [![SVM Notebook](assets/card-svm-union.svg)](04_Combined_Attacks/GP2_SVM_combined_union.ipynb) [![Open in Colab](https://img.shields.io/badge/Colab-66518D?style=flat&logo=googlecolab)](https://colab.research.google.com/github/Lubna912/The-impact-of-combining-evasion-attacks-on-AI-driven-intrusion-detection-systems-in-IoT-environments/blob/main/04_Combined_Attacks/GP2_SVM_combined_union.ipynb) |

![Section divider](assets/cyber-divider.svg)

## Environment and requirements
All notebooks were run in **Google Colab** (CPU runtime, no GPU) with Google Drive mounted. The versions below are the ones reported in the project report (Chapter 5, experimental setup):

### System dependencies

![Python 3.13; scikit-learn 1.6.1; Adversarial Robustness Toolbox (ART) 1.20.1; pandas 2.2.3; NumPy 2.1.3; Matplotlib 3.10.0; Seaborn 0.13.2; TensorFlow: version preinstalled in Google Colab (used only for the FGSM surrogate network); joblib: version preinstalled in Google Colab](assets/dependency-terminal.svg)

[![requirements.txt](https://img.shields.io/badge/requirements.txt-66518D?style=for-the-badge&logo=python&logoColor=white)](requirements.txt)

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

![Section divider](assets/cyber-divider.svg)

## Running the attack experiments
Run the baseline notebooks for RF and SVM first. Each baseline notebook saves the trained model (`<MODEL>_baseline.joblib`) and `baseline_results.csv` in `GP2 Workspace/model_results`. The attack notebooks load these files, so the same trained models and the same test split are used in every experiment.

Each attack notebook:
1. Loads the saved model and the saved test split.
2. Selects a fixed stratified subset of **300 test records** (`N_ATTACK = 300`, seed 42), so clean and adversarial results are measured on the same records for every attack.
3. Generates the adversarial records and evaluates accuracy, precision, recall, F1-score and attack success rate.
4. Appends a summary row to `attack_results.csv` and saves a per-record file `perrecord_<MODEL>_<ATTACK>.csv`, which is needed by the combined (Union) notebook.

### Attack methodology

![FGSM: One-step gradient attack. RF and SVM have no gradients, so the gradients come from a surrogate neural network (128-64 hidden units, TensorFlow), with epsilon = 0.1. It runs on the full test set and the results for the 300 common records are then selected. Library: TensorFlow. MIM: Iterative gradient attack with momentum. Gradients are estimated by finite differences on the target model's predicted probabilities (no surrogate model). Library: NumPy. JSMA (variant): Changes the most influential features one at a time until the record is misclassified (untargeted). Feature influence is estimated by finite differences on the predicted probabilities. Library: NumPy. HopSkipJump: Decision-based black-box attack that only uses the model's predicted labels. Library: ART. ZOO: Zeroth-order black-box attack that estimates gradients from model queries. Library: ART.](assets/attack-methodology.svg)

**Combined (Union) attack.** After all five attack notebooks for a model have been run, open the notebook in `04_Combined_Attacks/`, set `MODEL_NAME` (`RF` or `SVM`) and run all cells. A record counts as fooled if **any** of the five attacks changes its prediction; the model is robust on a record only if it survives all five attacks. The notebook reports the Union accuracy and attack success rate and compares them with the strongest single attack.

![Recommended run order: preprocessing -> baseline (RF and SVM) -> the five attack notebooks for each model -> combined (Union) notebook for each model.](assets/run-order.svg)

## Methodology and evaluation
Data preparation establishes a consistent dataset and split. The baseline notebooks implement feature preprocessing, classifier training and evaluation using accuracy, precision, recall and F1-score. These measurements provide the reference for the robustness analysis in the report.

![Section divider](assets/cyber-divider.svg)

## Experimental results

![Accuracy comparison: RF clean 96.33%, combined 0.00%; SVM clean 73.33%, combined 15.33%; 300 test records](assets/accuracy-comparison.svg)

Source: saved outputs of the [RF combined notebook](04_Combined_Attacks/GP2_RF_combined_union.ipynb) and [SVM combined notebook](04_Combined_Attacks/GP2_SVM_combined_union.ipynb).

## Reproducibility and scope
![The original notebook contents and saved outputs are preserved. All experiments use a fixed random seed (42), one saved train/test split and the same 300 test records for every attack, so the results can be reproduced by running the notebooks in the order above. The numbers reported in the project report (Chapter 6) come from these notebooks. Consult the project report for the full methodology and the discussion of the results.](assets/reproducibility.svg)

![IoT Security Research — Graduation Research Project](assets/closing-card.svg)
