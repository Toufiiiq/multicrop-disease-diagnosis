# Methodology: Algorithmic Pseudocode

This document presents the algorithmic workflow of the proposed Vision-Language Framework for Multi-Crop Disease Diagnosis. The pseudocode summarizes the main computational stages without exposing the original implementation code.

## Algorithm 1: Disease-Specific Prompt Engineering

**Purpose:** Generate multiple semantic descriptions for each crop disease category to improve CLIP's understanding of disease-specific visual characteristics.

**Input:** Disease categories and their corresponding crop species.

**Output:** Averaged text embedding for each disease category.

```text
ALGORITHM: Disease-Specific Prompt Engineering

1. Initialize the pretrained CLIP text encoder.
2. FOR each disease category c:
      a. Construct 50 disease-specific textual prompts.
      b. Include crop species, disease name, and
         characteristic symptoms in the descriptions.
      c. Tokenize all prompts.
      d. Pass each prompt through the CLIP text encoder.
      e. Extract the corresponding text embeddings.
      f. Compute the average prompt embedding.
3. Store the averaged embedding for each category.
4. RETURN the disease-specific prompt embeddings.
```

## Algorithm 2: CLIP Zero-Shot Pseudo-Label Generation

**Purpose:** Generate initial disease predictions by measuring semantic similarity between leaf images and disease-specific text embeddings.

**Input:** Preprocessed leaf images and averaged disease prompt embeddings.

**Output:** Initial pseudo labels and prediction probabilities.

```text
ALGORITHM: CLIP Zero-Shot Pseudo-Labeling

1. Initialize the pretrained CLIP ViT-L/14 model.
2. FOR each leaf image x:
      a. Pass x through the CLIP image encoder.
      b. Extract the visual feature embedding.
      c. Compute cosine similarity between the
         image embedding and each disease embedding.
      d. Apply temperature-scaled Softmax
         to obtain class probabilities.
      e. Select the disease category with the
         highest probability.
      f. Assign the selected category as the
         initial pseudo label.
3. Store the image, pseudo label, and probabilities.
4. RETURN the pseudo-labeled dataset.
```

## Algorithm 3: Multi-View Consensus (MVC)

**Purpose:** Reduce unreliable pseudo labels by evaluating prediction consistency across multiple augmented views of each image.

**Input:** Images with initial CLIP pseudo labels and a predefined confidence threshold.

**Output:** MVC-filtered high-confidence dataset.

```text
ALGORITHM: Multi-View Consensus Filtering

1. Initialize an empty refined dataset.
2. FOR each image x with reference pseudo label y:
      a. Generate K augmented views of x.
      b. Pass each augmented view through CLIP.
      c. Obtain a pseudo-label prediction for
         every augmented view.
      d. Calculate the consensus confidence:

         Confidence(x) =
         Number of predictions matching y / K

      e. IF Confidence(x) >= predefined threshold:
             Retain x and its pseudo label.
         ELSE:
             Discard x as an unreliable sample.
3. RETURN the MVC-filtered dataset.
```

## Algorithm 4: Prompt Feature Consensus (PFC)

**Purpose:** Remove semantically inconsistent samples by evaluating the purity of clusters in the CLIP feature space.

**Input:** MVC-filtered images, their pseudo labels, and a predefined cluster-purity threshold.

**Output:** Refined feature dataset.

```text
ALGORITHM: Prompt Feature Consensus

1. Extract 768-dimensional CLIP visual embeddings
   from the MVC-filtered images.

2. Apply HDBSCAN clustering to the extracted
   feature embeddings.

3. Obtain cluster assignments for the samples.

4. Apply Hungarian matching to align cluster
   assignments with the corresponding pseudo labels.

5. FOR each cluster C:
      a. Count the samples belonging to each
         disease category.
      b. Calculate cluster purity:

         Purity(C) =
         Maximum class count in C / Total samples in C

      c. IF Purity(C) >= predefined purity threshold:
             Retain the samples in C.
         ELSE:
             Remove the samples in C.

6. RETURN the refined dataset.
```

## Algorithm 5: CLIP Feature Extraction and Standardization

**Purpose:** Produce standardized semantic feature representations for supervised disease classification.

**Input:** PFC-refined leaf images.

**Output:** Standardized 768-dimensional feature matrix.

```text
ALGORITHM: Feature Extraction and Standardization

1. Initialize the pretrained CLIP image encoder.
2. FOR each retained leaf image x:
      a. Pass x through the CLIP image encoder.
      b. Extract its 768-dimensional feature vector.
      c. Store the extracted representation.
3. Combine all feature vectors into a feature matrix.
4. Apply z-score standardization to each feature
   dimension using the StandardScaler procedure.
5. RETURN the standardized feature matrix and
   corresponding pseudo labels.
```

## Algorithm 6: Supervised Classification and Probability-Averaging Ensemble

**Purpose:** Combine complementary predictions from three supervised classifiers to produce the final disease classification.

**Input:** Standardized CLIP feature vectors and their corresponding pseudo labels.

**Output:** Final predicted disease category.

```text
ALGORITHM: Multi-Classifier Probability Averaging

1. Initialize three supervised classifiers:
      a. Multi-Layer Perceptron (MLP)
      b. Extreme Gradient Boosting (XGBoost)
      c. Categorical Boosting (CatBoost)

2. Train each classifier using the standardized
   CLIP feature representations and pseudo labels.

3. FOR each input feature vector x:
      a. Obtain class probabilities from MLP.
      b. Obtain class probabilities from XGBoost.
      c. Obtain class probabilities from CatBoost.

      d. Calculate the average probability:

         P_ensemble(c) =
         [P_MLP(c) + P_XGBoost(c) + P_CatBoost(c)] / 3

      e. Select the disease category with the
         highest ensemble probability.

4. RETURN the final predicted disease category.
```

## Complete Framework

The complete framework follows this sequential pipeline:

**Disease-Specific Prompt Engineering → CLIP Zero-Shot Pseudo-Labeling → MVC Filtering → PFC Filtering → CLIP Feature Extraction and Standardization → MLP / XGBoost / CatBoost → Probability Averaging Ensemble → Final Disease Prediction.**

## Implementation Note

The pseudocode is an algorithmic summary of the methodology documented in the thesis. It is intended to communicate the research workflow, computational logic, and relationships between the individual stages. It is not a standalone executable implementation.

The reported experimental results are documented separately in [`results/performance.md`](../results/performance.md).
