# Medical and Waste Image Classification

Deep learning experiments on two image classification problems: Alzheimer's disease staging from 3D brain MRI, and waste classification from photographs. Covers MRI preprocessing, 3D CNNs, transfer learning and vision transformers.

## 1. Alzheimer's staging from brain MRI

Classifies ADNI scans into four groups: Alzheimer's disease (AD), mild cognitive impairment (MCI), early MCI (EMCI) and cognitively normal (CN).

- NIfTI volumes are skull-stripped, padded or cropped, resampled and saved as compressed NumPy arrays.
- Data is split by subject, so scans of the same person never appear in both training and test sets.
- Models include a 3D CNN and a slice-based ResNet50 with recurrent layers.

## 2. Waste classification

Transfer learning on photographs of materials such as cardboard and plastic, evaluated with 5-fold cross-validation (1,840 images per fold). Mean accuracy, calculated from the notebook outputs:

| Model | Mean accuracy |
|---|---:|
| InceptionV3 | 93.0% |
| ResNet50V2 | 92.0% |
| VGG19 | 85.8% |

ViT and Swin Transformer experiments are in a separate notebook.

## Repository structure

```
models/
  model_3d_1.py                    3D CNN for MRI volumes
  data_adni_training.ipynb         ResNet50 with recurrent layers for MRI
  cnn_transfer_learning.ipynb      InceptionV3, ResNet50V2 and VGG19
  transformer_models.ipynb         ViT and Swin Transformer
preprocessing/                     MRI conversion, cropping, padding and splitting
```

## Usage notes

- Main libraries: TensorFlow/Keras, PyTorch, Hugging Face Transformers, nibabel, OpenCV and scikit-learn.
- The scripts were written for Google Colab, Kaggle and a local workstation. Update the dataset paths before running them.
- Image data is not included. ADNI data requires an approved application at [adni.loni.usc.edu](https://adni.loni.usc.edu).

These are research experiments and are not intended for clinical use.
