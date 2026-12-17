# Dataset Information

## Overview

This project uses a chest X-ray image dataset organized into four classes for multi-class lung disease classification:

- COVID-19
- Normal
- Pneumonia
- Tuberculosis

## Class Distribution (as reported)

| Class | Images |
|---|---:|
| COVID-19 | 3,159 |
| Normal | 3,161 |
| Pneumonia | 3,162 |
| Tuberculosis | 3,161 |
| **Total** | **12,643** |

## Split Strategy (used in experiments)

- **Training:** 65%
- **Validation:** 20%
- **Testing:** 15%

> Exact folder structure and preprocessing steps (including enhancement variants such as HE/CLAHE) are described in the project notebooks.

## How to Obtain the Data

The dataset is **not stored in this repository** because of size and redistribution constraints.

- **Download (Google Drive):** https://drive.google.com/drive/folders/1a4rzisssNydZ1rXPyu5M5Frxtpd-usgl?usp=sharing

## Important Notes

- Please review and comply with the **original dataset’s license and terms of use** before downloading, sharing, or using the data.
- If you reorganize the data locally, update any hard-coded paths in the notebooks accordingly.
