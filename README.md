# 🌌 Decoding the Universe with Deep Learning

This project explores the use of deep learning to estimate cosmological parameters from simulated matter-density maps provided by the **CAMELS dataset**.

We focus on predicting two parameters: **Omega_m** and **sigma_8**, using four neural network architectures.

## Models

- Baseline CNN
- Improved CNN
- Transfer Learning with MobileNetV2
- Fine-Tuning MobileNetV2

## Methodology

The project includes data preparation, simulation-grouped splitting to reduce data leakage, model training, and performance evaluation.

Models are compared using **MAE, RMSE, and R²**, supported by learning curves, prediction plots, and residual and error analysis.

## Results

The Baseline CNN achieved the best overall performance in our current experiment, outperforming the tested transfer-learning models.

## Technologies

Python · TensorFlow/Keras · NumPy · Pandas · Matplotlib · Scikit-learn · Google Colab

## How to Run

1. Clone this repository.
2. Open the notebooks in Google Colab.
3. Run **Notebook 01** to download, prepare, and save the CAMELS dataset.
4. Run **Notebook 02** to train and evaluate the four models.

The prepared dataset is saved to Google Drive and loaded automatically by Notebook 02. If you use a different storage location, update the dataset path in the notebook.

If the automatic CAMELS download fails, refer to the [official dataset access documentation](https://camels-multifield-dataset.readthedocs.io/en/latest/access.html).

## Reference

Villaescusa-Navarro, F., et al. (2022). *The CAMELS Multifield Dataset*. The Astrophysical Journal Supplement Series. https://doi.org/10.3847/1538-4365/ac5ab0
