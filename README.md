# Thermal Hotspot Detection in Solar Panels
### Classical Image Processing and a Lightweight CNN

**ARTI 404 / CS71 — Image Processing | Group 7**  
Imam Abdulrahman Bin Faisal University, College of Computer Science and Information Technology

## Overview
This project investigates automatic classification of anomalies in photovoltaic (PV) solar modules using low-resolution infrared images. It compares handcrafted image features and two classical classifiers (Random Forest and K-Nearest Neighbors) against a lightweight Convolutional Neural Network (CNN).

## Dataset
**InfraredSolarModules (Raptor Maps, ICLR 2020)**

- 20,000 infrared images of individual PV modules
- 24 × 40 pixels per image (width × height; NumPy array shape 40 × 24)
- 12 categories: Cell, Cell-Multi, Cracking, Diode, Diode-Multi, Hot-Spot, Hot-Spot-Multi, No-Anomaly, Offline-Module, Shadowing, Soiling and Vegetation
- Original data: [Raptor Maps GitHub](https://github.com/RaptorMaps/InfraredSolarModules)
- [Kaggle mirror](https://www.kaggle.com/datasets/marcosgabriel/infrared-solar-modules)

The dataset is not redistributed in this repository.

## Processing and Models
1. **Preprocessing:** bilateral filter, CLAHE and mild unsharp masking.
2. **Candidate-region segmentation:** thresholding based on Otsu's value and image statistics, followed by morphological closing. The masks indicate *candidate* hot regions, **not verified pixel-level fault boundaries**.
3. **Feature extraction:** 14 statistical/gradient/mask descriptors and 288 HOG descriptors (302 features per image).
4. **Classical models:** Random Forest and KNN on the engineered features.
5. **Deep learning:** lightweight CNN on the preprocessed thermal images.
6. **Evaluation:** shared stratified 70/15/15 training/validation/test split; macro precision, macro recall, macro F1, balanced accuracy, overall accuracy and confusion matrices.

> **Scope note:** The current shared notebook evaluates the three classifiers. An independent preprocessing ablation study is not included in the supplied notebook; these results must not be inferred from the three-model comparison.

## Reproducing the experiment
1. Open [`notebooks/imagecode.ipynb`](notebooks/imagecode.ipynb) in [Google Colab](https://colab.research.google.com/).
2. Set the runtime to Python 3 (GPU is optional but helpful for CNN training).
3. Select **Runtime → Run all**.
4. When prompted, upload the original **InfraredSolarModules dataset ZIP**, not the source-code ZIP.
5. Review the comparison table and confusion matrices; the notebook exports a results CSV and saves model files.

The uploaded notebook is designed for Google Colab and calls `google.colab.files.upload()`. Results depend on the uploaded dataset, random seeds and compute environment.

## Reported held-out test results
| Model | Balanced accuracy / Macro recall | Macro precision | Macro F1 | Overall accuracy |
|---|---:|---:|---:|---:|
| Random Forest | 0.2153 | 0.5361 | 0.2406 | 0.5910 |
| KNN | 0.3089 | 0.4447 | 0.3395 | **0.6250** |
| Lightweight CNN | **0.5792** | 0.4543 | **0.4732** | 0.5960 |

These figures are copied from the team's supplied evaluation CSV; they have not been independently reproduced by rerunning the 20,000-image training experiment here. The CNN has the highest macro F1, while KNN has the highest overall accuracy.

## Project materials
- [Original Colab notebook](notebooks/imagecode.ipynb)
- [Python dependencies](requirements.txt)
- [Evaluation results CSV](results/three_model_evaluation_results.csv)
- [Project proposal notes](docs/PROJECT_PROPOSAL.md)
- [Presentation (Prezi)](https://prezi.com/page/ev3CkmdBuNaeCgdx24FMQ2/thermal-hotspot-detection-in-solar-panels-using-classical-image-processing-and?referral_token=HUPBl5lnB3FN)
- [Dataset documentation](https://github.com/RaptorMaps/InfraredSolarModules)

## Team
Samar Alasmakh · Shahed Alharbi · Monera Alhajri · Lyan Alzahrani · Haya Alamri · Reyouf Alshehri

## References
- Millendorf, M., Obropta, E., and Vadhavkar, N. (2020). [Infrared Solar Module Dataset for Anomaly Detection](https://ai4earthscience.github.io/iclr-2020-workshop/papers/ai4earth22.pdf), ICLR AI for Earth Sciences Workshop.
- [Project dataset and licensing](https://github.com/RaptorMaps/InfraredSolarModules)
