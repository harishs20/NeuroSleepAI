# NeuroSleep AI 🧠

**A deep learning-based sleep stage classification system using EEG, EOG and EMG signals.**

NeuroSleep AI is an experimental machine learning project that explores automated sleep-stage classification using physiological signals from the Sleep-EDF Expanded dataset.

The project investigates how different combinations of EEG, EOG and EMG signals affect classification performance using traditional machine learning and deep learning approaches.

## 🎯 Project Objectives

- Process and analyse polysomnography (PSG) recordings.
- Extract meaningful features from EEG signals.
- Build a traditional machine learning baseline.
- Develop a 1D Convolutional Neural Network (CNN).
- Investigate the impact of combining EEG, EOG and EMG signals.
- Evaluate performance across five sleep stages.

## 💤 Sleep Stages

The model classifies sleep epochs into five categories:

| Label | Sleep Stage |
|---|---|
| W | Wake |
| N1 | NREM Stage 1 |
| N2 | NREM Stage 2 |
| N3 | NREM Stage 3 |
| REM | Rapid Eye Movement |

Original Rechtschaffen and Kales stages 3 and 4 are merged into N3.

## 📊 Dataset

**Sleep-EDF Expanded Dataset**

Source: [PhysioNet – Sleep-EDF Expanded](https://physionet.org/content/sleep-edfx/1.0.0/)

The current experiments use recordings from 10 subjects.

Dataset summary:
- Total valid epochs: 27,464
- Epoch duration: 30 seconds
- Sampling frequency: 100 Hz
- EEG channels: Fpz-Cz and Pz-Oz
- Additional signals: Horizontal EOG and submental EMG
- Five classification categories

Movement and unscored epochs are excluded.

The dataset is not included in this repository. Download it from PhysioNet and place the recordings in the appropriate local data directory.

## ⚙️ Methodology

### 1. Data preprocessing
- Load PSG and hypnogram recordings using MNE.
- Apply signal filtering.
- Segment recordings into fixed 30-second epochs.
- Map hypnogram annotations to five sleep-stage labels.
- Combine recordings from multiple subjects.

### 2. Feature extraction
Welch Power Spectral Density (PSD) is used to extract frequency-domain features.

Frequency bands:
- Delta: 0.5–4 Hz
- Theta: 4–8 Hz
- Alpha: 8–12 Hz
- Sigma: 12–16 Hz
- Beta: 16–30 Hz

Additional spectral and Hjorth features were explored.

### 3. Machine learning baseline
A Random Forest classifier was implemented using extracted features.

### 4. Deep learning
A 1D CNN was developed using PyTorch to learn representations directly from physiological signals.

### 5. Channel ablation study
Four input configurations were investigated:

1. EEG
2. EEG + EOG
3. EEG + EMG
4. EEG + EOG + EMG

The experiments use subject-wise training, validation and test partitions to reduce subject-level data leakage.

## 📈 Experimental Results

### Channel ablation — validation performance

| Input Configuration | Accuracy | Macro F1 |
|---|---:|---:|
| EEG | 90.9% | 67.07% |
| EEG + EOG | 90.8% | 70.34% |
| EEG + EMG | 91.0% | 70.06% |
| EEG + EOG + EMG | **92.0%** | **72.68%** |

The EEG + EOG + EMG configuration achieved the highest validation macro-F1 in the current experiments.

### Exploratory test evaluation

Best four-channel CNN:

| Metric | Result |
|---|---:|
| Accuracy | 87.88% |
| Macro F1 | 72.41% |
| Weighted F1 | 89.43% |

Class-wise F1:

| Sleep Stage | F1-score |
|---|---:|
| Wake | 94.95% |
| N1 | 28.70% |
| N2 | 87.98% |
| N3 | 86.77% |
| REM | 63.62% |

N1 remains a challenging minority class.

**Evaluation note:** The test subjects were examined in earlier experiments. Therefore, these test results are exploratory and should not be interpreted as an untouched final evaluation. Further subject-wise cross-validation is planned.

## 🛠️ Technology Stack

- Python
- NumPy
- Pandas
- MNE-Python
- SciPy
- Scikit-learn
- PyTorch
- Matplotlib
- Jupyter Notebook

## 📁 Project Structure

```text
NeuroSleepAI/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   ├── 01_dataset_exploration.ipynb
│   ├── 02_signal_preprocessing.ipynb
│   ├── 03_multi_subject_dataset.ipynb
│   ├── 04_feature_extraction.ipynb
│   └── 05_deep_learning.ipynb
│
├── src/
├── app/
├── models/
├── reports/
│
├── requirements.txt
├── .gitignore
└── README.md
```

Dataset files, processed arrays and model checkpoints are excluded from version control.

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/harishs20/NeuroSleepAI.git
cd NeuroSleepAI
```

### 2. Create a virtual environment

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Download the dataset

Download Sleep-EDF Expanded from PhysioNet and place the required PSG and hypnogram files under:

```text
data/raw/sleep-edf/
```

### 5. Run the notebooks

Start Jupyter:

```bash
jupyter notebook
```

Run the notebooks in numerical order, beginning with dataset exploration.

## 🔬 Future Work

- Subject-wise cross-validation for more robust evaluation.
- Improve minority-class recognition, particularly N1.
- Experiment with alternative CNN architectures.
- Investigate class imbalance handling techniques.
- Evaluate additional physiological channels.
- Develop an interactive Streamlit application for sleep-stage predictions.

## ⚠️ Disclaimer

NeuroSleep AI is an educational and experimental machine learning project. It is not a clinically validated diagnostic system and must not be used for medical diagnosis or treatment decisions.

## 👨‍💻 Author

**Harish Sivanthilingam**

GitHub: [@harishs20](https://github.com/harishs20)

---

If you find this project interesting, feel free to explore the notebooks and follow its development.