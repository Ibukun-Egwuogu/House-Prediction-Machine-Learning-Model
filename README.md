# Melbourne House Price Prediction

A regression study on the Melbourne housing dataset examining how overfitting is detected and controlled, and why a model's score against its own training data cannot be used to judge it.

## Overview

This project predicts property sale prices from a set of physical and geographic features. The modelling itself is straightforward. The substance of the project is the evaluation. The first model returns an average error of under 500 dollars on properties averaging over a million, and the analysis that follows establishes why that figure is worthless and what the real number is.

The work moves through three stages: a single decision tree measured against its own training data, the same tree measured against held out data, and a random forest that outperforms every single tree tested.

## Dataset

The Melbourne housing dataset holds 13,580 property sales across 21 columns, covering location, property attributes, sale method and sale price. After removing rows with any missing value, 6,196 properties remain.

The target is the sale price. The feature set starts at five columns, the number of rooms, the number of bathrooms, the land size and the latitude and longitude, and later widens to seven with the addition of building area and year built.

## Results

| Model | Validation MAE |
| --- | --- |
| Decision tree, no size limit | 265,345 |
| Decision tree, 5 leaf nodes | 347,380 |
| Decision tree, 50 leaf nodes | 258,171 |
| Decision tree, 500 leaf nodes | 243,496 |
| Decision tree, 5,000 leaf nodes | 255,575 |
| Random forest, 100 trees | **191,670** |

For comparison, the same unlimited tree measured on its own training data returns a mean absolute error of 434.72. The average validation property value is 1,091,516.

## Techniques Covered

**Missing value handling.** Row wise removal with `dropna`, and the trade off it carries when more than half the dataset is lost.

**Target and feature selection.** Separating the column to be predicted from the columns the model is allowed to see.

**Decision tree regression.** Training a tree and reading its predictions, with a fixed random state for reproducibility.

**In sample versus held out evaluation.** Measuring mean absolute error on training data and on a hidden validation split, and the gap between the two.

**Hyperparameter tuning.** A reusable function that builds, trains and scores a tree at a given size limit, used to map the underfitting and overfitting curve across four tree sizes.

**Ensemble methods.** A random forest averaging 100 trees, compared against the best single tree.

## Repository Structure

```
.
├── House Prices Machine Model by Egwuogu Ibukun.ipynb                               # the full workflow, from loading to the forest
├── House Price Prediction Machine Learning Model by Egwuogu Ibukun Documentation.docx   # technical write up of each stage
└── README.md
```

## Running the Notebook

```bash
pip install pandas scikit-learn jupyter
jupyter notebook "House Prices Machine Model by Egwuogu Ibukun.ipynb"
```

The notebook reads `melb_data.csv` from a local path set near the top. Point it at your own copy before running. The dataset is publicly available as the Melbourne Housing Snapshot.

## Key Takeaways

A model tested on its own training data tells you nothing. The gap between 434.72 and 262,494 is not a gap between two models. It is the same model measured once meaninglessly and once honestly.

Model complexity has an optimum rather than a direction. Error falls as a tree gains enough detail to describe real patterns, then rises again as the extra detail starts describing individual training rows. The lowest point sits at 500 leaf nodes for this data.

Averaging several imperfect models beats tuning one carefully. The forest outperformed the best tuned single tree on default settings, with no size selection required.

Decisions made during cleaning constrain everything downstream. Removing more than half the dataset took one line of code, and every error figure reported here is an error on what survived it.

## Author

**Ibukun Egwuogu**

Data analyst and Power BI developer working in Python, SQL and Power BI.
