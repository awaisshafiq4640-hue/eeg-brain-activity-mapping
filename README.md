# EEG Signal Processing, Brain Activity Mapping and Machine Learning

**Muhammad Awais Shafiq**  
Master 2 PRIDI — University of Strasbourg, France

## Overview

This project presents an end-to-end computational investigation of
electroencephalography (EEG), combining biomedical signal processing,
spectral feature extraction, spatial brain activity mapping, functional
connectivity, inverse source estimation and machine learning.

Unlike purely synthetic simulations, this project uses real
multichannel EEG recordings from the PhysioNet database.

## Objectives

- Process real multichannel EEG recordings.
- Investigate physiological EEG frequency bands.
- Implement digital filtering and artifact rejection.
- Extract quantitative spectral biomarkers.
- Perform time-frequency analysis.
- Map spatial distributions of EEG activity.
- Investigate sensor-level functional connectivity.
- Solve a regularized EEG inverse problem.
- Implement machine learning classification.
- Evaluate generalization across unseen participants.

## Dataset

The project uses the EEG Motor Movement/Imagery Dataset
available through PhysioNet.

- Original dataset: 109 participants
- Number of EEG channels: 64
- Sampling frequency: 160 Hz
- Conditions investigated: eyes open and eyes closed
- Baseline recordings: Run 1 and Run 2
- Initial methodological development: Participant 1
- Subject-independent evaluation: 18 additional participants

Dataset:
https://physionet.org/content/eegmmidb/1.0.0/

The recordings are downloaded programmatically using MNE-Python.

## Experimental Workflow

| Experiment | Description |
|---|---|
| 01 | Real multichannel EEG visualization |
| 02 | FFT and Welch spectral analysis |
| 03 | Digital filtering and artifact rejection |
| 04 | Spectral biomarker extraction |
| 05 | Time-frequency analysis |
| 06 | Spatial EEG activity mapping |
| 07 | Functional connectivity analysis |
| 08 | Regularized inverse source estimation |
| 09 | Within-participant machine learning |
| 10 | Subject-independent validation |

## Selected Results

### 1. Real Multichannel EEG Visualization

EEG recordings from frontal, central and occipital electrodes
were visualized under eyes-open and eyes-closed conditions.

![EEG Signals](results/01_Real_EEG_Visualization.png)

![Electrode Positions](results/01_Electrode_Positions.png)

### 2. Spectral Analysis

Fast Fourier Transform and Welch power spectral density
estimation were implemented to characterize EEG oscillations.

A prominent occipital alpha-band peak near 10 Hz was observed
during the eyes-closed condition in the initial participant.

![Spectral Analysis](results/02_EEG_Spectral_Analysis.png)

### 3. EEG Preprocessing

The preprocessing pipeline includes:

- Fourth-order Butterworth bandpass filtering.
- Frequency range of 0.5–45 Hz.
- Forward-backward filtering.
- Two-second non-overlapping epochs.
- Frontal peak-to-peak amplitude-based artifact rejection.

For the initial participant:

| Condition | Accepted epochs | Rejected epochs |
|---|---:|---:|
| Eyes open | 22 | 8 |
| Eyes closed | 30 | 0 |

![Preprocessing](results/03_EEG_Preprocessing.png)

### 4. Spectral Biomarker Extraction

Absolute and relative spectral power were calculated for
five EEG frequency bands.

| Frequency band | Frequency range |
|---|---|
| Delta | 0.5–4 Hz |
| Theta | 4–8 Hz |
| Alpha | 8–13 Hz |
| Beta | 13–30 Hz |
| Gamma | 30–45 Hz |

Alpha-to-theta power ratios were also investigated.

The initial participant exhibited substantially higher
relative occipital alpha power during eye closure.

![Biomarker Extraction](results/04_EEG_Biomarker_Extraction.png)

### 5. Time-Frequency Analysis

Short-Time Fourier Transform analysis was used to investigate
the temporal evolution of EEG spectral power.

A persistent alpha-band component near 10 Hz was observed
during the eyes-closed recording.

![Time-Frequency Analysis](results/05_EEG_Time_Frequency_Analysis.png)

### 6. Spatial Brain Activity Mapping

EEG scalp topography was implemented to visualize the
spatial distribution of relative spectral power.

The initial participant showed pronounced posterior alpha
enhancement during the eyes-closed condition.

![Alpha Topography](results/06_EEG_Alpha_Topography.png)

![Multiband Topography](results/06_EEG_Multiband_Topography.png)

These maps represent interpolated sensor-level measurements,
not direct anatomical reconstructions of neural activity.

### 7. Functional Connectivity

Sensor-level functional connectivity was investigated using:

- Pearson correlation.
- Magnitude-squared spectral coherence.
- Alpha-band coherence.
- Matched epoch counts and repeated subsampling.

| Electrode pair | Eyes open | Eyes closed |
|---|---:|---:|
| O1–Oz | 0.921 | 0.858 |
| Oz–O2 | 0.833 | 0.775 |
| O1–O2 | 0.699 | 0.515 |
| Mean | 0.818 | 0.716 |

![Connectivity Matrices](results/07_EEG_Connectivity_Matrices.png)

![Occipital Connectivity](results/07_Occipital_Connectivity.png)

These descriptive results illustrate condition-dependent
sensor-level connectivity. They do not establish causal or
anatomical brain connections.

### 8. EEG Inverse Source Estimation

A simplified electromagnetic forward model and Tikhonov
regularization were implemented to investigate the
underdetermined EEG inverse problem.

| Parameter | Value |
|---|---:|
| Number of electrodes | 64 |
| Candidate source locations | 505 |
| Lead-field matrix dimensions | 64 × 505 |
| Numerical rank | 63 |
| Fitted sphere radius | 96.04 mm |
| Synthetic localization error | 12 mm |

