# Final summary: EEG Signal Analysis for Seizure Detection

This file explains the whole project in plain English: what it does, how it works, what I tried, and what the results are. The facts come from the notebooks and the README in this repo.

## 1. Summary

- **Task:** Tell seizure brain signals apart from normal brain signals.
- **Data:** The Preprocessed CHB-MIT Scalp EEG Database: recordings from children with epilepsy, 23 channels, 256 samples each second.
- **Method:** Cut the signal into 1-second windows. Calculate simple numbers (features) for each window. Train classic machine-learning models on those numbers.
- **Best result:** 97.8% accuracy on a held-out 20% of the windows, with a nearest-neighbour model on time features.
- **Important limit:** The test windows come from the same patients and the same recordings as the training windows. So 97.8% is probably higher than the score on a new patient.

## Words used in this file

| Word | Meaning |
|---|---|
| **EEG** | A recording of the electrical activity of the brain, made with electrodes on the scalp. Each electrode gives 1 channel. |
| **Window** | A 1-second piece of the signal (256 samples from each of the 23 channels). |
| **Feature** | A number that describes a window, for example the average or the energy of 1 channel. |
| **Time features** | Features from the raw signal values. |
| **Frequency features** | Features from the rhythms in the signal (slow and fast waves). |
| **KNN** | K-Nearest Neighbours. It gives a new window the label of the most similar training windows. |
| **Boosting (HGB, LightGBM)** | Many small decision trees. Each new tree fixes the errors of the trees before it. |
| **Accuracy** | The share of test windows with the correct label. |
| **Recall** | The share of real seizure windows that the model finds. |
| **Cross-validation** | Split the training data into 5 parts. Train on 4 parts and check on the 5th, in turn. |

## 2. Final algorithm and model

- **Best model:** KNN with 1 neighbour and the "Manhattan" distance (the sum of the differences of all features).
- **Best features:** 15 time features for each of the 23 channels.
- **Other strong models:** HistGradientBoosting (97% accuracy) and LightGBM (96% accuracy).

## 3. Inputs and outputs

| | What it is |
|---|---|
| **Input** | 1 window: 1 second (256 samples) from 23 channels. Windows overlap by 50%. |
| **Time features** | For each channel: mean, standard deviation, variance, max, min, peak-to-peak, skewness, kurtosis, zero crossings, energy, RMS, 3 Hjorth parameters, and line length. |
| **Frequency features** | Power spectral density, band power (delta to gamma), dominant frequency, entropy, and wavelet features. I tested each set alone. |
| **Output** | 1 label for the window: 1 = the window touches a seizure, 0 = no seizure. |

**1 example.** 1 window is a table of 256 x 23 numbers. The code turns it into 23 x 15 = 345 time features. The model finds the 1 training window with the closest 345 numbers, and copies its label. The output is 1 number: 1 (seizure) or 0 (no seizure).

## 4. Libraries and frameworks

