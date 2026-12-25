# A Vision-Language Framework for Multi-Crop Disease Diagnosis

**A CLIP-based multimodal framework integrating pseudo-label refinement and ensemble learning for automated plant disease classification.**

## Overview

This research presents a multimodal framework for multi-crop plant disease diagnosis using the Contrastive Language–Image Pre-training (CLIP) model. The proposed approach combines disease-specific prompt engineering, zero-shot pseudo-label generation, multi-stage pseudo-label refinement, semantic feature extraction, and supervised ensemble learning.

The framework introduces two refinement stages: Multi-View Consensus (MVC), which evaluates prediction consistency across augmented image views, and Prompt Feature Consensus (PFC), which refines semantic feature representations through clustering and cluster-purity evaluation.

The refined CLIP embeddings are subsequently used to train three complementary classifiers: Multi-Layer Perceptron (MLP), XGBoost, and CatBoost. Their prediction probabilities are combined through probability averaging to produce the final disease classification.

## Research Objectives

- Develop an automated multi-crop plant disease classification framework.
- Investigate CLIP-based vision-language representations for agricultural image analysis.
- Improve pseudo-label reliability through MVC and PFC.
- Evaluate conventional machine learning classifiers using semantic CLIP embeddings.
- Investigate ensemble learning for improved classification performance.

## Proposed Methodology

The framework consists of eight stages:

1. **Dataset Preparation:** Image cleaning, resizing, and normalization.
2. **Prompt Engineering:** Designing disease-specific textual descriptions.
3. **CLIP Zero-Shot Pseudo-Labeling:** Generating initial disease predictions through image-text similarity.
4. **Multi-View Consensus (MVC):** Filtering unreliable pseudo labels using prediction consistency across augmented image views.
5. **Prompt Feature Consensus (PFC):** Applying HDBSCAN clustering, Hungarian matching, and cluster-purity evaluation to refine feature representations.
6. **Feature Extraction:** Extracting 768-dimensional semantic embeddings using the pretrained CLIP image encoder, followed by standardization.
7. **Supervised Classification:** Training MLP, XGBoost, and CatBoost classifiers.
8. **Probability Averaging Ensemble:** Combining classifier probabilities for final disease prediction.

**Detailed methodology:** [View algorithmic pseudocode](methodology/pseudocode.md).

**Framework architecture:** [View the framework diagram](figures/framework.md).

## Dataset

The study uses a multi-crop plant disease dataset containing:

- **Crop species:** Chili, Corn, Potato, and Tea.
- **Disease categories:** 9.
- **Total images:** 4,451.

| Crop | Disease categories |
|---|---|
| Chili | Leaf Spot, Whitefly |
| Corn | Common Rust, Gray Leaf Spot, Northern Leaf Blight |
| Potato | Early Blight, Late Blight |
| Tea | Algal Leaf, Anthracnose |

## Experimental Results

The thesis reports the following performance across different refinement stages:

| Experimental stage | Accuracy |
|---|---:|
| CLIP Zero-Shot | 47.50% |
| CLIP + MVC | 77.18% |
| CLIP + MVC + PFC | 90.49% |
| Final Ensemble | **96.14%** |

The final ensemble achieved:

- **Precision:** 96.31%
- **Recall:** 96.14%
- **F1-score:** 96.12%
- **Accuracy:** 96.14%

These are thesis-reported experimental results. The repository provides the research documentation and does not independently reproduce the experiments.

**Detailed results:** [View performance metrics](results/performance.md).

## Research Figures

The repository includes visual materials documenting the experimental framework and findings:

- Cluster purity after MVC and PFC.
- Confusion matrix after refinement stages.
- Classification accuracy across refinement stages.
- t-SNE feature-space visualization.
- Final ensemble confusion matrix.

[View all research figures](figures/README.md).

## Research Contributions

- Integration of vision-language representations with supervised machine learning for multi-crop disease diagnosis.
- A multi-view prediction-consistency strategy for pseudo-label refinement.
- A feature-space refinement strategy based on clustering and cluster purity.
- Comparative integration of neural and gradient-boosting classifiers.
- Probability averaging for final multiclass disease classification.

## Technologies

Python · PyTorch · CLIP · Scikit-learn · HDBSCAN · XGBoost · CatBoost · Google Colab · Kaggle

## Limitations and Future Work

The study identifies challenges involving visually similar disease symptoms, prompt dependency, and the need for validation under real-world field conditions.

Potential future directions include:

- Evaluation under real-world agricultural field conditions.
- Improving robustness to environmental variations and visually similar diseases.
- Exploring additional vision-language foundation models.
- Developing practical AI-assisted agricultural decision-support systems.

For further details:

- [Research limitations](limitations.md)
- [Future research directions](https://github.com/Toufiiiq/multicrop-disease-diagnosis/blob/main/future%20work.md)

## Repository Structure

```text
multicrop-disease-diagnosis/
│
├── figures/
│   ├── framework.md
│   ├── README.md
│   ├── figure-4-1-cluster-purity.png
│   ├── figure-4-2-refinement-confusion-matrix.png
│   ├── figure-4-3-classification-accuracy.png
│   ├── figure-4-4-tsne-embeddings.png
│   └── figure-4-5-final-ensemble-confusion-matrix.png
│
├── methodology/
│   └── pseudocode.md
│
├── results/
│   └── performance.md
│
├── README.md
├── CITATION.cff
├── limitations.md
└── future-work.md
```

## Repository Scope

This repository presents the research methodology, framework architecture, experimental findings, algorithmic pseudocode, and technical documentation.

It is intended as a research portfolio and documentation of the undergraduate thesis. The complete executable implementation, trained model weights, original experimental notebooks, and dataset images are not publicly distributed.

## Author

**Toufiq Islam**

B.Sc. in Electrical and Computer Engineering  
Rajshahi University of Engineering & Technology (RUET), Bangladesh

**Research Interests:** Computer Vision, Vision-Language Models, Multimodal Learning, Deep Learning, and Agricultural AI.

## Thesis

*A Vision-Language Framework for Multi-Crop Disease Diagnosis via Pseudo-Label Refinement and Ensemble Learning.*

Undergraduate Thesis, Department of Electrical and Computer Engineering, RUET, 2026.
