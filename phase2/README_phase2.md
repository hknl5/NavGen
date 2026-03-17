# Phase 2 — QSAR Predictive Models

## Overview

This phase develops two independent binary classifiers that predict whether a molecule is likely to interact with neuronal sodium channels or produce undesirable cardiac toxicity via Nav1.5. These models serve as evaluation modules within the generative drug discovery pipeline, acting as safety-aware filters during molecule generation and as reward signals in the reinforcement learning loop.

---

## Objectives

- Train a **Neuronal Predictor** to score the probability of activity against neuronal Nav subtypes (Nav1.1, Nav1.2, Nav1.3, Nav1.6, Nav1.7).
- Train an **Antitarget Predictor** to flag predicted cardiotoxicity through activity on Nav1.5.

---

## Input

| File | Source | Description |
|---|---|---|
| `data.csv` | Phase 1 output | Cleaned molecules with columns: `Input_Sequence`, `SMILES_Clean`, `Target`, `pIC50`, `Raw_Activity_nM` |

Total rows loaded: 3,383.

---

## Pipeline Steps

### 1. Dataset Split

| Dataset | Targets | Rows | File |
|---|---|---|---|
| Neuronal | Nav1.1, Nav1.2, Nav1.3, Nav1.6, Nav1.7 | 2,683 | `Nav_dataset.csv` |
| Antitarget | Nav1.5 | 700 | `antitarget_dataset.csv` |

### 2. Binary Activity Labels

```
Active   (1) : pIC50 >= 6.0   (IC50 <= 1 uM)
Inactive (0) : pIC50 <  6.0
```

| Dataset | Active | Inactive |
|---|---|---|
| Neuronal | 1,806 | 877 |
| Antitarget | 169 | 531 |

### 3. Feature Representation — Morgan Fingerprints (ECFP4)

| Parameter | Value |
|---|---|
| Radius | 2 |
| Bit length | 2048 |
| Library | RDKit `GetMorganFingerprintAsBitVect` |

No SMILES augmentation is applied in this pipeline. Augmenting SMILES before fingerprinting is meaningless because different SMILES representations of the same molecule produce identical ECFP4 fingerprints. SMILES augmentation is reserved for Phase 3 (sequence model fine-tuning).

### 4. Stratified Train / Test Split (80 / 20)

| Dataset | Train | Test |
|---|---|---|
| Neuronal | 2,146 | 537 |
| Antitarget | 560 | 140 |

### 5. Class Imbalance Handling

Two complementary strategies are applied to the training set only.

**SMOTE** (Synthetic Minority Over-sampling Technique) interpolates synthetic samples in the 2048-dimensional fingerprint space for the minority class.

| Dataset | Train after SMOTE | Active | Inactive |
|---|---|---|---|
| Neuronal | 2,890 | 1,445 | 1,445 |
| Antitarget | 850 | 425 | 425 |

**`scale_pos_weight`** is passed to XGBoost, computed as count(negative) / count(positive) on the original pre-SMOTE training distributions.

| Dataset | scale_pos_weight |
|---|---|
| Neuronal | 0.485 |
| Antitarget | 3.148 |

### 6. Model Selection via Stratified 5-Fold Cross-Validation

Three model families are compared on the balanced training sets before committing to a final model.

**Neuronal dataset:**

| Model | CV AUC | CV Accuracy |
|---|---|---|
| Logistic Regression | 0.8831 +/- 0.0114 | 0.8246 +/- 0.0061 |
| Random Forest | 0.9400 +/- 0.0112 | 0.8734 +/- 0.0122 |
| XGBoost | 0.9355 +/- 0.0102 | 0.8599 +/- 0.0104 |

**Antitarget dataset:**

| Model | CV AUC | CV Accuracy |
|---|---|---|
| Logistic Regression | 0.9411 +/- 0.0166 | 0.8835 +/- 0.0208 |
| Random Forest | 0.9665 +/- 0.0050 | 0.8953 +/- 0.0114 |
| XGBoost | 0.9580 +/- 0.0138 | 0.8882 +/- 0.0123 |

XGBoost is selected as the final model for both datasets. Although Random Forest achieves marginally higher cross-validation AUC, XGBoost is preferred for its native support for `scale_pos_weight`, compatibility with the downstream RL scoring interface, and consistent performance across both datasets.

### 7. Decision Threshold Optimisation

The default threshold of 0.5 is not optimal when error costs are asymmetric.

