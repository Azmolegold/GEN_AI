# Gen_AI
# Sign Language Translation AI

Project to train a simple Convolutional Neural Network (CNN) that recognizes ASL alphabet letters, and a real-time application (to be added) that uses OpenCV + MediaPipe for webcam-based recognition.

**Overview**
- Uses the ASL Alphabet dataset from Kaggle (folder-per-class).
- Training script: `train_model.py` — builds a 3-conv-layer CNN and trains it.
- Real-time script: `realtime_predict.py` — will use MediaPipe to detect hand region and predict (to be implemented after confirmation).

**Project Structure**

sign-language-ai/
  data/                      # dataset (not included)
  model/                     # saved models and plots
  train_model.py
  realtime_predict.py        # (will be added after confirmation)
  utils.py
  requirements.txt
  README.md
```

**Dataset**
- ASL Alphabet dataset on Kaggle: https://www.kaggle.com/grassknoted/asl-alphabet
- Download and extract so you have a folder with subfolders per letter, e.g. `data/asl_alphabet_train/A/` etc.

**Installation**
1. Create a Python 3.9+ virtual environment and activate it.
2. Install dependencies:

```powershell
python -m pip install -r requirements.txt
```

**Train model**
Example command:

```powershell
python train_model.py --data_dir data/asl_alphabet_train --model_dir model --epochs 20 --batch_size 32
```

Outputs:
- `model/sign_language_model.h5` (best checkpoint)
- `model/sign_language_model_final.h5` (final saved model)
- `model/plots/accuracy.png`, `model/plots/loss.png`, `model/plots/confusion_matrix.png`
- `model/classification_report.txt`

**Run real-time recognition**
- The real-time script (`realtime_predict.py`) will be added after you confirm. It will:
  - Use MediaPipe Hands to get hand region
  - Preprocess the image to 64x64 and normalize
  - Use the trained `sign_language_model.h5` to predict letters in real-time
  - Provide a text-builder buffer with keyboard controls (SPACE, BACKSPACE, ESC)

**Performance & Metrics**
- The training script saves accuracy/loss plots and prints a confusion matrix and classification report.

**Future improvements / optional enhancement**
- Use transfer learning (MobileNetV2, EfficientNet, or ResNet50) with input size 160–224 and fine-tuning.
- Augment dataset with rotations, brightness changes, and random crops.
- Use temporal smoothing (running-vote) across frames in realtime to stabilize predictions.

If you want, I can now implement `realtime_predict.py` (webcam+MediaPipe) — confirm and I'll write it next.
#
