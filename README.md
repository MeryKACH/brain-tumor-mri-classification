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

## Results (test set, 1,600 images, full fine-tuning selected on validation loss)
| Model | Accuracy | F1 | AUC |
|---|---|---|---|
| CoAtNet-1 | 94.19% | 94.04% | 0.9898 |
| EfficientNetV2-B0 | 93.50% | 93.32% | 0.9852 |
| MobileNetV3-Large | 92.94% | 92.78% | 0.9843 |
| ResNet50 | 87.31% | 87.05% | 0.9750 |
| CNN from scratch | 77.56% | 76.27% | 0.9285 |

5-fold cross-validation of CoAtNet-1 on the training pool: 98.38 ± 0.76% accuracy.

Figures and tables are in `results/`, the paper is in `paper/`.
