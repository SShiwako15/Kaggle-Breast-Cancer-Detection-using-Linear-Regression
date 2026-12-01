# Breast Cancer Data Quality and Reporting

I audited 569 records from the Wisconsin Diagnostic Breast Cancer dataset, summarized the recorded measurements, and reviewed errors from a logistic regression model. The [notebook](Breast%20Cancer%20Data%20Quality%20and%20Reporting.ipynb) includes the data dictionary, validation results, issue log, and code behind the figures.

The source CSV had an extra delimiter at the end of the header. I documented the issue and handled it during import. After that correction, all 569 records passed the schema, ID, label, and measurement checks.

## What the measurements show

![Three box plots comparing mean radius, mean texture, and the mean of the three largest concave-point values by diagnosis. The middle halves overlap for texture and are separated for radius and concave points.](figures/measurement-distributions.png)

Malignant records had higher median values for all three measurements shown. The middle halves of the texture distributions overlap, while the middle halves for radius and concave points are separated. The full ranges overlap in all three panels.

![Horizontal bar chart showing 357 benign records, or 62.7 percent, and 212 malignant records, or 37.3 percent, out of 569.](figures/cohort-composition.png)

All percentages use the 569 records in this dataset as the denominator.

## Data quality review

| Check | Observed result |
| --- | --- |
| Cohort reconciliation | 569 of 569 expected records |
| Source schema | 33 header fields and 32 fields per record. The extra header field was empty and ignored during import. |
| Record identifiers | 0 blank or nonnumeric IDs and 0 rows sharing an ID |
| Diagnosis labels | 0 labels outside benign or malignant |
| Measurements | 30 per record, with 0 blank, nonnumeric, or nonfinite values |

```mermaid
flowchart LR
    A["Read source CSV"] --> B["Check header and record widths"]
    B -->|Expected fields| C["Log any import correction and validate fields"]
    B -->|Unexpected fields| E["Show error and stop"]
    C -->|Pass| D["Generate figures and report"]
    C -->|Fail| E
```

## Model error review

I compared scaled logistic regression with a majority-class baseline on the same stratified holdout of 114 records. At a threshold of 0.50, logistic regression marked **3 of 42 malignant records as benign** and **1 of 72 benign records as malignant**.

![Confusion matrix for 114 held-out records. The model correctly classified 71 benign and 39 malignant records, missed 3 malignant records, and marked 1 benign record as malignant.](figures/holdout-confusion-matrix.png)

| Model | Malignant recall | Malignant precision | False negatives | ROC AUC |
| --- | ---: | ---: | ---: | ---: |
| Majority-class baseline | 0.0% | Undefined | 42 | 0.500 |
| Logistic regression | 92.9% | 97.5% | 3 | 0.996 |

Baseline precision is undefined because the baseline predicts every record as benign. These results describe one held-out split of a public benchmark. Independent review of the original diagnoses would require the underlying clinical records.

The source dataset was created by Wolberg, Mangasarian, Street, and Street. [UCI dataset](https://doi.org/10.24432/C5DW2B) · [Kaggle CSV distribution](https://www.kaggle.com/datasets/uciml/breast-cancer-wisconsin-data)
