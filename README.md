# Sertraline_EudraVigilance_ML_Analysis
📋 Project Overview
This repository contains the complete R code used for the analysis and modeling of suicide-related adverse drug reactions (ADRs) associated with sertraline. The project utilizes data from the EudraVigilance database and applies interpretable machine learning techniques (AutoML) to identify key risk factors.

This code supports the research presented in the manuscript: "Detecting Suicide Risk in Spontaneous ADR Reports of Sertraline: Insights from ML Analysis of EudraVigilance ICSRs".

🚀 Key Features
 - The repository includes scripts covering the entire analytical pipeline:
 - Data Preprocessing: Standardization and cleaning of raw Individual Case Safety Reports (ICSRs) from EudraVigilance (2004–2025).
 - Feature Engineering: Harmonization of clinical and demographic variables (e.g., age groups, dosage, concomitant medications).
 - Machine Learning Modeling: Development of classification models using the H2O AutoML framework (including both full and balanced/undersampled approaches).
 - Interpretability (XAI): Feature importance analysis using SHAP (SHapley Additive exPlanations) values.
 - ♻️ High Reusability: The script is designed with modularity in mind. By making minor modifications to specific variables (such as the drug name or reaction keywords) in the designated sections, researchers can easily adapt this pipeline to analyze other medications or adverse events within the EudraVigilance dataset.

🛠️ Tech Stack & Requirements
The analysis was conducted and tested in the following environment:
 - R (version 4.5.0)
 - H2O (version 3.44.0.3)
Key Libraries: h2o, tidyverse (for data manipulation), ggplot2 (for visualization).

📄 License & Citation
This project supports Open Science in pharmacovigilance. The code is available for research purposes and reproducibility. If you use this code or methodology in your work, please cite the associated manuscript (details in the CITATION file or References section).

All data (.xlsx files with records from EudraVigilance zipped in EudraVigilance_Sertraline_2004-2025.zip) and the R file (EudraVigilance_Sertraline_AutoML_SHAP.Rmd) to reproduce (or perform a similar) analysis are uploaded in this directory!

_Authors: Anna Sowa, Sylwia Adamiszak, Michał Sowa, Arkadiusz Adamiszak_
