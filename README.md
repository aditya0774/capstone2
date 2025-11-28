# Breast Cancer Metastasis Prediction Using Novel Biomarkers

## Overview

This project investigates the predictive value of novel biomarkers (LINC00511, MIR-21, MIR-155) for metastasis prediction in breast cancer patients using machine learning approaches.

## Dataset

**Source:** TCGA-BRCA (Breast Cancer) from Pan-Cancer Atlas 2018

**Features:**
- **Established biomarkers:** ESR1, PGR, ERBB2, BRCA1, BRCA2, TP53, PIK3CA, MKI67, MALAT1, HOTAIR
- **Novel biomarkers:** LINC00511, MIR-21, MIR-155
- **Target variable:** Expanded_Metastasis_Status (binary: 0 = no metastasis, 1 = metastasis)
- **Sample size:** 1,082 patients

## Models

Five machine learning models are developed and optimized:

1. **Baseline Model** - Using only established biomarkers
2. **Baseline + MIR-155** - Adding MIR-155 biomarker
3. **Baseline + MIR-21** - Adding MIR-21 biomarker  
4. **Baseline + LINC00511** - Adding LINC00511 biomarker
5. **Baseline + All Three** - Combining all three novel biomarkers

## Methodology

- **Algorithms:** Gradient Boosting, Random Forest, Ensemble methods (VotingClassifier)
- **Preprocessing:** StandardScaler for feature normalization
- **Class Imbalance:** SMOTE (Synthetic Minority Over-sampling Technique)
- **Hyperparameter Tuning:** GridSearchCV with 5-fold cross-validation
- **Threshold Optimization:** Custom threshold adjustment for optimal sensitivity-specificity balance
- **Evaluation Metrics:** AUC, Sensitivity, Specificity, Confusion Matrix, F1-Score

## Project Structure

```
capstonep2/
│
├── TCGA_BRCA_master_dataset_cleaned.csv    # Dataset
├── final_biomarker_analysis.ipynb          # Main analysis notebook
├── comprehensive_model_comparison.ipynb     # Model comparison notebook
└── README.md                                # This file
```

## Requirements

```python
pandas
numpy
scikit-learn
matplotlib
seaborn
imbalanced-learn
```

## Usage

1. Clone the repository
2. Install required packages: `pip install pandas numpy scikit-learn matplotlib seaborn imbalanced-learn`
3. Open and run `final_biomarker_analysis.ipynb` in Jupyter Notebook or JupyterLab
4. Results will be generated including:
   - Model performance metrics
   - ROC curves
   - Confusion matrices
   - Feature importance plots

## Results

The notebooks provide comprehensive analysis including:
- Comparative performance across all five models
- ROC curves and AUC scores
- Detailed confusion matrices
- Feature importance rankings
- Sensitivity vs. specificity trade-offs

## Authors

Aditya Bapanapalli

## License

This project is for educational and research purposes.

