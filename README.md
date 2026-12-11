# reservoir-porosity-ml-pso
# Reservoir Porosity Prediction via Ensemble ML & PSO-Hybrid Modelling

Machine learning pipeline for predicting subsurface porosity in Niger Delta petroleum reservoirs using real geophysical well-log datasets, comparing 7 ensemble methods and Particle Swarm Optimization (PSO) hyperparameter tuning.

## Overview
Accurately estimating reservoir porosity is critical for hydrocarbon reserve evaluation and sustainable extraction planning. This project evaluates multiple ensemble learning architectures and hybrid PSO-tuned models against real geophysical well-log measurements.

## Methodology & Models
- Data Preprocessing:** Well-log data cleaning, feature scaling, outlier handling, and exploratory correlation analysis across geophysical log curves.
- Models Evaluated (7 Ensemble Techniques): Random Forest, Gradient Boosting (GBDT), XGBoost, Extra Trees, AdaBoost, Bagging, and Stacking/Voting Ensembles.
- Optimization: Particle Swarm Optimization (PSO) applied for automated hyperparameter tuning and hybrid model performance improvement.
- Evaluation Metrics: R^2, RMSE, and MAE across training and unseen validation/test well splits.

## Tech Stack
- Language: Python
- Libraries: Scikit-Learn, XGBoost, Pandas, NumPy, Matplotlib/Seaborn

## Repository Structure
- `notebooks/` — Jupyter notebooks for EDA, model training, and PSO tuning
- `src/` — Modular Python scripts for preprocessing and evaluation
- `requirements.txt` — Python dependencies
- `README.md` — Project documentation

## Quickstart
1. Clone the repository: `git clone https://github.com/Saia87/reservoir-porosity-ml-pso.git`
2. Navigate to the folder: `cd reservoir-porosity-ml-pso`
3. Install dependencies: `pip install -r requirements.txt`
4. Run the notebooks or training scripts inside `notebooks/` or `src/`.
