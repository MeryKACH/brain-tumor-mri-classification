# Multi-Class Brain Tumor Classification in MRI (Deep Transfer Learning)

Classes: glioma, meningioma, notumor, pituitary.
Dataset: https://www.kaggle.com/datasets/masoudnickparvar/brain-tumor-mri-dataset

## Models
MobileNetV3, ResNet50, EfficientNetV2-B0 and CoAtNet-1 (feature extraction, partial and full fine-tuning), plus a CNN trained from scratch.

## Dependencies
`pip install -r requirements.txt`

## How to run
- Kaggle: import `brain_tumor_classification.ipynb`, add the dataset, enable GPU and Internet, then Run All.
- Local: set the `DATA_ROOT` environment variable to the folder containing `Training/` and `Testing/`, then run the notebook.

## Outputs
`figures/`, `tables/`, `histories/`, `checkpoints/`, `preds/`, and `paper_assets.zip`.
Finished experiments are skipped on restart. Delete `preds/`, `checkpoints/` and `histories/` after changing data or parameters.