- **Neuronal model**: threshold optimised to maximise macro F1.
- **Antitarget model**: threshold optimised to maximise recall on the Active (cardiotoxic) class. A false negative here means a cardiotoxic compound passes the safety filter and receives a positive reward signal in the RL loop. This is the most dangerous error type in the pipeline and is explicitly minimised at the cost of lower precision.

| Model | Threshold | Optimisation Target |
|---|---|---|
| Neuronal | 0.42 | Macro F1 |
| Antitarget | 0.10 | Recall on Active class |

---

## Results

### Neuronal Predictor (Nav1.1 / Nav1.2 / Nav1.3 / Nav1.6 / Nav1.7)

Evaluated at threshold 0.42.

| Metric | Value |
|---|---|
| Accuracy | 0.8250 |
| ROC-AUC | 0.8807 |

| Class | Precision | Recall | F1 | Support |
|---|---|---|---|---|
| Inactive | 0.72 | 0.76 | 0.74 | 176 |
| Active | 0.88 | 0.86 | 0.87 | 361 |
| Macro avg | 0.80 | 0.81 | 0.80 | 537 |

The lower performance on the Inactive class reflects the structural imbalance of the original data: Nav1.7 contributes 2,355 of the 2,683 neuronal samples, so the model has learned active Nav1.7-like patterns more reliably than it has learned to identify inactive compounds across all five subtypes. This should be monitored during RL training for signs of reward hacking toward Nav1.7-specific scaffolds.

### Antitarget Predictor (Nav1.5 — Cardiotoxicity)

Evaluated at threshold 0.10.

| Metric | Value |
|---|---|
| Accuracy | 0.7357 |
| ROC-AUC | 0.9223 |

| Class | Precision | Recall | F1 | Support |
|---|---|---|---|---|
| Inactive | 0.99 | 0.66 | 0.79 | 106 |
| Active | 0.48 | 0.97 | 0.64 | 34 |
| Macro avg | 0.73 | 0.82 | 0.72 | 140 |

The low threshold of 0.10 intentionally trades precision for recall on the cardiotoxic class. At this threshold the model correctly identifies 97% of cardiotoxic compounds (33 of 34), with only 1 false negative. The 36 false positives are an acceptable cost: they cause generated molecules to be penalised unnecessarily in the RL loop, not dangerous molecules to pass undetected. The AUC of 0.9223 confirms the underlying discriminative ability of the model is strong.

### Baseline Comparison on Test Set

| Dataset | Model | AUC | Accuracy |
|---|---|---|---|
| Neuronal | Logistic Regression | 0.8056 | 0.7765 |
| Neuronal | Random Forest | 0.8783 | 0.8026 |
| Neuronal | XGBoost (final, threshold=0.42) | 0.8807 | 0.8250 |
| Antitarget | Logistic Regression | 0.8840 | 0.8143 |
| Antitarget | Random Forest | 0.9329 | 0.8714 |
| Antitarget | XGBoost (final, threshold=0.10) | 0.9223 | 0.7357 |

For the antitarget model, Random Forest achieves higher test AUC and accuracy at the default threshold of 0.5. However, the XGBoost antitarget model is evaluated at threshold 0.10, which deliberately depresses accuracy in favour of near-perfect recall on cardiotoxic compounds. The relevant comparison metric for the pipeline objective is AUC and recall on the Active class, not overall accuracy.

---

## Output Files

| File | Description |
|---|---|
| `Nav_dataset.csv` | Neuronal subset used for classifier training |
| `antitarget_dataset.csv` | Nav1.5 subset used for antitarget classifier training |
| `neuronal_predictor.pkl` | Trained XGBoost neuronal activity classifier |
| `antitarget_predictor.pkl` | Trained XGBoost cardiotoxicity classifier |
| `predictor_thresholds.json` | Calibrated decision thresholds for use in the RL scoring function |

---

## Role in the Overall Pipeline

The two models produced in this phase function as critics in the Phase 4 reinforcement learning loop. The reward function is structured as:

```
reward = P_neuronal(mol)           # probability of neuronal activity  -> maximise
        - lambda * P_cardiac(mol)  # probability of cardiotoxicity     -> minimise
        + validity_bonus           # 1.0 if SMILES is valid, else 0
```

Both models are called using their calibrated thresholds loaded from `predictor_thresholds.json`. The antitarget model's low threshold ensures the RL generator receives a strong negative signal for any molecule with even a modest predicted probability of Nav1.5 activity.

---

## Dependencies

```
pandas
numpy
rdkit
xgboost
scikit-learn
imbalanced-learn
matplotlib
seaborn
```
