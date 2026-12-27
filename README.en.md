# E-commerce order outcomes

[Download ZIP](https://github.com/davron-davronov/amazon-order-analysis/archive/refs/heads/main.zip) · [Dataset](data/Amazon.csv) · [Source](data/SOURCE.md)

[Русский](README.md) · [Python](analysis.py) · [Notebook](analysis.ipynb) · [Report in Russian](reports/analysis.pdf)

Home & Kitchen had 534 returns out of 12,864 delivered or returned orders (4.15%). Books had 4.00%. Check return reasons before acting.

![Overview](reports/chart1.png)

## Run

Extract the ZIP first. The source CSV is included. On Windows with Python 3.10, double-click run.bat. It creates a virtual environment, installs dependencies and runs the analysis and tests. Internet access is required for package installation. Alternatively, from the project directory in a Python 3.10 virtual environment:

```sh
python -m pip install -r requirements.txt
python run.py
```

Results are in reports/. PDF and Excel files are snapshots. To use the optional notebook, install JupyterLab separately.
