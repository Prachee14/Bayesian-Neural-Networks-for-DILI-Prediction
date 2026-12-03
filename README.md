# Bayesian Neural Networks for Drug-Induced Liver Injury (DILI) Prediction

## Project Overview

Drug-Induced Liver Injury (DILI) refers to liver damage caused by medications or substances produced when the body processes them. Predicting the severity of DILI is an important challenge in pharmaceutical research and drug safety.

This project focuses on predicting DILI severity using chemical properties, biological assay results, and drug exposure information. We explore Bayesian Neural Networks (BNNs) to capture complex, potentially nonlinear relationships while accounting for uncertainty in predictions.

The project is based on the research paper **"A Bayesian Neural Network for Toxicity Prediction."**

## Objectives

- Predict drug-induced liver injury severity across three ordered categories.
- Compare Proportional Odds Logistic Regression (POLR) with an Ordinal Bayesian Neural Network.
- Investigate the effect of different prior distributions on BNN performance.
- Compare Multiclass BNNs with traditional Neural Networks.
- Evaluate model performance using statistical and probabilistic evaluation metrics.

## Dataset Description

The original dataset contained 237 compounds.

After excluding 53 compounds with ambiguous or clinical-development labels, 184 labelled compounds were retained for the primary modelling analysis.

| Dataset Split | Number of Compounds |
|---|---:|
| Training set | 147 |
| Testing set | 37 |
| Ambiguous compounds | 53 |
| Original dataset | 237 |

### Input Features

Eight predictor variables were used:

1. **ClogP** – Lipophilicity
2. **BSEP** – Bile Salt Export Pump inhibition
3. **Glu** – Cytotoxicity assay
4. **Glu_Gal** – HepG2 glucose-galactose cytotoxicity ratio
5. **THLE** – Cytotoxicity assay
6. **HepG2** – Glucose cytotoxicity assay
7. **Fsp3** – Carbon bond saturation descriptor
8. **log10cmax** – Maximum plasma concentration in humans (log10 scale)

### Target Variable

The target variable is `dili_sev`, representing three ordered DILI severity categories:

- Class 1: No-DILI concern
- Class 2: Less-DILI concern
- Class 3: Most-DILI concern

## Methodology

The project follows these major steps:

1. **Data Collection:** Load the DILI compound dataset.
2. **Data Preprocessing:** Clean the dataset, exclude ambiguous observations, select eight predictors and prepare the target variable.
3. **Data Splitting:** Divide the labelled data into 147 training and 37 testing observations.
4. **Standardisation:** Scale predictors using training-set means and standard deviations.
5. **Model Development:** Train POLR and Bayesian Neural Network models.
6. **Model Evaluation:** Compare performance using WAIC, Ordered Brier Score, Brier Skill Score and Balanced Accuracy.
7. **Bootstrap Analysis:** Perform 20 exploratory bootstrap resamples to assess performance variability.
8. **Prior Sensitivity Analysis:** Compare Normal, Student-t and Regularised Horseshoe prior distributions.

## Models Implemented

### 1. Proportional Odds Logistic Regression (POLR)

POLR is an ordinal regression model used as a statistical baseline. It accounts for the natural ordering of the three DILI severity categories.

### 2. Ordinal Bayesian Neural Network

The main model uses an architecture of **8–15–1**:

- 8 input features
- 15 hidden neurons
- ReLU activation
- Ordered logistic output

The Bayesian approach estimates probability distributions over network parameters, allowing uncertainty in predictions to be assessed.

### 3. Multiclass Bayesian Neural Network

A separate Multiclass BNN was developed using an **8–15–3** architecture and a Softmax output layer.

### 4. Traditional Neural Network

Traditional Neural Networks were evaluated using different regularisation configurations, including:

- No regularisation
- Dropout
- L2 penalty regularisation

## Prior Sensitivity Analysis

Three prior distributions were investigated:

- **Normal (Gaussian) Prior:** Shrinks model weights towards zero and serves as the reference prior.
- **Student-t Prior:** Uses heavier tails and allows some weights to take larger values.
- **Regularised Horseshoe Prior:** Encourages most weights to remain near zero while allowing a few influential weights to remain larger.

The Student-t prior achieved the strongest overall results in the prior comparison, with a test Balanced Accuracy of 0.678 and WAIC of 252.5. One divergence was observed during sampling, which is an important convergence consideration.

## Evaluation Metrics

The following metrics were used:

- **WAIC (Widely Applicable Information Criterion):** Compares Bayesian models by considering model fit and complexity. Lower values are preferred.
- **Ordered Brier Score (OBS):** Measures the accuracy of predicted probabilities while accounting for the ordering of severity classes. Lower values are better.
- **Brier Skill Score (BSS):** Evaluates probabilistic predictive skill relative to a reference model. Higher values are better.
- **Balanced Accuracy:** Measures average recall across the three classes, giving equal importance to each class.

## Key Results

### Ordinal BNN vs POLR

The Ordinal BNN performed better than POLR across the four reported evaluation metrics in the main comparison.

| Evaluation Metric | POLR (Test) | Ordinal BNN (Test) |
|---|---:|---:|
| WAIC | 272.0 | 253.1 |
| Mean OBS | 0.16 | 0.14 |
| Median OBS | 0.12 | 0.10 |
| Mean BSS | 0.19 | 0.29 |
| Median BSS | 0.35 | 0.37 |
| Balanced Accuracy | 0.62 | 0.67 |

### Multiclass BNN vs Traditional Neural Network

The Multiclass BNN achieved test accuracy and balanced accuracy of 0.62. Traditional neural network performance varied depending on the regularisation method.

The L2-regularised neural network (λ = 0.01) achieved 0.62 test accuracy and 0.61 balanced accuracy.

### Prior Comparison

The Student-t prior achieved the highest test Balanced Accuracy (0.678) and lowest training WAIC (252.5) among the three investigated prior configurations.

The Normal prior achieved a marginally lower test OBS (0.140) than the Student-t prior (0.141).

### Bootstrap Analysis

Across 20 exploratory bootstrap resamples, the Ordinal BNN showed better median test OBS, BSS and Balanced Accuracy than POLR.

## Conclusion

The project demonstrates the potential of Bayesian Neural Networks for predicting drug-induced liver injury severity.

The Ordinal BNN performed better than the POLR baseline on the main reported evaluation metrics. Preserving the natural ordering of DILI severity categories provided a meaningful modelling framework.

The prior sensitivity analysis also showed that prior selection can influence predictive performance.

However, the dataset and held-out test set are relatively small, and the bootstrap and prior sensitivity analyses are exploratory. Further validation using larger datasets, repeated cross-validation and independent external data is required before practical application.

## Limitations and Future Scope

- Small labelled dataset and limited held-out test set.
- Results depend on a single train-test split.
- Bootstrap and prior sensitivity analyses are exploratory.
- One divergence occurred in the Student-t BNN sampling.
- Ambiguous compounds lack confirmed severity labels for direct evaluation.

Future work can include:

- Expanding the dataset with more verified compounds.
- Repeated cross-validation and independent external validation.
- Improving MCMC diagnostics and assessing prior robustness.
- Further investigation of probability calibration and prediction uncertainty.
- Evaluating ambiguous compounds when verified labels become available.

## Technologies and Concepts

Python | Bayesian Statistics | Neural Networks | Ordinal Regression | Machine Learning | Statistical Modelling | MCMC | Data Preprocessing | Model Evaluation | Bootstrap Analysis


**Mentor:** Prof. Nikhil Pawanikar

**Course:** MSc Statistics and Data Science, NMIMS
