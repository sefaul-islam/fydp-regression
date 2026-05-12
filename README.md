# Regression Model With SHAP Explanations

This project contains a Jupyter notebook that:

- generates a synthetic regression dataset,
- trains a linear regression model,
- computes SHAP values,
- and visualizes global and local feature contributions.

The main notebook is:

- [regression_shap_explainer.ipynb](regression_shap_explainer.ipynb)

## Requirements

- Python 3.12 or later
- Jupyter Notebook or VS Code with the Jupyter extension
- Python packages:
  - numpy
  - pandas
  - scikit-learn
  - matplotlib
  - shap
  - ipykernel

## Setup

From the project folder:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install numpy pandas scikit-learn matplotlib shap ipykernel jupyter
```

If you already have the `.venv` folder in this project, you can activate it directly:

```bash
source .venv/bin/activate
```

## Run the Notebook

Start Jupyter and open the notebook:

```bash
jupyter notebook
```

Then open [regression_shap_explainer.ipynb](regression_shap_explainer.ipynb) and run the cells from top to bottom.

If you are using VS Code, open the notebook and select the `.venv` Python kernel when prompted.

## What the Notebook Shows

- Synthetic data generation with `make_regression`
- Linear regression training and evaluation
- SHAP explanation setup
- Global feature importance plot
- Waterfall plot for one prediction
- Force plot for one prediction
- Summary violin and scatter plots

## Notes

- The notebook uses a manual RMSE calculation for compatibility with newer scikit-learn versions.
- The force plot is rendered with Matplotlib so it displays reliably in the notebook without requiring JavaScript notebook trust settings.
