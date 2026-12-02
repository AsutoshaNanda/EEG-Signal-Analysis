# Final summary: EEG Signal Analysis for Seizure Detection

This file explains the whole project in plain English: what it does, how it works, what I tried, and what the results are. The facts come from the notebooks and the README in this repo.

## 1. Summary

- **Task:** Tell seizure brain signals apart from non-seizure brain signals.
- **EEG:** A recording of the electrical activity of the brain, made with electrodes on the scalp.
- **Data:** The Preprocessed CHB-MIT Scalp EEG Database (23 channels, 256 samples each second, children with epilepsy).
- **Method:** Cut the signal into 1-second windows. Calculate simple numbers (features) for each window. Train classic machine-learning models on those numbers.
- **Best result:** K-Nearest Neighbours on time features gave 97.8% accuracy on a held-out 20% of the windows.

## 2. Final algorithm and model

- **Best model:** K-Nearest Neighbours (KNN). It labels a new window with the label of the most similar windows in the training data.
- **Best features:** Time features (statistics of the raw signal in each window).
- **Other strong models:** HistGradientBoosting (97% accuracy) and LightGBM (96% accuracy). Both are tree-based boosting models: many small decision trees, each one fixes the errors of the ones before it.

## 3. Inputs and outputs

| | What it is |
|---|---|
| **Input** | 1 window of EEG: 1 second (256 samples) from 23 channels. Windows overlap by 50%. |
| **Features (time)** | For each channel: mean, standard deviation, variance, max, min, peak-to-peak, skewness, kurtosis, zero crossings, energy, RMS, 3 Hjorth parameters, and line length. |
| **Features (frequency)** | Power spectral density, band power (delta to gamma), dominant frequency, entropy, and wavelet features. Each set was tested alone. |
| **Output** | 1 label for the window: 1 = the window touches a seizure, 0 = no seizure. |

## 4. Libraries and frameworks

- Python, NumPy, pandas
- SciPy (Welch's method for the frequency features, entropy)
- PyWavelets (`pywt`, wavelet features)
- scikit-learn (KNN, HistGradientBoosting, Pipeline, GridSearchCV, StandardScaler, SimpleImputer)
- LightGBM
- SHAP (explains which features a model uses)
- Matplotlib (plots, ROC curves and confusion matrices)

## 5. Training pipeline

1. Load the preprocessed CHB-MIT CSV file (23 EEG channels and an `Outcome` column).
2. Cut the signal into 1-second windows with 50% overlap.
3. Label each window: 1 if any sample in the window is a seizure, else 0.
4. Calculate the time features or 1 set of frequency features for each window.
5. Shuffle and split: 80% for training, 20% for the final test, with the same class balance in both parts.
6. Scale the features (StandardScaler).
7. Search the model settings with 5-fold cross-validation (GridSearchCV).
8. Score the best model once on the 20% test part (accuracy, precision, recall, confusion matrix).

## 6. What I tried

All results are KNN accuracy on the same type of 20% test split (3,277 windows), unless the row says otherwise.

| Features and model | Test accuracy | What it taught me |
|---|---|---|
| Time features + KNN | **97.8%** | Simple statistics carry most of the signal. |
| Time features + HistGradientBoosting | 97% (ROC AUC 0.995) | Trees match KNN closely. |
| Time features + LightGBM | 96% (ROC AUC 0.994) | Same level as the other models. |
| Wavelet features + KNN | 97.4% | The best frequency-type feature set. |
| Band power + KNN | 95.2% | Strong, and easy to explain. |
| Power spectral density + KNN | 90.7% | Good, but less than band power. |
| Entropy + KNN | 80.4% | Weaker alone. |
| Dominant frequency + KNN | 71.8% | 1 number per channel is not enough. |

## 7. Problems and fixes

| Problem | Fix |
|---|---|
| The data file was ordered by outcome. | Shuffle the rows before the split. |
| Entropy features had empty values. | Add an imputer (fills empty values) to the pipeline. |
| Many windows x 23 channels x 15 features is a lot of work. | Calculate each feature for all 23 channels at once with NumPy (skewness and kurtosis by hand). |
| Seizure and non-seizure windows had to be balanced. | The dataset is balanced (50% / 50%). I kept the balance with a stratified split. |

**Not proven (a guess):** The split is by window, not by patient. Windows from the same patient and the same seizure can be in both the training part and the test part. This can make the scores higher than on a new patient. A patient-wise split is the next test.

## 8. My own contribution

All commits in this repo are mine. The repo does not say if this was a team project. If it was, the team split is not recorded in the repo.

## 9. Impact and results

| Result | Value | Source |
|---|---|---|
| Best test accuracy | 97.8% (time features + KNN) | [Models_CODE/Models-Time Features/KNN.ipynb](Models_CODE/Models-Time%20Features/KNN.ipynb) |
| Best frequency-feature accuracy | 97.4% (wavelet + KNN) | [Models_CODE/Models-Frequency Features/KNN.ipynb](Models_CODE/Models-Frequency%20Features/KNN.ipynb) |
| Test size | 3,277 windows (1,638 and 1,639 per class) | Same notebooks |
| Rank or grade | Not recorded in the repo | - |

## 10. Lessons learned

- Simple time features and a simple model can work very well on this data.
- Test each feature set alone first. It shows which signal matters.
- Split by patient to measure how the model works on a new person.
- Shuffle ordered data before a split.
