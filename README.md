# ECG-Based Heart Disease Classification Using Machine Learning

A multi-label ECG classification project built with Python and the PTB-XL dataset. The notebook combines ECG signal preprocessing, handcrafted feature extraction, RFECV-based feature selection, and a Random Forest Classifier Chain.

> **Important:** This is an academic/research project, not a medical device. Its outputs are not a diagnosis and must not be used for clinical decisions.

## Project highlights

- Uses the **PTB-XL 1.0.3** 12-lead ECG dataset and its 100 Hz recordings.
- Uses the dataset's predefined patient-aware folds: folds **1–8** for training, fold **9** for validation, and fold **10** for testing.
- Maps diagnostic SCP statements to five diagnostic superclasses: **CD**, **HYP**, **MI**, **NORM**, and **STTC**.
- Applies a **0.5–40 Hz Butterworth bandpass filter** and median-beat artifact replacement.
- Extracts time/morphology, FFT, db4 wavelet, VCG, HRV, clinical interval, shape, demographic, and optional 12SL features.
- Uses **RFECV** with a Random Forest estimator and macro-F1 scoring for feature selection.
- Trains a **Random Forest Classifier Chain** and tunes class-specific decision thresholds on the validation fold using **F-beta (β = 1.5)**.
- Evaluates the final predictions using precision, recall, F1-score, ROC-AUC, PR-AUC, sensitivity, specificity, and balanced accuracy.

## Repository structure

```text
heart-disease-prediction/
├── heart_disease_prediction.ipynb   # Complete project implementation
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   └── README.md                    # Dataset download and placement instructions
└── results/
    └── README.md                    # Generated figures and metric tables go here
```

The PTB-XL waveform files are not included in this repository. Download them separately and follow the instructions in [`data/README.md`](data/README.md).

## Dataset

**PTB-XL, version 1.0.3**  
Official dataset page: <https://physionet.org/content/ptb-xl/1.0.3/>  
DOI: <https://doi.org/10.13026/kfzx-aw45>  
License: Creative Commons Attribution 4.0 International (CC BY 4.0).

The notebook uses the 100 Hz signal files (`records100/`), the metadata file (`ptbxl_database.csv`), and the SCP statement mapping file (`scp_statements.csv`). The optional `12sl_features.csv` is an additional feature file expected by the notebook if available; it is not required to download the core PTB-XL files. When that optional file is absent, the notebook's current code falls back to a 10-column zero-filled feature array.

## Methodology

### 1. Preprocessing

1. Load the PTB-XL metadata and 12-lead ECG recordings at 100 Hz.
2. Convert the SCP diagnostic codes into the five diagnostic superclasses using `scp_statements.csv`.
3. Fill missing age, sex, height, and weight values using the notebook's existing median/mode imputation logic.
4. Apply a fourth-order Butterworth bandpass filter from 0.5 Hz to 40 Hz.
5. Detect candidate R-peaks and replace beats whose deviation from the median beat exceeds the notebook's mean-plus-two-standard-deviation criterion.

### 2. Feature extraction

The notebook builds a combined feature vector from:

- Time-domain and morphology statistics
- FFT spectral features
- Discrete Wavelet Transform features using `db4`
- Vectorcardiographic (VCG) features
- Heart Rate Variability (HRV) features using NeuroKit2
- Clinical interval features (PR, QRS, QT, QTc, P-wave duration, and T-wave duration)
- Signal-shape features
- Demographic metadata
- Optional 12SL features

In the saved notebook run, the initial feature matrix contained **1,199 features**. That count included 782 optional 12SL features. If `12sl_features.csv` is not supplied, the existing fallback uses 10 placeholder columns and the initial feature count will be different.

### 3. Feature selection

RFECV uses a Random Forest estimator (`n_estimators=50`, `max_depth=10`), 3-fold cross-validation, macro-F1 scoring, and a 5% elimination step. In the saved notebook run, RFECV retained **196 features**. This is a recorded result from the supplied notebook execution, not a guarantee for every environment or optional-feature configuration.

### 4. Classification and threshold tuning

The classifier is a Random Forest Classifier Chain with 300 trees, `max_depth=15`, `max_features='sqrt'`, `min_samples_split=20`, `min_samples_leaf=8`, `max_samples=0.8`, and `class_weight='balanced_subsample'`. The notebook chooses a separate threshold for each class using validation-fold F-beta (β = 1.5), then applies those thresholds to the held-out test fold.

## Recorded results

The following values are transcribed from the saved output in the supplied notebook. They are provided as a reference for that recorded run; rerun the notebook to reproduce results in your own environment.

