# Optimizing Loan Portfolio Allocation Using Monte Carlo Simulation

## Overview

This project analyzes how an investment firm should allocate **$10 million** across Lending Club consumer loan grades using Monte Carlo simulation. Instead of relying only on average returns, the project models the full probability distribution of portfolio outcomes to evaluate expected profit, default volatility, downside risk, and Value at Risk.

The project was completed for **BUDT 758Z** and uses simulation modeling to compare two portfolio strategies:

* **Risk-Neutral Portfolio**
* **Risk-Averse Portfolio**

The final recommendation is based on the trade-off between expected return and downside risk.

## Business Problem

An investment firm wants to allocate capital across different Lending Club consumer loan grades. Each loan grade has a different risk-return profile. Higher-risk grades may offer higher interest returns, but they also carry greater default risk and potential principal loss.

The key business question is:

**How should $10 million be allocated across loan grades to maximize expected return while maintaining an acceptable level of risk?**

This problem is important because traditional models that rely on average returns may underestimate the likelihood of severe losses. Monte Carlo simulation allows the portfolio manager to evaluate thousands of possible outcomes and understand both upside potential and downside exposure.

## Project Objective

The objective of this project was to build a simulation model that:

* Estimates expected portfolio profit
* Models default uncertainty by loan grade
* Captures volatility in loan returns
* Compares risk-neutral and risk-averse allocation strategies
* Quantifies downside risk using Value at Risk
* Provides a recommendation for capital allocation strategy

## Dataset

The project uses historical Lending Club loan data. The dataset was filtered to include only loans with final outcomes:

* `Fully Paid`
* `Charged Off`

Loans marked as `Current` were excluded because their final repayment outcome was unknown and could distort default probability estimates.

## Data Preparation

Two key performance columns were created:

### Profit

```text id="usiv89"
Profit = total_pymnt - funded_amnt
```

This measures the absolute dollar gain or loss for each loan.

### Return on Investment

```text id="gti6ov"
ROI = Profit / funded_amnt
```

ROI normalizes loan performance and allows comparison across loan grades regardless of loan size.

## Exploratory Data Analysis

The EDA focused on understanding loan behavior across grades. The analysis examined:

* Loan volume by grade
* Fully Paid vs. Charged Off distributions
* ROI distributions by loan grade
* Differences in default behavior across grades
* Distribution shape of successful and defaulted loans

A key finding from EDA was that loan ROI is **bimodal**. Successful loans cluster around positive interest-based returns, while charged-off loans create a long left tail due to principal losses.

## Input Modeling

The project used @RISK Batch Fit to model uncertainty by loan grade and loan outcome.

Instead of fitting one distribution to all loans, the model separated each grade into two outcome-based distributions:

1. ROI distribution for Fully Paid loans
2. ROI distribution for Charged Off loans

This approach better reflects credit risk because loan outcomes are not normally distributed. A loan either performs successfully or defaults, creating two distinct return behaviors.

### Stochastic Inputs

The simulation model included the following random inputs:

* Loan outcome using a Bernoulli distribution
* ROI for Fully Paid loans
* ROI for Charged Off loans
* Default probability by loan grade

### Distribution Fitting

Distribution selection was based on @RISK’s statistical fit tools, including:

* Akaike Information Criterion
* Bayesian Information Criterion

The model used different fitted distributions depending on loan grade and outcome type.

Examples included:

* Normal or Logistic distributions for Fully Paid loans
* Extreme Value or Triangular distributions for Charged Off loans
* Bernoulli distributions for default outcomes

## Simulation Model

The model simulated portfolio performance across **10,000 iterations**.

For each iteration:

1. Capital was allocated across selected loan grades.
2. A loan outcome was simulated for each grade.
3. If the simulated outcome was Fully Paid, ROI was sampled from the Fully Paid distribution.
4. If the simulated outcome was Charged Off, ROI was sampled from the Charged Off distribution.
5. Simulated ROI was multiplied by allocated capital.
6. Profit across all grades was summed to calculate total portfolio profit.

## Decision Variables

The main decision variables were:

* Total capital allocation
* Percentage weight assigned to each loan grade
* Inclusion or exclusion of loan grades based on risk-return characteristics

The total investment capital was fixed at:

```text id="s9hs6j"
$10,000,000
```

## Portfolio Strategies Compared

### Risk-Neutral Portfolio

The Risk-Neutral strategy allocates more capital toward higher-yield, higher-risk loan grades. Its objective is to maximize expected profit, even if that increases downside risk.

### Risk-Averse Portfolio

The Risk-Averse strategy allocates more capital toward safer loan grades, especially Grade A. Its objective is to reduce downside risk and probability of loss, even if that means accepting lower expected profit.

## Results

