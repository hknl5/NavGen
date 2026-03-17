# Phase 3 — Domain-Specific Fine-Tuning

## Overview

Two generative models were trained on active neuronal Nav SMILES (pIC50 ≥ 6.0, 1,806 molecules) and evaluated on validity, uniqueness, and novelty. ChemGPT-19M was selected as the generator for Phase 4.

---

## Models Compared

### Model A — GPT-2 (trained from scratch)
Located in `GPT2/`

- Custom regex-based SMILES tokenizer built from the training corpus
- GPT-2 Small architecture (256-dim, 8-layer, 8-head) initialized randomly
- Fine-tuned on augmented neuronal SMILES (10× SMILES randomization → ~18k sequences)
- Notation: **SMILES**

### Model B — ChemGPT-19M (fine-tuned)
Located in `ChemGPT/`

- Base model: `ncfrey/ChemGPT-19M` pretrained on PubChem10M in SELFIES notation
- GPT-Neo architecture (256-dim, 24-layer, 16-head)
- Fine-tuned on augmented neuronal SELFIES (SMILES randomization → SELFIES re-encoding, 10×)
- Notation: **SELFIES** (generated SELFIES decoded back to SMILES via `selfies.decoder()`)

---

## Results

| Metric | GPT-2 (scratch) | ChemGPT-19M |
|---|---|---|
| Validity | 89.8% (898 / 1000) | 45.9% (459 / 1000) |
| Uniqueness | 90.1% (809 unique) | 91.9% (422 unique) |
| Novelty rate | 64.9% | **100%** |
| Novel molecules | 525 | **422** |

---

## Model Selection: ChemGPT-19M

**ChemGPT-19M is selected as the Phase 4 generator.** Rationale:

**1. 100% Novelty**
Every valid molecule ChemGPT generates is new — not seen during training. GPT-2's 64.9% novelty means 35% of its output is memorized training data, which adds no value to the drug discovery pipeline.

**2. Pretrained Chemistry Knowledge**
ChemGPT was pretrained on millions of PubChem molecules before fine-tuning. It has a prior understanding of drug-like chemical space that GPT-2 (trained only on ~1,806 molecules) cannot match.

**3. Low Validity is Acceptable for RL**
ChemGPT's 45.9% validity is not a problem in Phase 4. The RL reward function already includes a `validity_bonus` term. The generator does not need to be perfect before RL — it needs to explore chemical space broadly, and the reward signal will push it toward valid, selective structures over time.

**4. SELFIES Validity Guarantee**
SELFIES is valid by construction — every SELFIES string decodes to a chemically meaningful graph. The 54.1% "invalid" rate reflects post-decoding RDKit sanitization failures, not nonsense strings. This is a softer failure mode than SMILES syntax errors.

---

## Why Not MolGPT?

MolGPT is a GPT-2 model pretrained on SMILES. It would offer slightly higher validity than ChemGPT (SMILES-native) but no advantage over the GPT-2 model already trained here, and it lacks ChemGPT's broader PubChem pretraining depth. Adding a third model provides diminishing returns — proceed to Phase 4.

---

## Pipeline Details

### Data
- Source: `../phase2/Nav_dataset.csv`
- Filter: pIC50 ≥ 6.0 (active compounds only)
- Active molecules: 1,806
- After canonicalization & deduplication: ~1,700–1,800 unique SMILES

### Augmentation
SMILES are randomized by shuffling atom indices (`Chem.RenumberAtoms`) 10 times per molecule. For ChemGPT, each randomized SMILES is then converted to SELFIES, producing varied but equivalent SELFIES strings. This prevents memorization of a single canonical sequence.

> SMILES augmentation is not applied before fingerprinting (Phase 2) because ECFP4 fingerprints are invariant to atom ordering.

### Training Config (ChemGPT)

| Setting | Value |
|---|---|
| Base model | `ncfrey/ChemGPT-19M` |
| Optimizer | AdamW |
| LR | 2e-5 (cosine decay) |
| Batch size | 32 |
| Epochs | 30 |
| MAX_LEN | 256 tokens |
| Grad clip | 1.0 |
| Train / val | 90 / 10 |

---

## Output Files

### ChemGPT/
| File | Description |
|---|---|
| `best/` | Best-checkpoint weights + tokenizer (used in Phase 4) |
| `final/` | Final-epoch weights + tokenizer |
| `generated_smiles.csv` | Unique valid SMILES + `is_novel` flag |
| `generation_metrics.json` | Validity / uniqueness / novelty |
| `learning_curve.png` | Train vs. val loss |
| `generated_molecules.png` | Grid of novel molecules |
| `training_smiles.csv` | Canonical training SMILES (novelty reference for Phase 4) |

### GPT2/
| File | Description |
|---|---|
| `best/` | Best-checkpoint weights |
| `tokenizer.json` | Custom SMILES vocabulary |
| `generated_smiles.csv` | Generated SMILES |
| `generation_metrics.json` | Validity / uniqueness / novelty |

---

## Role in the Overall Pipeline

The fine-tuned ChemGPT model (`ChemGPT/best/`) is the **Generator** in the Phase 4 RL loop. At each step it proposes a SELFIES string, decoded to SMILES and scored by the two Phase 2 classifiers:

```
reward = P_neuronal(mol)  -  λ × P_cardiac(mol)  +  validity_bonus
```

Generator weights are updated via policy gradient (REINFORCE) to maximize this reward, steering generation toward selective neuronal Nav activity while penalizing predicted cardiotoxicity (Nav1.5).

---

## Dependencies

```
pandas
numpy
rdkit
selfies
torch
transformers
tqdm
matplotlib
```
