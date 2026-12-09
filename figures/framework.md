
# Proposed Framework Architecture

```mermaid
graph TD
    A[Multi-Crop Leaf Image Dataset] --> B[Image Preprocessing]
    C[Disease-Specific Prompt Engineering] --> D[CLIP Zero-Shot Pseudo-Label Generation]
    B --> D

    D --> E[Multi-View Consensus - MVC]
    E --> F[Prompt Feature Consensus - PFC]

    F --> G[HDBSCAN Clustering]
    G --> H[Hungarian Matching]
    H --> I[Cluster Purity Evaluation]
    I --> J[Refined Dataset]

    J --> K[CLIP Image Feature Extraction]
    K --> L[768-D Feature Embeddings]
    L --> M[Z-Score Standardization]

    M --> N[MLP]
    M --> O[XGBoost]
    M --> P[CatBoost]

    N --> Q[Probability Averaging Ensemble]
    O --> Q
    P --> Q

    Q --> R[Final Disease Classification]
```
