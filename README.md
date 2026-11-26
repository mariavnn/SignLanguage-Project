# ✋ Sign Language Recognition – Computer Vision with Python

A real-time sign language recognition system that uses your webcam to detect hand gestures and translate them into letters and words.

It covers the full machine learning pipeline: **data collection → feature extraction → model training → real-time inference**.

## ✨ Features
- Recognizes **27 signs** in real time:
  - **18 letters:** A, B, C, D, E, F, I, K, L, O, Q, R, T, U, V, W, X, Y
  - **9 words:** Triste, Hospital, Profesor, Silencio, Bien, Mal, Seis, Siete, Ocho
- Custom dataset built from scratch: **2,700 images** (100 per sign) captured with a webcam.
- Hand landmark detection with MediaPipe (21 key points per hand, up to 2 hands).
- Classification with a Random Forest model trained with scikit-learn.
- Live video overlay with the detected hand skeleton and the predicted sign.

## 🧠 How it works

```
Webcam ──► collectData.py ──► create_dataset.py ──► train_model.py ──► inference_classifier.py
           (capture images)   (extract landmarks)   (train model)      (real-time prediction)
```

1. **`collectData.py`** – Opens the webcam and captures 100 images per sign, saving each sign in its own folder (`data/0`, `data/1`, …).
2. **`create_dataset.py`** – Runs MediaPipe Hands on every image and extracts the (x, y) coordinates of each hand landmark. Saves features and labels to `data.pickle`.
3. **`train_model.py`** – Normalizes feature length, splits the data (80% train / 20% test, stratified), trains a `RandomForestClassifier` and prints the accuracy. Saves the model to `model.p`.
4. **`inference_classifier.py`** – Reads the webcam in real time, extracts landmarks from each frame and predicts the sign with the trained model.

## 🛠️ Tech stack
- **Python**
- **OpenCV** – video capture and image processing
- **MediaPipe** – hand landmark detection
- **scikit-learn** – Random Forest classifier, train/test split, accuracy metrics
- **NumPy** – data handling

## 🚀 Run locally

1. Clone the repository
   ```bash
   git clone https://github.com/mariavnn/SignLanguage-Project.git
   cd SignLanguage-Project
   ```
2. Create and activate a virtual environment
   ```bash
   python -m venv env
   # Windows
   env\Scripts\activate
   # macOS / Linux
   source env/bin/activate
   ```
3. Install dependencies
   ```bash
   pip install -r requirements.txt
   ```
4. Try the pre-trained model (a webcam is required)
   ```bash
   python inference_classifier.py
   ```

### Train with your own signs
```bash
python collectData.py        # capture images for new signs
python create_dataset.py     # extract hand landmarks
python train_model.py        # train and evaluate the model
python inference_classifier.py
```
> If you add new signs, update `labels_dict` in `inference_classifier.py`.

## 📚 What I learned
- Building a complete ML pipeline, from raw data collection to a working real-time application.
- Using pose/landmark detection as features instead of raw pixels, which makes the model lighter and faster.
- Training and evaluating a classification model with scikit-learn.
- Working with real-time video streams in OpenCV.

## 🔮 Next steps
- Recognize dynamic signs (movement-based) with sequence models.
- Add sentence building from consecutive signs.
- Expand the dataset with more people and lighting conditions.

## 🙌 Credits
Inspired by [this computer vision tutorial](https://youtu.be/MJCSjXepaAM), extended with a custom dataset of 27 signs.

## 👩‍💻 Author
**Victoria Nieto** – [GitHub](https://github.com/mariavnn) · [LinkedIn](https://www.linkedin.com/in/victoria-nieto-859aa3289)



