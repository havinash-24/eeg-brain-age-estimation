Project: Ensemble EEG Age Prediction Using Deep Learning
Author: Havinash Reddy Arumalla
Python Version: 3.10–3.11
Dependencies: See requirements.txt

1. Setup Instructions
Create and activate a virtual environment
python3 -m venv venv
source venv/bin/activate        # Mac/Linux
venv\Scripts\activate           # Windows
Install required packages
pip install -r requirements.txt
2. Dataset Preparation
This project uses the TUAB EEG dataset (Temple University Hospital).
The dataset cannot be included in this repository.
To run the code:
Download TUAB from PhysioNet (requires approval).
Place your preprocessed .npz files in the following structure:
data/
└── TUAB/
    ├── train/
    │   ├── subject_001.npz
    │   ├── subject_002.npz
    │   └── ...
    └── eval/
        ├── subject_A.npz
        └── subject_B.npz
Each .npz must contain:
eeg (19 × 3840 array)
age (integer)
subject_id (string)

3. Training the Model
Run:
python train.py \
    --data_dir data/TUAB \
    --batch_size 16 \
    --epochs 50 \
    --lr 1e-4 \
    --save_path best_model.pth
This will:
Load TUAB training data
Apply augmentation
Train with subject-wise splitting
Save the best model checkpoint

4. Evaluating the Model
Place evaluation .npz files inside:
data/TUAB/eval/
Run:
python evaluate.py \
    --data_dir data/TUAB \
    --model_path best_ensemble_model_optuna.pth
You will see:
Epoch-level MAE and R²
Subject-level MAE and R²
Error summaries
Optional explainability:
python evaluate.py --explainability shap
python evaluate.py --explainability gradcam
Outputs will be saved in outputs/.

5. Notes
TUAB dataset is not included and must be downloaded manually.
The project requires GPU for faster inference and training.
All experiments use subject-wise splitting for fairness and reproducibility.