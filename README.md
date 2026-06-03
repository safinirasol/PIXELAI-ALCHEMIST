# PIXELAI-ALCHEMIST

A Malaysian kuih image recognition project built with TensorFlow and MobileNetV2. This repository contains the dataset, training notebook, trained Keras model, TFLite export, and test prediction pipeline for classifying 8 traditional kuih types.

## Repository Description
PIXELAI-ALCHEMIST is a kuih classifier for Malaysian desserts using TensorFlow, MobileNetV2, and image augmentation.

## Features
- Trains on `dataset_kuih` with 8 kuih categories
- Uses TensorFlow / Keras with `MobileNetV2` as a feature extractor
- Saves the trained model as `pixelai_alchemist_model.h5`
- Includes a TensorFlow Lite model export `pixelai_alchemist_model.tflite`
- Predicts test images and exports results to `predictions.csv`

## Kuih Classes
The project currently recognizes:
- `0` Kek Lapis
- `1` Kuih Kaswi Pandan
- `2` Kuih Ketayap
- `3` Kuih Lapis
- `4` Onde-Onde
- `5` Kuih Seri Muka
- `6` Kuih Talam
- `7` Kuih Ubi Kayu

## Files and Folders
- `kuih_recognition.ipynb` - Jupyter notebook for model training, evaluation, prediction, and visualization
- `dataset_kuih/` - labeled training dataset organized by class folder
- `labels.txt` - class index to label mapping
- `test_labels.txt` - ground truth labels for test images
- `test_images/` and `TESTING/` - test image folders used for inference
- `pixelai_alchemist_model.h5` - saved Keras model
- `pixelai_alchemist_model.tflite` - TensorFlow Lite model export
- `predictions.csv` - model output from test inference

## Getting Started
### 1. Install dependencies
```bash
pip install tensorflow matplotlib pandas tqdm scipy scikit-learn
```

### 2. Run training and evaluation
Open `kuih_recognition.ipynb` in Jupyter Notebook or JupyterLab and run the cells.

### 3. Inference
The notebook includes code to load `pixelai_alchemist_model.h5`, preprocess images to `224x224`, and generate predictions with confidence scores.

## Model Details
- Base model: `MobileNetV2` pre-trained on ImageNet
- Input size: `224 x 224 x 3`
- Output layer: `Dense(8, activation='softmax')`
- Training strategy: image rescaling, augmentation, validation split, dropout for regularization

## Notes
- Ensure `labels.txt` is consistent with the dataset folder names and `test_labels.txt` class labels.
- The notebook currently uses a `0.2` validation split and trains for `30` epochs.

## Future Improvements
- Add a README-style dataset summary for each kuih class
- Include a model evaluation report and confusion matrix
- Add a script to deploy the TFLite model for mobile or edge applications
