
# Auto Insurance Pricing & Risk Classification

An independent actuarial research project using
frequency-severity generalized linear models (GLMs)
to estimate automobile insurance pure premiums and
evaluate risk-based pricing strategies.

**Tools:** R, RStudio, R Markdown, dplyr, ggplot2

**Author:** Yuxi Liu | University of Toronto

Actuarial Science & Statistics | SOA Exam P & FM Passed

## Research Objective

Insurance policyholders with different driver and vehicle
characteristics may have different expected claims costs.

This project investigates whether a frequency-severity
pricing model can identify these differences and provide
useful information for actuarial pricing decisions,
compared with a uniform portfolio-average approach.

## Dataset

The analysis uses the publicly available French Motor
Third-Party Liability Insurance dataset (freMTPL2).

- Original policy records: 678,013
- Cleaned policy records: 668,896
- Total exposure: 353,893.2 years
- Positive-cost claims: 26,443
- Total claims costs: EUR 59.91 million

Data source:
[CASdatasets](https://dutangc.github.io/CASdatasets/reference/freMTPL.html)

## Methodology

1. Data cleaning and claims reconciliation
2. Exploratory analysis of insurance risk factors
3. Poisson GLM for claim frequency with an exposure offset
4. Gamma GLM for claim severity with claim count weights
5. Expected pure premium estimation
6. Out-of-sample model evaluation
7. Risk classification and calibration analysis

### Pricing Framework

Expected Pure Premium = Expected Frequency × Expected Severity

The two models are combined to estimate annual expected
claims costs for individual policies based on driver
and vehicle characteristics.

## Portfolio Summary

| Metric | Result |
|---|---:|
| Cleaned policies | 668,896 |
| Annual claim frequency | 0.07472 |
| Average claim severity | EUR 2,265.58 |
| Observed pure premium | EUR 169.28 |
| Training policies | 535,116 |
| Testing policies | 133,780 |

## Key Findings

### 1. Driver Age and Insurance Risk

Drivers aged 18–24 show higher observed claim frequency
and pure premium than older driver groups.

However, the adjusted frequency model reveals that
age-group differences change after controlling for
other risk characteristics, highlighting the importance
of multivariable modeling.

![Claim Frequency by Driver Age](figures/frequency_by_driver_age.png)

![Observed Pure Premium by Driver Age](figures/pure_premium_by_driver_age.png)

### 2. Risk Classification

The highest predicted risk group has an observed annual
pure premium of approximately EUR 392, compared with
EUR 104 for the lowest predicted risk group.

This represents a 3.77-fold difference in observed
claims costs, demonstrating the potential of the model
to identify broad differences in insurance risk.

![Actual vs Expected Pure Premium](figures/risk_classification.png)

However, observed claims costs are relatively similar
across the first three risk groups, suggesting that
further refinement is needed to distinguish between
neighboring lower-risk categories.

### 3. Model Evaluation

| Evaluation Metric | Result |
|---|---:|
| Baseline weighted MSE | 88,203,655 |
| GLM weighted MSE | 88,192,598 |
| Weighted MSE reduction | 0.013% |
| Overall actual-to-expected ratio | 0.9221 |
| Poisson dispersion statistic | 1.755 |

Although the GLM provides useful risk differentiation,
its improvement in weighted prediction error is marginal.

The overall A/E ratio also indicates that further
calibration is necessary, while the frequency model
shows evidence of overdispersion.

![Severity Model Diagnostics](figures/severity_residual_diagnostics.png)

## Business Recommendations

- Consider differentiated pure premiums where observed
  claims experience supports meaningful risk differences.
- Review and refine lower-risk classification categories.
- Monitor actual-to-expected loss ratios at both portfolio
  and risk-group levels.
- Investigate alternative frequency models and assess
  sensitivity to extreme claims.

## Limitations

The dataset reflects historical French motor insurance
experience and may not represent current Canadian
insurance conditions.

Data reconciliation excluded some reported claims,
which may introduce selection bias.

In addition, overdispersion, extreme claims, and
calibration differences require further investigation.

The estimated pure premiums represent expected claims
costs rather than final commercial insurance premiums.

## Project Files

| File or Folder | Description |
|---|---|
| Auto_Insurance_Pricing.Rmd | Complete reproducible analysis |
| docs/ | Full HTML research report |
| figures/ | Research visualizations |
| results/ | Model results and summary tables |

## Reproducing the Analysis

Install the required R packages:

```r
install.packages(c("dplyr", "ggplot2", "knitr", "rmarkdown"))
```

Open `Auto_Insurance_Pricing.Rmd` in RStudio and knit
the document to HTML.

The analysis includes code for downloading the original
dataset. A fixed dataset version and random seed are
used to support reproducibility.

## Research Applications

- Actuarial pricing
- Insurance risk classification
- Frequency-severity modeling
- Pure premium estimation
- Model validation and calibration

This project is intended for educational and
actuarial research purposes.

## Full Research Report

https://yuxiliu-168.github.io/auto-insurance-pricing-glm/
