# Identifying fastener suppliers in the Boeing Supplier List

**MIS444 · Predictive Analytics in Business**

Southco Fasteners is listed under Hardware. Avdel is listed under Fasteners. When the product category is missing, can a decision tree identify more fastener suppliers than a search for “fasten”?

[View the executed notebook](notebooks/MIS444_Boeing_Fastener_Classification.ipynb) · [Test results](outputs/test_metrics.csv) · [Supplier predictions](outputs/test_predictions.csv)

## Findings

The search and the revised tree flagged the same five suppliers. Both missed seven of the twelve fastener names in the test sample. A buyer could use the search to prioritize checks, but excluding unflagged suppliers would discard more than half of the relevant names.

| Method | Found | False flags | Accuracy | Precision | Recall | F1 | ROC-AUC |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Keyword search | 5/12 | 0 | 91.1% | 100% | 41.7% | 0.588 | 0.708 |
| Original tree | 3/12 | 0 | 88.6% | 100% | 25.0% | 0.400 | 0.625 |
| Tree with word normalization | 5/12 | 0 | 91.1% | 100% | 41.7% | 0.588 | 0.704 |

![Test results for 79 supplier names. Percentages refer to each recorded category.](figures/03_confusion_matrices.png)

## Data and analysis

[Donnete Oluwari’s Boeing Supplier List](https://www.kaggle.com/datasets/donnetew/boeing-supplier-list/versions/2) on Kaggle contains two overlapping CSV files. Version 2 adds Jamco Corp. Removing one duplicate from its 397 rows leaves 396 listings for 393 distinct names. A supplier counts as positive if any listing has the category Fasteners.

The analysis compares logistic regression and decision trees on 314 training names using five grouped folds. It tests whether country adds information to supplier names. The selected tree uses words alone and has a maximum depth of four.

After reviewing the original errors, the analysis groups “fastener,” “fasteners” and “fastening” under “fasten.” Mean validation F1 rose from 0.634 to 0.654. The comparison reuses the same 79 test names, so a new sample is needed to confirm the gain.

## Reproducing the results

Open the notebook in Google Colab and run all cells in order. KaggleHub downloads version 2. The notebook uses pandas, Matplotlib and scikit-learn. A CPU runtime is sufficient.

- [notebooks/](notebooks/) contains the executed analysis.
- [figures/](figures/) contains three charts in PDF and 600 DPI PNG formats.
- [outputs/](outputs/) contains eight CSV files with processed data, validation results, predictions and feature importance.

The data and derived supplier records are attributed to Donnete Oluwari under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Changes include deduplication, grouping by supplier name and adding labels and predictions.
