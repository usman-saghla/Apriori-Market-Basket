# Apriori Market Basket Analysis

Minimal project to run the Apriori algorithm on the `Market_Basket_Optimisation.csv` dataset using Python in a Jupyter notebook.

## Contents
- `apriori.ipynb`: Notebook with data prep, model training, and results.
- `Market_Basket_Optimisation.csv`: Sample transactions dataset.

## Requirements
- Python 3.8+
- Jupyter (Notebook/Lab)
- Packages: `pandas`, `numpy`, `matplotlib`, `apyori`

## Quick Start
1. (Optional) Create/activate an environment
   - Conda: `conda create -n apriori python=3.10 -y && conda activate apriori`
2. Launch Jupyter in this folder and open `apriori.ipynb`:
   - `jupyter notebook` or `jupyter lab`
3. In the notebook, run the install cell:
   - `%pip install apyori`
4. Run all cells top-to-bottom.

## Notes
- Uses `%pip install` (recommended in Jupyter) instead of `!pip install`.
- Transactions ignore missing entries.
- `Support`, `Confidence`, `Lift` are coerced to numeric for sorting.

## Troubleshooting
- Pip warning: "Use '%pip install' instead of '!pip install'"
  - Replace `!pip install` with `%pip install`.
- Sorting error: "Column 'Lift' has dtype object"
  - Ensure numeric coercion is present, or use:
```python
resultsinDataFrame.dropna(subset=['Lift']).nlargest(10, 'Lift')
```
- File not found:
  - Ensure `Market_Basket_Optimisation.csv` is in the same folder as the notebook.

## References
- Apyori: `https://pypi.org/project/apyori/`
- Association rules (Apriori): `https://en.wikipedia.org/wiki/Association_rule_learning`
