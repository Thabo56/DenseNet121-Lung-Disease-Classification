# Notebooks

This directory contains Jupyter notebooks used during development of the lung disease classification project (chest X-ray, 4 classes: COVID-19, Normal, Pneumonia, Tuberculosis).

## Contents

### `DenseNet121_TransferLearning_Experiments.ipynb` (main)
**Transfer learning** implementation using **DenseNet-121** with ImageNet pre-trained weights (via `tensorflow.keras.applications.DenseNet121`). This notebook covers the experiment pipeline used to produce the reported results in `../Results/`, including comparisons across:
- Baseline (original images)
- Histogram Equalization (HE)
- CLAHE (Contrast Limited Adaptive Histogram Equalization)

> The quantitative results and figures in the repository are based on these transfer learning experiments.

### `DenseNet121_No_TransferLearning.ipynb` (reference)
Earlier/reference implementation exploring a DenseNet-121–style model **without ImageNet transfer learning** (custom/scratch-style training setup as implemented in the notebook). Kept for experimentation history and comparison.

## Notes
- Notebooks were developed in **Google Colab** (GPU runtimes such as T4); you may need to adjust file paths (e.g., Drive paths) for local execution.
- The dataset is not stored in this repository. See `../data/README.md` for access instructions and licensing notes.
