
# Experimental Results and Performance Analysis

## 1. Performance Across Refinement Stages

The proposed framework was evaluated at different stages to examine the contribution of pseudo-label refinement and ensemble learning.

| Model / Stage | Precision (%) | Recall (%) | F1-score (%) | Accuracy (%) |
|---|---:|---:|---:|---:|
| CLIP Zero-Shot | 47.82 | 47.50 | 47.38 | 47.50 |
| CLIP + MVC | 77.46 | 77.18 | 77.12 | 77.18 |
| CLIP + MVC + PFC | 90.73 | 90.49 | 90.44 | 90.49 |
| Final Ensemble | **96.31** | **96.14** | **96.12** | **96.14** |

## 2. Final Class-Wise Performance

| Disease Class | Precision (%) | Recall (%) | F1-score (%) |
|---|---:|---:|---:|
| Chili Leaf Spot | 100.00 | 96.00 | 97.96 |
| Chili Whitefly | 95.65 | 95.45 | 95.55 |
| Corn Common Rust | 97.22 | 97.22 | 97.22 |
| Corn Gray Leaf Spot | 93.62 | 93.48 | 93.55 |
| Corn Northern Leaf Blight | 93.48 | 93.33 | 93.40 |
| Potato Early Blight | 96.08 | 97.92 | 96.99 |
| Potato Late Blight | 97.73 | 95.56 | 96.63 |
| Tea Algal Leaf | 95.83 | 95.83 | 95.83 |
| Tea Anthracnose | 97.73 | 95.45 | 96.58 |

## 3. Key Findings

- CLIP zero-shot classification established the initial performance baseline.
- MVC improved pseudo-label reliability through multi-view prediction consistency.
- PFC further improved the reported classification performance through feature-space refinement.
- The probability averaging ensemble achieved the highest reported accuracy of 96.14%.
- Corn Gray Leaf Spot and Corn Northern Leaf Blight showed relatively lower F1-scores, reflecting similarities in their visual symptoms.

## 4. Evaluation Note

All numerical results presented on this page are reported in the undergraduate thesis, particularly Tables 4.2 and 4.3.

They are presented as thesis-reported experimental findings and are not independently reproduced by this documentation repository.

**Source:** A Vision-Language Framework for Multi-Crop Disease Diagnosis via Pseudo-Label Refinement and Ensemble Learning, 2026.