| Metric                 | Risk-Neutral Portfolio | Risk-Averse Portfolio |
| ---------------------- | ---------------------: | --------------------: |
| Expected Net Profit    |          $1,383,818.64 |         $1,044,363.19 |
| Standard Deviation     |          $1,548,933.93 |         $1,062,086.09 |
| 99th Percentile Upside |             $4,212,953 |            $2,580,944 |
| Probability of Loss    |                   ~18% |                  ~16% |

## Risk-Neutral Portfolio Insights

The Risk-Neutral portfolio produced the higher expected profit, but also carried greater downside risk.

Key results:

* Higher expected mean profit
* Wider distribution of outcomes
* Greater volatility
* Higher probability of loss
* Larger downside exposure during poor-performing iterations

The 5% Value at Risk for the Risk-Neutral strategy was approximately:

```text id="xl759q"
-$1,383,818.64
```

This means there is a 5% chance that the portfolio could lose more than approximately $1.38 million.

## Risk-Averse Portfolio Insights

The Risk-Averse portfolio produced lower expected profit but a more stable return distribution.

Key results:

* Lower expected mean profit
* Narrower distribution of outcomes
* Lower volatility
* Lower Value at Risk
* More predictable portfolio performance

The 5% Value at Risk for the Risk-Averse strategy was approximately:

```text id="ikc0oh"
-$1,058,461.18
```

Compared with the Risk-Neutral strategy, the Risk-Averse approach reduced downside risk by more than $320,000.

## Key Insights

* Lending Club portfolio returns are highly sensitive to default risk.
* ROI distributions are bimodal, so average-return models are insufficient.
* Separating Fully Paid and Charged Off loans produces a more realistic simulation model.
* The Risk-Neutral portfolio has higher expected upside but exposes the firm to larger tail losses.
* The Risk-Averse portfolio captures a meaningful portion of upside while reducing downside exposure.
* Value at Risk is a useful metric for determining liquidity reserve requirements.
* The Risk-Averse strategy is more suitable for funds that cannot tolerate large drawdowns.

## Business Recommendations

### 1. Maintain Liquidity Buffers Based on VaR

The firm should maintain a cash reserve equal to the 95% Value at Risk of the selected portfolio strategy. This helps ensure solvency during adverse credit conditions.

### 2. Prefer Risk-Averse Allocation for Standard Funds

The Risk-Averse strategy is recommended for most investment funds because it captures a large share of the expected upside while significantly reducing downside risk.

### 3. Use Risk-Neutral Allocation Only with Strong Capital Reserves

The Risk-Neutral strategy may be appropriate only for institutions with enough capital depth to absorb major drawdowns during poor economic conditions.

### 4. Avoid Relying on Average Returns Alone

Portfolio allocation should consider the full distribution of outcomes, not just expected profit. Tail risk and probability of loss are essential for sound decision-making.

## Tools & Technologies

* Microsoft Excel
* @RISK
* Monte Carlo Simulation
* Distribution Fitting
* Lending Club loan data
* Data cleaning
* Exploratory data analysis
* Risk modeling
* Value at Risk analysis
* Portfolio optimization

## Project Structure

```text id="naic4w"
Loan-Portfolio-Monte-Carlo-Simulation/
│
├── README.md
├── BUDT758Z_Report.docx
├── data/
│   ├── raw/
│   │   └── lending_club_loans.csv
│   └── processed/
│       └── cleaned_lending_club_loans.csv
│
├── excel_model/
│   └── monte_carlo_simulation_model.xlsx
│
├── visuals/
│   ├── eda_charts/
│   ├── distribution_fits/
│   └── simulation_outputs/
│
└── docs/
    └── final_report.pdf
```

## Limitations

This model is based on historical Lending Club loan performance, which may not fully reflect future economic conditions. Default rates can change significantly during recessions, interest rate shifts, or changes in borrower behavior.

Additional limitations include:

* The model assumes historical default probabilities are representative of future risk.
* Macroeconomic variables were not directly included.
* Loan-level diversification within each grade was simplified.
* Correlation between defaults was not explicitly modeled.
* Results depend on distribution choices from @RISK.

## Future Improvements

Future versions of this project could include:

* Macroeconomic stress testing
* Scenario analysis for recession conditions
* Correlated default modeling
* Loan-level simulation instead of grade-level simulation
* Optimization using Solver or nonlinear programming
* Efficient frontier visualization
* Dynamic rebalancing strategies
* Risk-adjusted return metrics such as Sharpe ratio

## Conclusion

This project demonstrates how Monte Carlo simulation can support better investment decisions under uncertainty. By modeling default outcomes, ROI distributions, and downside risk, the analysis shows that the Risk-Averse portfolio offers a stronger balance between return and risk for most standard investment funds.

Although the Risk-Neutral portfolio generates higher expected profit, its wider distribution and larger Value at Risk make it suitable only for investors with high risk tolerance and sufficient capital reserves. The Risk-Averse strategy is the recommended allocation because it preserves much of the upside while reducing the likelihood and severity of losses.
