# Aerial Bird vs Drone Image Classification

## Project overview
This project uses deep learning to classify aerial images into two categories: **Bird** and **Drone**. The main deliverable is the Jupyter Notebook, which documents dataset exploration, preprocessing, augmentation, class-imbalance handling, model training, transfer learning, fine-tuning, and evaluation.

The notebook compares:
- Custom CNN
- ResNet50
- EfficientNetB0
- MobileNetV2

It uses classification metrics such as accuracy, precision, recall, F1-score, classification reports, and confusion matrices.

**Scope:** This is an image-classification project. It does not implement object detection or bounding boxes.

## Project files
```text
Aerial_Bird_Drone_ML_Notebook_Project/
├── Aerial_Object_Prediction.ipynb
├── requirements.txt
├── README.md
└── data/
    ├── TRAIN/
    │   ├── bird/
    │   └── drone/
    ├── VALID/
    │   ├── bird/
    │   └── drone/
    └── TEST/
        ├── bird/
        └── drone/
```

The `data/` folder contains sample bird and drone images in the structure above. To train on a larger dataset, replace or add images using the same structure before running the notebook. Folder names are case-sensitive in the notebook paths.

## Setup

Recommended: Python 3.10 or 3.11.

### Windows PowerShell
```powershell
python -m venv venv
venv\Scripts\activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### Run the notebook
1. Open `Aerial_Object_Prediction.ipynb` in VS Code or Jupyter.
2. Select the virtual environment as the notebook kernel.
3. Place the dataset in the `data/` folder using the structure shown above.
4. Run the notebook cells in order.

Training transfer-learning models can take time and may benefit from a GPU. The ResNet50, EfficientNetB0 and MobileNetV2 checkpoints are saved to `models/`, and the custom CNN checkpoint is saved as `best_custom_cnn.h5` in the project root. Create the `models/` directory before training if it does not already exist.

## Results and reproducibility
The notebook contains visualizations and recorded evaluation outputs. Re-run the notebook to reproduce the results. Do not report previously displayed accuracy values as newly verified results unless you have rerun the experiments successfully.

## Attribution
This notebook is based on and adapted from the project repository:
https://github.com/gvdharun/Aerial-Object-Classification-Detection

Retain attribution to the original author and follow the repository's license and dataset terms. Clearly identify your own changes and only claim work you personally understand and can explain.
