
# Explainable AI for Auditing Personalized Medical Prescriptions

## 1. Project Overview
This project develops an Explainable AI framework to understand and audit personalized treatment predictions using the IHDP benchmark dataset.

## 2. Objectives
- Predict treatment and control outcomes.
- Identify important patient features.
- Generate patient-specific explanations.
- Compare L2X, SHAP and Integrated Gradients.
- Explore graph-based feature regularization.

## 3. Dataset
Dataset: Infant Health and Development Program (IHDP).

The dataset contains 25 baseline input features, treatment assignments and factual and counterfactual outcomes.

Note: This implementation uses baseline features, not 24-hour clinical time-series data.

## 4. Technologies
- Python
- NumPy and Pandas
- PyTorch
- SHAP
- Captum
- Matplotlib
- Google Colab

## 5. Methodology

### Phase 1: Doctor AI
A two-head neural network predicts outcomes under treatment and control conditions.

### Phase 2: Highlighter AI
An L2X-style Gumbel-Top-K selector identifies five important features per patient. A surrogate evaluator approximates Doctor AI predictions.

### Phase 3: Graph Regularization
A feature correlation graph and graph Laplacian are constructed. The selector is fine-tuned using a graph regularization term.

### Phase 4: Explainability Comparison
L2X, SHAP and Integrated Gradients are compared using feature importance and execution time.

## 6. Experimental Results

Doctor AI:
- Treatment MSE: 3.6105
- Treatment MAE: 1.5705
- Control MSE: 1.4598
- Control MAE: 0.9133
- Predicted ATE: 3.1868
- Reference ATE: 4.0

Explainability execution time for 10 test patients:
- SHAP: 0.261251 seconds
- Integrated Gradients: 0.038483 seconds
- L2X: 0.000605 seconds

Original L2X fidelity MSE: 1.1211
Graph-regularized L2X fidelity MSE: 1.2278

## 7. Limitations
- IHDP baseline features are used instead of real clinical time-series data.
- Doctor AI uses an MLP instead of a GRU.
- Missing-value masks and temporal imputation are not implemented.
- The selector does not implement the complete Hard-Concrete/L0 approach.
- Temporal smoothness and a complete uncertainty framework are not implemented.
- An interactive dashboard is still pending.

## 8. Future Scope
- Extend the framework to MIMIC-IV, subject to data access approval.
- Implement GRU-based temporal modelling.
- Explore Hard-Concrete selection and L0 regularization.
- Improve explanation stability.
- Develop a Streamlit or Gradio dashboard.

## 9. Conclusion
This project explores explainable treatment outcome prediction using IHDP. It combines a two-head neural network, an L2X-style feature selector, graph regularization, SHAP and Integrated Gradients. The experiments demonstrate a workflow for explaining model predictions and identify areas for further improvement.
## project presentation video:Downloaded link(https://github.com/ds552616-ops/Explainable-Ai-Medical-Pescription/releases/download/v1.0.0/Suparna_Debnath_Internship_presentation.mp4)
