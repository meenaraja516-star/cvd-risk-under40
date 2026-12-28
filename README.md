#Cardiovascular Risk Prediction in Adults Below 40 Using Survey-Based Health and Lifestyle Factors

Code for the paper "Cardiovascular Risk Category Classification in Adults Below 40 Using
Survey-Based Health and Lifestyle Factors" (Linear SVM and TabNet).

## Files
- `cvd_risk_tabnet_svm.ipynb` : full pipeline with saved outputs
- `requirements.txt`

## Data
The dataset is not stored in this repository.
- Source survey: 2021 BRFSS, https://www.cdc.gov/brfss/annual_data/annual_2021.html
- Public cleaned version: https://www.kaggle.com/datasets/alphiree/cardiovascular-diseases-risk-prediction-dataset
- Input file expected by the notebook: `dataset_under_40.csv` (respondents aged 18-39, 17 columns)

## Run
Open the notebook in Google Colab, choose Runtime > Run all, and upload `dataset_under_40.csv` when asked.
TabNet results can differ slightly with library versions and hardware.

## Test-set results reported in the paper
| Model | Accuracy | Balanced acc. | Macro F1 | Weighted F1 | ROC-AUC |
|---|---|---|---|---|---|
| Linear SVM | 0.6854 | 0.424 | 0.435 | 0.670 | 0.715 |
| TabNet | 0.6125 | 0.457 | 0.434 | 0.630 | 0.660 |

## Note
The risk category is a researcher-defined score, not a clinical diagnosis. The models are not
suitable for screening or diagnosis.
