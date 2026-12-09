# Time Series — AIRINA Labs

A Quarto-based course site for **Time Series Analysis and Forecasting**, hosted by [AIRINA Labs](https://airina-labs.github.io/AIRINA-Labs/).

- **Live site**: <https://airina-labs.github.io/time-series/>
- **Catalogue entry**: <https://airina-labs.github.io/courses/applied/series-temporelles/>
- **Sister sites**: [ML](https://airina-labs.github.io/machine-learning/) · [DL](https://airina-labs.github.io/deep-learning/) · [NLP](https://airina-labs.github.io/nlp/) · [RL](https://airina-labs.github.io/reinforcement-learning/) · [Bayesian Statistics](https://airina-labs.github.io/bayesian-statistics/) · [MLOps](https://airina-labs.github.io/mlops/) · [TDA](https://airina-labs.github.io/tda/) · [Linear Algebra with Julia](https://airina-labs.github.io/linear-algebra-julia/) · [Numerical Analysis with Python](https://airina-labs.github.io/numerical-analysis-python/)

## Structure

```
.
├── index.qmd
├── about.qmd
├── lectures/   # The TS problem · ARIMA · State-space · Modern methods · Evaluation
├── labs/       # ARIMA airline-passenger forecast end-to-end
├── resources.qmd
├── assets/styles.css      # TS-steel + sunset
├── _quarto.yml
└── .github/workflows/publish.yml
```

## Local development

```bash
pip install quarto-cli numpy pandas matplotlib statsmodels scikit-learn \
            pmdarima arch prophet
quarto preview
quarto render
```

## Licence

Content: CC BY 4.0 · Code: MIT

## Citation

```bibtex
@misc{airina2026ts,
  title        = {Time Series},
  author       = {{AIRINA Labs}},
  year         = {2026},
  howpublished = {\url{https://airina-labs.github.io/time-series/}}
}
```
