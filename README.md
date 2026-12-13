# 🎙️ Speech Emotion Recognition (SER) from Audio Data Using LSTM Model

This repository contains the official source code and implementation for my B.Sc. in Computer Science and Engineering (CSE) thesis, which was subsequently published in the **International Journal of Advanced Computer Science and Applications (IJACSA)**.

The project focuses on **Speech Emotion Recognition (SER)**, utilizing **Mel-Frequency Cepstral Coefficients (MFCCs)** and a **TimeDistributed + Long Short-Term Memory (LSTM)** neural network to classify human emotions from `.wav` audio signals, paired with an interactive **Tkinter desktop GUI** for live inference.

> 📄 **Published Paper:** *Speech Emotion Recognition from Audio Data Using LSTM Model* — IJACSA, Vol. 16, No. 7 (2025)  
> 🔗 **[Read Publication](https://thesai.org/Publications/ViewPaper?Volume=16&Issue=7&Code=IJACSA&SerialNo=26)** | **DOI:** `10.14569/IJACSA.2025.0160726`

---

## 📌 Project Abstract
The capacity to comprehend and interact with others through language is a uniquely valuable human ability. Because emotions are crucial to communication, humans are highly trained to recognize and interpret them. However, due to the subjective nature of human mood, emotion recognition remains highly challenging for computers.

While existing approaches utilize images, text, and multimodal inputs, this work specifically targets **audio datasets** to establish accurate human emotion classification across six emotion categories (**Angry, Disgust, Fear, Happy, Neutral, Sad**). We implement an LSTM-based architecture trained and evaluated on two benchmark datasets:
1. **TESS** (Toronto Emotional Speech Set)
2. **RAVDESS** (Ryerson Audio-Visual Database of Emotional Speech and Song)

---

## 📊 Performance & Results

Our trained LSTM model achieved robust accuracy rates across both distinct and combined datasets:

| Dataset Evaluation | Accuracy Rate |
| :--- | :--- |
| **TESS Dataset** | **98.05%** |
| **RAVDESS Dataset** | **91.25%** |
| **Combined Datasets** | **87.66%** |

These results highlight the effectiveness of the LSTM model in processing sequential MFCC audio features and its generalized capability across varied speech datasets.

---

## 🧠 Model & Application Pipeline

* **Audio Feature Extraction:** Extracts **13 MFCC features** (`n_mfcc=13`) per `.wav` file using `librosa` (`kaiser_fast` resampling) and computes mean temporal representations.
* **Neural Network Architecture (`TensorFlow/Keras`):**
  * `TimeDistributed(Dense(256, activation='relu'))` + `Dropout(0.5)`
  * `LSTM(128)` + `Dropout(0.5)`
  * `Dense(num_classes, activation='softmax')` trained with `Adam` optimizer and `sparse_categorical_crossentropy` loss (`75` epochs, `batch_size=32`).
* **Evaluation & Diagnostics:** Generates class distribution pie charts, Seaborn confusion matrices, and training/validation accuracy & loss plots.
* **Desktop GUI (`Tkinter`):** Interactive interface allowing users to upload `.wav` audio files, view predicted emotions with emoji feedback, and track prediction history.

---

## 🚀 Getting Started

### Prerequisites
Ensure you have **Python 3.8+** installed. Install the required packages using:
```bash
pip install librosa numpy scikit-learn tensorflow pydub sounddevice pillow matplotlib seaborn
```

### Dataset & Asset Structure
Download the **TESS** and/or **RAVDESS** datasets from their official sources and organize your directory as follows:
```text
├── datasets/
│   ├── RAVDESS/
│   └── TESS/
├── icons/          # Emoji PNG assets (happy.png, sad.png, angry.png, etc.)
└── ser_lstm.py     # Main training, evaluation, and Tkinter GUI script
```

### Running the Project
1. Update the dataset and emoji icon folder paths inside the script to match your local `./datasets/` and `./icons/` directories.
2. Run the script to extract MFCC features, train and evaluate the LSTM model, generate performance plots, and launch the desktop GUI:
```bash
python ser_lstm.py
```

---

## 🎓 Publication & Thesis Context
* **Authors:** Md. Mahbub-Or-Rashid, Akash Kumar Nondi, Abdullah Al Sadnun, Md. Anwar Hussen Wadud, T M Amir Ul Haque Bhuiyan, Md. Saddam Hossain
* **Degree:** Bachelor of Science in Computer Science and Engineering (B.Sc. in CSE)
* **Institution:** Bangladesh University of Business and Technology (BUBT)
* **Journal Citation:** *International Journal of Advanced Computer Science and Applications (IJACSA)*, Vol. 16, No. 7, pp. 244–251, 2025.
