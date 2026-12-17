# Results (Transfer Learning Experiments)

This directory contains evaluation outputs from **DenseNet-121 transfer learning** experiments for multi-class chest X-ray classification (COVID-19, Normal, Pneumonia, Tuberculosis).

## Experiments

Results are organized by experiment condition:

1. **Experiment 1 — Baseline (original images)**
2. **Experiment 2 — Histogram Equalization (HE)**
3. **Experiment 3 — CLAHE (Contrast Limited Adaptive Histogram Equalization)**

## Contents

### Confusion matrices
Located in `Confusion_Matrix/`:
- `confusion_metric_1.png`
- `confusion_metrics_2.png`
- `confusion_metric_3.png`

### Evaluation metric visualizations
Located in `Evaluation_Matrix/`:
- `evaluation_metrix_1.png`
- `evaluation_metric_2.png`
- `evaluation_metric_3.png`

### Training/validation accuracy curves
Located in `Loss curve/`:
- `Experiment 1 Loss and validation accuracy curve/` (`training_accuracy_1.png`, `validation_accuracy_1.png`)
- `Experiment 2 Loss and validation accuracy curve/` (`training_accuracy_2.png`, `validation_accuracy_2.png`)
- `Experiment 3 Loss and validation accuracy curve/` (`training_accuracy_3.png`, `validation_accuracy_3.png`)

## Summary (Test Accuracy)

| Experiment | Test Accuracy |
|---|---:|
| Baseline (Original) | 91.05% |
| Histogram Equalization (HE) | 90.53% |
| CLAHE | 91.58% |

**Best performing setup:** CLAHE (91.58% test accuracy).

> Note: File/folder naming in this directory reflects the original export structure from the experimentation environment.
