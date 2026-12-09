# Proposed Framework Architecture

The following diagram illustrates the complete methodology of the proposed CLIP-based multi-crop disease diagnosis framework, from disease-specific prompt engineering and zero-shot pseudo-label generation to pseudo-label refinement, feature extraction, and ensemble classification.

![Proposed methodology framework](methodology-framework.png)

**Figure:** Overall architecture of the proposed vision-language framework for multi-crop disease diagnosis.

The framework consists of six major components:

1. **Prompt Engineering:** Generates 50 disease-specific textual prompts per class and obtains averaged prompt embeddings.
2. **CLIP Zero-Shot Pseudo-Labeling:** Computes image-text similarity to generate initial disease predictions.
3. **Multi-View Consensus (MVC):** Evaluates prediction consistency across augmented image views to filter unreliable pseudo labels.
4. **Prompt Feature Consensus (PFC):** Uses HDBSCAN clustering, Hungarian matching, and cluster-purity evaluation to refine the training set.
5. **Feature Extraction and Standardization:** Extracts 768-dimensional CLIP image embeddings and applies z-score standardization.
6. **Multi-Model Ensemble Learning:** Combines MLP, XGBoost, and CatBoost predictions through probability averaging to produce the final disease classification.

For the algorithmic description of each stage, see [Methodology Pseudocode](../methodology/pseudocode.md).
