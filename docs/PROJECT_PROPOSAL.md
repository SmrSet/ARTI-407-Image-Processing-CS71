# Project proposal summary

**Title:** Thermal Hotspot Detection in Solar Panels Using Classical Image Processing and a Lightweight CNN

**Course:** Image Processing — CS71, Group 7

## Problem
Solar farms contain many PV modules. Faulty or deteriorating cells may develop unusual thermal patterns that can be difficult to recognize through visual inspection. Manual inspection is time-consuming at scale.

## Objective
Investigate a reproducible pipeline for classifying 12 categories of module condition from infrared images, including a No-Anomaly category.

## Dataset
InfraredSolarModules by Raptor Maps (2020): 20,000 cropped infrared images, 24 × 40 pixels per image, with module-level class labels.

## Proposed method
- Improve low-resolution image quality using classical filtering and contrast enhancement.
- Identify candidate high-intensity thermal regions using thresholding and morphology.
- Extract interpretable features for classical machine-learning methods.
- Compare Random Forest and KNN with a lightweight CNN.
- Evaluate per-class precision, recall, F1 score, confusion matrices and computational cost.
- Investigate preprocessing ablation as a proposed extension. **The shared three-model notebook does not implement a controlled ablation experiment.**

## Limitations
Classes are imbalanced, images are small, and dataset labels are at module level. The generated candidate-region masks are not verified pixel-level ground truth, and no aerial image acquisition or UAV deployment is implemented in this notebook.

## Sources
- [Dataset and source metadata](https://github.com/RaptorMaps/InfraredSolarModules)
- [Original dataset paper](https://ai4earthscience.github.io/iclr-2020-workshop/papers/ai4earth22.pdf)
- [IEEE conference manuscript templates](https://www.ieee.org/conferences/publishing/templates.html)
