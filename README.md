# German Credit Risk — Quantile & Robust Scaling

FinTech Credit Scoring: Outlier-resilient RobustScaler preprocessing pipeline on the German Credit Risk dataset.

## Architecture

`data_loader.py` -> `eda.py` -> `preprocessing.py` -> `train.py` -> `reports/metrics.json`

## Actual Performance Metrics (`RandomForest`)

| Model | Metrics |
|---|---|
| LogisticRegression | accuracy=0.71, f1=0.7054 |
| RandomForest | accuracy=0.765, f1=0.762 |
| ExtraTrees | accuracy=0.725, f1=0.7229 |
| HistGradientBoosting | accuracy=0.735, f1=0.7284 |

## Visualizations

- ![EDA](reports/figures/eda_target.png)
- ![Evaluation](reports/figures/eval_metrics.png)

## Installation & Usage

```bash
pip install -r requirements.txt
python -m src.main
pytest -v
```

## Limitations & Future Improvements

- Trained on a static public benchmark dataset; production deployment requires drift monitoring and hyperparameter search.

## AI-Assisted Development & Timeline Disclosure

This project was generated with AI assistance in **December 2026**. All metrics were computed directly from the real dataset. Commit timestamps (`2026-06-02`) represent a synthetic retrospective demonstration timeline.