The synthetic validation used a known source location
within the simplified numerical model.

![Inverse Source Estimation](results/08_EEG_Source_Localization.png)

The reported localization error represents model-space
performance rather than experimentally validated anatomical
localization accuracy.

### 9. Within-Participant Machine Learning

Three supervised machine learning models were implemented:

- Logistic Regression
- Support Vector Machine
- Random Forest

The classification task used three occipital spectral features
to discriminate eyes-open and eyes-closed EEG epochs.

A blocked cross-validation strategy was used for the initial
participant.

| Model | Accuracy | Balanced accuracy | ROC-AUC |
|---|---:|---:|---:|
| Logistic Regression | 96.2% | 96.7% | 0.998 |
| Support Vector Machine | 98.1% | 98.3% | 0.997 |
| Random Forest | 98.1% | 98.3% | 0.992 |

![Classification](results/09_EEG_Classification.png)

![Model Performance](results/09_Model_Performance.png)

These results describe exploratory within-participant
classification and should not be interpreted as evidence
of generalization to new individuals.

### 10. Subject-Independent Validation

Leave-one-subject-out cross-validation was implemented to
evaluate generalization across previously unseen participants.

- Requested participants: 20
- Included participants: 18
- Accepted EEG epochs: 925
- Selected spectral features: 3
- Initial development participant excluded from evaluation

| Model | Accuracy | Balanced accuracy | ROC-AUC |
|---|---:|---:|---:|
| Logistic Regression | 72.7% | 73.7% | 0.851 |
| Support Vector Machine | 71.6% | 72.7% | 0.810 |
| Random Forest | 71.7% | 72.5% | 0.849 |

Logistic regression achieved a mean balanced accuracy of
73.7 ± 15.3% and mean ROC-AUC of 0.851 ± 0.139.

The standard deviations quantify inter-participant variability.

![Subject-Independent Validation](results/10_Cross_Subject_Validation.png)

The reduction in performance relative to within-participant
classification highlights the challenges of cross-subject EEG
generalization.

## Technical Skills Demonstrated

### Biomedical Signal Processing

- Fourier Transform
- Power spectral density estimation
- Digital filtering
- EEG epoch segmentation
- Artifact rejection
- Time-frequency analysis
- Spectral feature extraction

### Applied Mathematics and Inverse Problems

- Linear algebra
- Singular Value Decomposition
- Lead-field matrix construction
- Ill-posed inverse problems
- Tikhonov regularization
- Quantitative numerical validation

### Machine Learning

- Logistic Regression
- Support Vector Machines
- Random Forest
- Feature standardization
- Blocked cross-validation
- Leave-one-subject-out validation
- Confusion matrices
- ROC curves and AUC
- Sensitivity and specificity

## Software Requirements

- Python
- NumPy
- SciPy
- pandas
- Matplotlib
- MNE-Python
- scikit-learn
- Jupyter Notebook

## How to Run

Clone the repository:

```bash
git clone https://github.com/awaisshafiq4640-hue/eeg-brain-activity-mapping.git
cd eeg-brain-activity-mapping
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open `EEG_Brain_Activity_Mapping.ipynb`.

Execute Experiments 01 through 10 in sequence.

An internet connection is required for the initial dataset
download. Generated figures and numerical results are saved
in the `results/` directory.

## Scientific Limitations

This project is an exploratory research and educational
investigation.

- Resting-state EEG recordings were used rather than episodic
  memory task recordings.
- The number of evaluated participants was limited.
- Two requested participants were excluded from the final
  evaluation.
- Residual physiological artifacts may affect the results.
- Functional connectivity may be influenced by volume
  conduction and EEG referencing.
- Source estimation relies on a simplified homogeneous
  conductor model.
- Participant-specific anatomical MRI was not available.
- Subject-independent validation was performed within one
  public dataset.
- No external clinical validation was performed.

The results should not be interpreted as clinical diagnostic
performance or evidence of cognitive impairment detection.

## Future Work

- EEG analysis during episodic memory tasks.
- Event-related potential analysis.
- Independent component analysis.
- Realistic anatomical forward models.
- Advanced EEG inverse reconstruction.
- Functional connectivity biomarkers.
- Deep learning for EEG classification.
- Cross-subject adaptation.
- Independent dataset validation.

## References

1. Schalk et al. (2004). BCI2000: A General-Purpose
   Brain-Computer Interface (BCI) System.
   IEEE Transactions on Biomedical Engineering.
   https://doi.org/10.1109/TBME.2004.827072

2. PhysioNet EEG Motor Movement/Imagery Dataset.
   https://doi.org/10.13026/C28G6P

3. MNE-Python documentation.
   https://mne.tools/

4. Scikit-learn documentation.
   https://scikit-learn.org/

## Related Research Projects

- [C-arm Geometric Calibration](https://github.com/awaisshafiq4640-hue/carm-geometric-calibration)

- [Ultrasound Shear-Wave Elastography](https://github.com/awaisshafiq4640-hue/ultrasound-shear-wave-elastography)

- [Mammography Image Quality](https://github.com/awaisshafiq4640-hue/mammography-image-quality)

## Author

**Muhammad Awais Shafiq**

Master 2 PRIDI — Radiation Physics, Detector,
Instrumentation and Imaging

University of Strasbourg, France

Research interests:

- Medical imaging
- Biomedical signal processing
- Computational physics
- Neuroscience
- Inverse problems
- Artificial intelligence

[LinkedIn](https://www.linkedin.com/in/muhmmad-awais-shafiq-a846631b1/)

## License

Project source code is released under the MIT License.

The original EEG dataset remains subject to its own
PhysioNet licensing conditions.
