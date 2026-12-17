# Lung Disease Classification with DenseNet-121 (Transfer Learning)

## Overview

This project explores automated multi-class classification of chest X-ray images using deep learning. A **DenseNet-121** model with **ImageNet pre-trained weights (transfer learning)** is used to classify images into four categories:

- **COVID-19**
- **Normal**
- **Pneumonia**
- **Tuberculosis (TB)**

The project also studies whether image enhancement improves performance by comparing:

1. **Baseline:** Original chest X-ray images  
2. **HE:** Histogram Equalization  
3. **CLAHE:** Contrast Limited Adaptive Histogram Equalization  

## Key Results (Test Set)

| Experiment | Test Accuracy |
|---|---:|
| Baseline (Original) | 91.05% |
| Histogram Equalization (HE) | 90.53% |
| CLAHE | 91.58% |

**Best result:** CLAHE achieved the highest test accuracy (**91.58%**). Detailed outputs (confusion matrices and accuracy curves) are available in the `Results/` folder.

## Dataset

- **Total images:** 12,643 chest X-ray images  
- **Classes:** COVID-19 (3,159), Normal (3,161), Pneumonia (3,162), Tuberculosis (3,161)  
- **Split (as used in experiments):** Train 65%, Validation 20%, Test 15%  

The dataset is **not included** in this repository due to size and licensing constraints. See [`data/README.md`](data/README.md) for download/access information and important usage notes.

## Model & Training (Summary)

- **Architecture:** DenseNet-121 (transfer learning, ImageNet initialization)
- **Input size:** 224 × 224
- **Batch size:** 32
- **Classes:** 4
- **Head:** Global Average Pooling + classification layers (as implemented in the experiment notebooks)

> Exact training hyperparameters and full implementation details are documented in the notebooks under `notebooks/` (see `DenseNet121_TransferLearning_Experiments.ipynb` for the main experiments).

## Repository Structure

```
.
├── DenseNet-121 Architecture.jpg
├── README.md
├── data/
│   └── README.md
├── notebooks/
│   ├── DenseNet121_TransferLearning_Experiments.ipynb
│   ├── DenseNet121_No_TransferLearning.ipynb
│   └── README.md
└── Results/
    ├── Confusion_Matrix/
    ├── Evaluation_Matrix/
    ├── Loss curve/
    └── README.md
```

## Tech Stack

- Python
- TensorFlow / Keras
- OpenCV
- NumPy, Matplotlib
- scikit-learn
- Google Colab (experimentation)

## Notes for Reviewers

- This repository emphasizes **reproducible experimentation and clear reporting** (dataset description, preprocessing variants, and quantitative results).
- If you’d like, I can also provide a short write-up (methods, limitations, and future work) suitable for a CV/portfolio page.

## Acknowledgements / Data Source

Dataset access is provided via an external link in [`data/README.md`](data/README.md). Please comply with the original dataset’s license and terms of use.
