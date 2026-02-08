ADVANCED CAUSAL INFERENCE
DOUBLE MACHINE LEARNING (DML) FOR TREATMENT EFFECT ESTIMATION

PROJECT OVERVIEW
This project implements the Double Machine Learning (DML) framework for causal inference and treatment effect estimation. The objective is to estimate the Average Treatment Effect (ATE) in the presence of confounding and heterogeneous treatment effects using machine learning models while preserving valid causal inference.

The project compares DML against standard baseline methods such as Naive Ordinary Least Squares (OLS) and Inverse Probability Weighting (IPW) through a Monte Carlo simulation study.

DATA GENERATION
A synthetic dataset is programmatically generated with the following characteristics:

Multiple covariates X drawn from a normal distribution

Binary treatment variable T with non-random assignment based on covariates

Outcome variable Y depending on covariates, treatment, and noise

Heterogeneous treatment effects that vary with covariates

Since the data generating process is known, the true Average Treatment Effect is available for evaluation.

METHODOLOGY

Double Machine Learning (DML)
The DML procedure follows these steps:

Estimate the outcome model E[Y | X] using regression

Estimate the treatment model E[T | X] using logistic regression

Apply K-fold cross-fitting to avoid overfitting

Compute residuals for both outcome and treatment

Regress outcome residuals on treatment residuals to estimate the treatment effect

Baseline Models
Naive OLS
A linear regression of the outcome on treatment and covariates.

Inverse Probability Weighting (IPW)
Uses estimated propensity scores to reweight observations and estimate the treatment effect.

SIMULATION STUDY
A Monte Carlo simulation is conducted with multiple runs. For each run:

New synthetic data is generated

DML, Naive OLS, and IPW estimates are computed

Estimates are compared against the true ATE

The final results report average estimates across simulations, demonstrating the bias reduction and stability of DML relative to baseline methods.

FILES
Single Python script containing:

Data generation

DML implementation

Baseline models

Simulation study

HOW TO RUN

Install required Python libraries:
numpy
pandas
scikit-learn

Run the Python file or execute the single cell in a Jupyter notebook.

No additional configuration is required.

RESULTS
The results show that Double Machine Learning provides more reliable treatment effect estimates compared to Naive OLS and IPW, especially under confounding and heterogeneous treatment effects.

CONCLUSION
This project demonstrates how modern machine learning techniques can be integrated with causal inference methods to produce unbiased and robust treatment effect estimates. The DML framework effectively addresses confounding while maintaining interpretability and statistical validity.