| Diagnostic class | Precision | Recall | F1-score | Support | ROC-AUC | PR-AUC |
|---|---:|---:|---:|---:|---:|---:|
| CD | 0.64 | 0.84 | 0.73 | 496 | 0.9121 | 0.8209 |
| HYP | 0.53 | 0.71 | 0.60 | 262 | 0.9084 | 0.6732 |
| MI | 0.63 | 0.88 | 0.73 | 550 | 0.9262 | 0.8262 |
| NORM | 0.74 | 0.96 | 0.84 | 963 | 0.9418 | 0.9200 |
| STTC | 0.64 | 0.84 | 0.73 | 521 | 0.9263 | 0.7998 |
| **Micro average** | **0.66** | **0.88** | **0.75** | **2,792** | — | — |
| **Macro average** | **0.63** | **0.85** | **0.72** | **2,792** | — | — |
| **Weighted average** | **0.66** | **0.88** | **0.75** | **2,792** | — | — |
| **Samples average** | **0.72** | **0.87** | **0.76** | **2,792** | — | — |

Validation-selected class thresholds in the saved run were CD 0.35, HYP 0.40, MI 0.35, NORM 0.20, and STTC 0.40.

## Research Publication

A related research manuscript based on this project has been **accepted for publication** and is currently awaiting online publication. Publication details will be updated once available.

## Installation

Use Python 3.10 or newer in a virtual environment (recommended).

```bash
python -m venv .venv
```

Activate the environment:

**Windows PowerShell**

```powershell
.\.venv\Scripts\Activate.ps1
```

**macOS / Linux**

```bash
source .venv/bin/activate
```

Install the dependencies:

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

## Dataset setup

1. Download PTB-XL version 1.0.3 from the official [PhysioNet dataset page](https://physionet.org/content/ptb-xl/1.0.3/).
2. Extract the dataset so that the following files and folder are available together:

```text
ptb-xl-a-large-publicly-available-electrocardiography-dataset-1.0.3/
├── ptbxl_database.csv
├── scp_statements.csv
├── records100/
└── records500/
```

3. By default, place that folder under the repository's `data/` directory. Alternatively, set the `PTBXL_DATA_DIR` environment variable to the dataset folder.

**Windows PowerShell example**

```powershell
$env:PTBXL_DATA_DIR = "D:\datasets\ptb-xl-a-large-publicly-available-electrocardiography-dataset-1.0.3"
```

**macOS / Linux example**

```bash
export PTBXL_DATA_DIR="/path/to/ptb-xl-a-large-publicly-available-electrocardiography-dataset-1.0.3"
```

The environment variable must be set in the same terminal session from which Jupyter is started. You can also edit the `PTBXL_DATA_DIR` setting in the first notebook cell.

## Run the notebook

From the repository root:

```bash
jupyter notebook
```

Open `heart_disease_prediction.ipynb` and run the cells from top to bottom. The notebook includes retained outputs from the supplied run for reference; rerun the notebook to regenerate them. ECG feature extraction and RFECV can be computationally intensive. The first data-loading step reads the waveform records, so make sure the dataset is fully downloaded and extracted before running.

After the final cell runs, the notebook creates the following files in `results/`:

- Five figures: class distribution, preprocessing sequence, RFECV curve, classification report heatmap, and clinical metrics chart (PNG, TIFF, and PDF formats).
- `classification_report.csv`
- `clinical_metrics.csv`
- `validation_thresholds.csv`

## Citation and attribution

Please cite the PTB-XL dataset when using it:

Wagner, P., Strodthoff, N., Bousseljot, R.-D., Kreiseler, D., Lunze, F. I., Samek, W., & Schaeffter, T. (2020). PTB-XL, a large publicly available electrocardiography dataset. *Scientific Data*, 7, 154. <https://doi.org/10.1038/s41597-020-0495-6>

Review the dataset's CC BY 4.0 terms on the [official PhysioNet page](https://physionet.org/content/ptb-xl/1.0.3/) before redistribution or reuse. The dataset license does not automatically determine the license for this project's code; no code license file has been selected in this repository yet.

## Limitations

- This is a multi-label classification experiment on an openly available ECG dataset, not a clinically validated diagnostic system.
- Performance depends on the dataset release, installed package versions, available optional 12SL features, and execution environment.
- Handcrafted HRV and interval features depend on automated peak detection and should not be interpreted as clinically verified measurements.
- The notebook's RFECV uses `cv=3` within the training fold; the outer train/validation/test partition follows the predefined PTB-XL folds.

## Author

Arijeet Purkayastha, Adarsh Pradhan, Ayush Das
Github: https://github.com/Arijeet0615
