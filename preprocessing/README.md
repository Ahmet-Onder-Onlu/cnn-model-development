# MRI Preprocessing

Utilities for preparing NIfTI brain scans for model training. Paths are set inside each script.

| File | Purpose |
|---|---|
| `nii_to_numpy.py` | Skull stripping and conversion to compressed NumPy arrays |
| `padding.py` | Padding and resampling to a common size |
| `slice_method.py` | Centre cropping |
| `orientation.py` | Reads the scan orientation |
| `file_split.py` | Subject-based training, validation and test split |
| `count_shape.py`, `distinct_shape_copy.py`, `nii_shape.py` | Inspect volume dimensions |
| `file_rename.py`, `grouping.py`, `unique.py`, `zip.py` | File organisation |
| `nii_to_avi.py`, `npy_skull_avi.py` | Export volumes as video for visual checks |
| `image_Preprocessing_Article.ipynb` | Contrast, equalisation and denoising filters |
