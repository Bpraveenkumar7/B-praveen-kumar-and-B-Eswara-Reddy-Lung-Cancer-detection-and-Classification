# Lung Nodule Detection and Classification Pipeline

This repository contains the code and methodology for a state-of-the-art, three-phase machine learning pipeline designed to segment lung lobes, extract nodule candidates, and classify them as malignant or benign. 

## 🧬 Phase 1: Lung Lobe Segmentation
[cite_start]This initial phase isolates the pulmonary regions from raw CT scans to restrict the search area for nodule detection[cite: 1]. 

* [cite_start]**Preprocessing**: The code applies an advanced preprocessing pipeline to LUNA16 .mhd files, which includes Hounsfield Unit (HU) windowing, contrast-limited adaptive histogram equalization (CLAHE), and unsharp masking to enhance edges[cite: 2].
* [cite_start]**Architecture**: It utilizes an Enhanced U-Net architecture featuring an expanded filter capacity (from 32 up to 512) and intermediate dropout layers[cite: 3].
* [cite_start]**Optimization**: To handle severe class imbalance between lung tissue and background, the model is trained using a custom hybrid Combo Loss combining Dice Loss and Focal Loss[cite: 4].
* [cite_start]**Data Splitting**: A strict patient-level data split is executed to prevent data leakage during training and validation[cite: 5].
* [cite_start]**Output**: The model outputs highly accurate 3D binary lung masks, which are cached and passed directly into the next phase to mask out irrelevant anatomical structures[cite: 6].

## 🎯 Phase 2: Nodule Candidate Extraction
[cite_start]This phase identifies potential pulmonary nodules within the segmented lung masks while aggressively minimizing false positives[cite: 7].

* [cite_start]**Input Generation**: The script extracts 64x64 2D patches by combining normalized CT slices and the Phase 1 lung masks into a 2-channel input[cite: 8].
* [cite_start]**Data Augmentation**: Training utilizes heavy on-the-fly data augmentation, including rotations, zoom, brightness shifts, and Gaussian noise to ensure robust feature learning[cite: 9].
* [cite_start]**Hard-Negative Mining**: The code implements a strategy that deliberately samples difficult background patches (like blood vessels) near actual nodules, forcing the model to learn complex decision boundaries[cite: 10].
* [cite_start]**Optimization**: The U-Net model in this phase is optimized using a Combo Loss of Binary Cross-Entropy (BCE) and Dice Loss[cite: 11].
* [cite_start]**Evaluation**: During inference, a 3D probability volume is reconstructed for each scan, and a comprehensive FROC analysis is run to test various probability and minimum-voxel thresholds[cite: 12]. [cite_start]This ensures true nodules (including micro-nodules <6mm) are captured while minimizing false positives[cite: 12].

## 🩺 Phase 3: Final Ensemble Classification
[cite_start]The final phase classifies the extracted nodule candidates as either malignant or benign using a highly calibrated machine learning pipeline[cite: 13].

* [cite_start]**Feature Extraction**: The filtered 64x64 candidate patches are passed through an enhanced AlexNet model to extract deep, hierarchical spatial features[cite: 14].
* [cite_start]**Ensemble Architecture**: These scaled features are fed into a powerful stacking ensemble consisting of four diverse base learners: three Support Vector Machines (SVMs) with varying RBF/Polynomial kernels and class weights, alongside an Extreme Gradient Boosting (XGBoost) classifier[cite: 15].
* [cite_start]**Meta-Learner**: A Logistic Regression meta-learner optimally aggregates the predictions from the base models[cite: 16].
* [cite_start]**Calibration**: To ensure clinically trustworthy outputs, the ensemble is wrapped in a CalibratedClassifierCV using Platt scaling (sigmoid method) to convert raw decision scores into highly reliable malignancy probabilities[cite: 17].
* [cite_start]**Performance**: The script concludes by optimizing the classification threshold and generating a detailed clinical evaluation report, achieving a state-of-the-art 99.34% accuracy[cite: 18].