- Python, NumPy, pandas
- SciPy (Welch's method for the frequency features, entropy), PyWavelets (wavelet features)
- scikit-learn (KNN, HistGradientBoosting, Pipeline, GridSearchCV, StandardScaler, SimpleImputer), LightGBM
- SHAP (shows which features a model uses), Matplotlib (plots, ROC curves, confusion matrices)

## 5. Training pipeline

1. Load the preprocessed CHB-MIT CSV file (23 EEG channels and an `Outcome` column).
2. Cut the signal into 1-second windows with 50% overlap.
3. Label each window: 1 if any sample in the window is a seizure, else 0.
4. Calculate the time features or 1 set of frequency features for each window.
5. Shuffle and split: 80% for training, 20% for the final test, with the same class balance in both parts.
6. Scale the features (StandardScaler).
7. Search the model settings with 5-fold cross-validation (GridSearchCV).
8. Score the best model once on the 20% test part.

## 6. How I checked the model

**Data split**

- **Training:** 13,105 windows. **Test:** 3,277 windows (1,638 normal and 1,639 seizure). The split keeps the 50% / 50% balance in both parts.
- **Settings search:** 5-fold cross-validation inside the training part only.
- **Nested cross-validation** (a 2nd check that repeats the settings search inside each fold): KNN accuracy 97.3% (± 0.7%). This agrees with the test score.

**Weak point of the split (a guess, not tested):** The split is by window, not by patient. Windows overlap by 50%, so a test window can share half of its samples with a training window. The best KNN uses only 1 neighbour, so it can find this near-copy. This can make the score higher than on a new patient. The repo already has code that calculates features for each patient separately, so a split by patient is possible.

**How I stopped overfitting**

- KNN: the settings search tried 1 to 9 neighbours. It picked 1, which is the most sensitive setting.
- HistGradientBoosting: early stop on a 10% check part, tree depth limit (3 or none), at least 20 or 50 windows in each leaf, and an optional L2 penalty (0.1).
- LightGBM: tree size limits (50 leaves, depth 15), at least 50 windows in each leaf, row sampling (80% or 100%), feature sampling (80%), and L1/L2 penalties (0 or 0.1).

**Error analysis**

- KNN test results: normal windows recall 98%, seizure windows recall 97%. So the model misses about 3 of each 100 seizure windows.
- SHAP plots show which features the boosting models use most.
- The repo has no check of errors by patient or by seizure length.

## 7. What I tried

All results use the same type of 20% test split (3,277 windows).

| Features and model | What it is | Test accuracy | What I learned |
|---|---|---|---|
| Time features + KNN | 15 simple statistics for each channel | **97.8%** | Simple statistics carry most of the signal. |
| Time features + HistGradientBoosting | The same features, boosted trees | 97% (ROC AUC 0.995) | Trees match KNN closely. |
| Time features + LightGBM | The same features, another boosted-tree library | 96% (ROC AUC 0.994) | Same level as the other models. |
| Wavelet features + KNN | Signal energy at several time scales | 97.4% | The best frequency-type feature set. |
| Band power + KNN | Strength of 5 brain-wave bands (delta to gamma) | 95.2% | Strong, and easy to explain. |
| Power spectral density + KNN | Strength at each frequency | 90.7% | Good, but less than band power. |
| Entropy + KNN | How irregular the signal is | 80.4% | Weaker alone. |
| Dominant frequency + KNN | The strongest frequency of each channel | 71.8% | 1 number for each channel is not enough. |

## 8. Problems and fixes

| Problem | Fix |
|---|---|
| The data file was ordered by outcome. | Shuffle the rows before the split. |
| Entropy features had empty values. | Add an imputer (fills empty values) to the pipeline. |
| Many windows x 23 channels x 15 features is a lot of work. | Calculate each feature for all 23 channels at once with NumPy. |
| Seizure and normal windows had to stay balanced. | Keep the 50% / 50% balance with a stratified split. |

## 9. How to repeat the result

| Item | What the repo has |
|---|---|
| Random seed | 42 for the shuffle, the split, and the cross-validation. |
| Library versions | Not fixed. There is no `requirements.txt` file. |
| Data | Not in the repo. The notebooks read the CSV file from a folder on my Mac, so the path must be changed. |
| Tests | No tests. |
| How to run | Run `Time_feature_CODE/Time_FEATURE_FINAL.ipynb` to make the features, then the notebooks in `Models_CODE/`. |

## 10. Impact and results

| Result | Value | Source |
|---|---|---|
| Best test accuracy | 97.8% (time features + KNN) | [Models_CODE/Models-Time Features/KNN.ipynb](Models_CODE/Models-Time%20Features/KNN.ipynb) |
| Nested cross-validation accuracy | 97.3% (± 0.7%) | Same notebook |
| Best frequency-feature accuracy | 97.4% (wavelet + KNN) | [Models_CODE/Models-Frequency Features/KNN.ipynb](Models_CODE/Models-Frequency%20Features/KNN.ipynb) |
| Test size | 3,277 windows (1,638 and 1,639 for each class) | Same notebooks |

## 11. Lessons learned

- Simple time features and a simple model can work very well on this data.
- Test each feature set alone first. It shows which signal matters.
- Split by patient to measure how the model works on a new person. Overlapping windows must not cross the split.
- Shuffle ordered data before a split.
- Save a `requirements.txt` file and use relative data paths, so another person can run the notebooks.
