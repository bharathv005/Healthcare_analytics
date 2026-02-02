# Healthcare Readmission Prediction

## Project Overview
This project predicts 30-day hospital readmissions for diabetes patients using machine learning.  
The objective is to identify high-risk patients at discharge and support targeted clinical interventions.

## Dataset
- **Name:** Diabetes 130-US Hospitals (1999–2008)
- **Total Records:** 101,766
- **Target Variable:** Readmission within 30 days
- **Population:** Predominantly elderly patients

## Objective
- Predict hospital readmissions
- Identify key clinical risk factors
- Estimate financial impact of interventions
- Support data-driven healthcare decisions

## Key Findings

### Readmission Statistics
- Overall 30-day readmission rate: **11.16%**
- Total readmissions: **11,357**
- Median patient age: **65 years**

### Major Risk Factors
- Prior inpatient admissions
- High emergency department utilization
- Circulatory and respiratory diagnoses
- Age above 70 years

## Model Performance

### Best Model
- **Random Forest Classifier**

### Evaluation Metrics
- Accuracy: **75.54%**
- Precision: **19.49%**
- Recall: **38.09%**
- F1 Score: **25.79%**
- ROC AUC: **0.6529**

### Confusion Matrix
- True Negatives: **14,510**
- False Positives: **3,573**
- False Negatives: **1,406**
- True Positives: **865**

The model captures **38.1%** of actual readmissions.

## Business Impact Analysis

### Assumptions
- Average readmission cost: **$15,000**
- Intervention cost per patient: **$1,000**
- Intervention effectiveness: **70%**

### Projected Outcomes
- Patients targeted: **4,438**
- Readmissions prevented: **606**
- Intervention cost: **$4.44M**
- Cost savings: **$9.08M**
- Net benefit: **$4.64M**

## Risk Stratification
- **Low Risk:** 3,070 patients, 4.9% readmission rate
- **Medium Risk:** 12,846 patients, 9.8% readmission rate
- **High Risk:** 4,173 patients, 18.1% readmission rate
- **Very High Risk:** 265 patients, 41.5% readmission rate

## Recommendations

### Immediate Actions
- Implement risk scoring at discharge
- Target intensive case management for very high-risk patients
- Improve discharge planning workflows

### Resource Allocation
- Prioritize follow-ups for high-risk patients
- Allocate transitional care based on risk scores
- Use home health services where appropriate

### Clinical Interventions
- Medication reconciliation
- Diabetes self-management education
- Early post-discharge follow-up calls

## Model Deployment
- Integrate with EHR systems
- Provide real-time risk scores to care teams
- Monitor model performance continuously

## Continuous Improvement
- Collect feedback from care coordinators
- Retrain model quarterly
- A/B test intervention strategies

## Limitations
- Trained on historical data (1999–2008)
- Class imbalance impacts recall
- External validation required
- Socioeconomic factors not included
- Missing values in some clinical fields

## Technical Stack
- **Language:** Python 3.x
- **Libraries:** pandas, scikit-learn, matplotlib, seaborn
- **Model:** Random Forest
- **Features:** 18 clinical and demographic variables
- **Training Data:** 81,412 records
- **Test Data:** 20,354 records

## Next Steps
- Present findings to clinical leadership
- Approve pilot implementation
- Integrate model with EHR
- Train care coordinators
- Establish monitoring and retraining pipeline
