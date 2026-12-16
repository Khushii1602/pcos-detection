# PCOS Detection — Machine Learning Study

An exploratory machine-learning notebook comparing classification methods on a PCOS research dataset.

## Approach

1. Load and inspect the research data using pandas.
2. Explore distributions and relationships using visualizations.
3. Prepare features and split the dataset into training and test sets.
4. Compare classifiers and tune selected models using scikit-learn.
5. Evaluate results with confusion matrices, classification reports and accuracy.

The notebook explores linear classifiers, support-vector classification, decision trees, random forest, gradient boosting and k-nearest neighbors.

## Tools

Python, NumPy, pandas, Matplotlib, seaborn and scikit-learn.

## Reproduce

- Open [the research notebook](pcos-newiiiiieproject%202.ipynb) in Jupyter or Google Colab.
- Install required packages: `numpy pandas matplotlib seaborn scikit-learn openpyxl`.
- Obtain the original authorized research datasets separately; the notebook references local CSV/Excel input paths.
- Update the data paths for your environment and run the cells in order.

## Limitations

This is an educational classification experiment, not a validated medical diagnostic tool. Results depend on dataset quality, sampling, features, and evaluation methodology. Do not use the notebook to diagnose PCOS or make treatment decisions.
