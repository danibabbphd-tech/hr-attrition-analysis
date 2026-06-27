# HR Analytics: Identifying Key Drivers of Developer Attrition Risk

Analysis of the **Stack Overflow Developer Survey 2025** (49,191 respondents) to uncover which factors most strongly predict developer job dissatisfaction — used here as a proxy for attrition risk.

## Research Questions
1. Which features have the strongest correlation with attrition risk?
2. Do work-life balance factors (remote work) impact attrition more than financial compensation?
3. Are there specific job roles or organization sizes with significantly higher attrition risk?

## Key Findings
- **Compensation** is the strongest predictor (Random Forest importance: 0.324) — workers earning under $40K have a 20.8% attrition rate vs. 13.7% for those earning $120–180K
- **Remote work** also matters — fully in-person workers have 19.8% attrition vs. 12.1% for those with maximum schedule flexibility
- **Cloud infrastructure engineers** (18.7%) and **mobile developers** (17.9%) show the highest attrition risk by role
- **Large companies** (10,000+ employees) have higher attrition (17.2%) than solo freelancers (11.1%)
- Random Forest achieves a cross-validated ROC-AUC of **0.566**

## Dataset
Stack Overflow Developer Survey 2025 — publicly available at https://survey.stackoverflow.co/

> The CSV file is not included in this repo due to size. Download it from the link above and place it at the project root as `survey_results_public.csv`.

## How to Run

### Requirements
```
pandas
numpy
matplotlib
seaborn
scikit-learn
jupyter
```

Install with:
```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

### Steps
1. Clone this repo
2. Download the Stack Overflow 2025 survey CSV and place it in the project folder as `survey_results_public.csv`
3. Open `hr_attrition_analysis.ipynb` in Jupyter or VS Code
4. Run all cells top to bottom (Kernel → Restart & Run All)

## Project Structure
```
hr_attrition_analysis.ipynb   # Main analysis notebook
fig1_attrition_overview.png   # Attrition risk distribution
fig2_attrition_remote.png     # Attrition by remote work arrangement
fig3_attrition_comp.png       # Attrition by compensation band
fig4_attrition_orgsize.png    # Attrition by organization size
fig5_attrition_devtype.png    # Attrition by developer role
fig6_correlation_heatmap.png  # Feature correlation heatmap
fig7_confusion_matrices.png   # Model confusion matrices
fig8_roc_curves.png           # ROC curves comparison
fig9_feature_importance.png   # Random Forest feature importance
README.md
```

## Methods
- **Data Cleaning**: Filtered to employed full-time developers, parsed non-standard year fields, capped compensation at 99th percentile
- **Target Variable**: `JobSat` score ≤ 5 (out of 10) = attrition risk (15.5% of sample)
- **EDA**: Bar charts across remote work, compensation bands, org size, and developer role
- **Correlation Analysis**: Pearson correlation heatmap of numeric features
- **ML Models**: Logistic Regression (baseline) and Random Forest with stratified 80/20 train-test split and 5-fold cross-validation
- **Evaluation**: ROC-AUC, classification report, confusion matrix
