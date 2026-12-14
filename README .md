# Matas Denmark — Marketing Campaign A/B Testing

An end-to-end marketing analytics project investigating whether promotional advertisements are associated with a higher purchase conversion rate than neutral public service announcements (PSAs).

## Project at a glance

| Item | Details |
|---|---|
| Business context | Matas Denmark (project scenario) |
| Analysis type | Two-group A/B test |
| Control group | `psa` — neutral public service announcement |
| Treatment group | `ad` — promotional advertisement |
| Primary metric | Purchase conversion rate |
| Statistical test | Two-sided two-proportion Z-test |
| Confidence interval | 95% Newcombe confidence interval |
| Tools | Python, Pandas, NumPy, Matplotlib, Seaborn, Statsmodels, Jupyter Notebook / Google Colab |

## STAR Project Story

### 1. Situation

Matas Denmark wants to understand whether promotional advertising encourages more customers to make a purchase than a neutral public service announcement.

The project uses the **Marketing A/B Testing** dataset from Kaggle. Each record represents a user and includes their experiment group, whether they converted, the number of ads they saw, and the day and hour on which they saw the most ads.

**Business question:** Does the promotional-ad group have a higher purchase conversion rate than the PSA control group?

### 2. Task

The objective was to compare purchase conversion between the two groups and determine whether the observed difference is statistically significant.

The analysis aimed to:

- Calculate conversion rates for the control and treatment groups.
- Measure the absolute conversion lift and relative uplift.
- Test the difference using a two-proportion Z-test.
- Estimate a 95% confidence interval for the conversion-rate difference.
- Explore conversion patterns by advertising frequency and day of the week.
- Translate the findings into practical campaign recommendations.

### 3. Approach

The analysis was completed in Python using the following workflow:

1. **Data acquisition:** Downloaded the Kaggle dataset using the Kaggle API in Google Colab.
2. **Data preparation:** Loaded the CSV with Pandas, standardised column names, removed the redundant index column, and checked data types, missing values, duplicate rows, and duplicate user IDs.
3. **Experiment-group review:** Compared the number of users in each group and examined advertising exposure using `total_ads`.
4. **Conversion analysis:** Calculated purchases and conversion rates for each group.
5. **Uplift analysis:** Calculated the absolute difference in conversion rates (percentage points) and relative uplift.
6. **Statistical testing:** Applied a two-sided two-proportion Z-test at a significance level of 0.05.
7. **Confidence interval:** Used the Newcombe method to calculate a 95% confidence interval for the difference in conversion rates.
8. **Behavioural analysis:** Explored conversion rates across advertising-frequency buckets and days of the week.
9. **Business interpretation:** Considered campaign scaling, frequency optimisation, and the need to evaluate profitability before making a rollout decision.

#### Experiment design

| Group | Role | Experience |
|---|---|---|
| `psa` | Control | Neutral public service announcement |
| `ad` | Treatment | Promotional advertisement |

**Hypotheses**

- **Null hypothesis (H₀):** The purchase conversion rates are equal: \(p_{ad} = p_{psa}\).
- **Alternative hypothesis (H₁):** The purchase conversion rates are different: \(p_{ad} \ne p_{psa}\).
- **Significance level:** \(\alpha = 0.05\).

### 4. Result

#### Conversion results

| Metric | PSA (Control) | Ad (Treatment) |
|---|---:|---:|
| Total users | 23,524 | 564,577 |
| Purchases | 420 | 14,423 |
| Conversion rate | 1.79% | 2.55% |

The promotional-ad group recorded a higher observed conversion rate.

| Statistical measure | Result |
|---|---:|
| Z-statistic | 7.37 |
| P-value | 1.705 × 10⁻¹³ |
| Significance level (α) | 0.05 |
| Absolute conversion lift (Ad − PSA) | +0.77 percentage points |
| Relative conversion uplift | +43.09% |
| 95% Newcombe confidence interval for the lift | +0.59 to +0.94 percentage points |

**Statistical conclusion:** Since the p-value is below 0.05, the null hypothesis is rejected. The observed difference in conversion rates is statistically significant.

**Business interpretation:** In this dataset, the promotional-ad group converted at a higher rate than the PSA group. The confidence interval is entirely above zero, supporting a positive difference in conversion rates.

#### Recommendations

1. **Test promotional creative further:** The results support further testing of promotional advertisements when the objective is purchase conversion.
2. **Investigate frequency and timing:** Use the frequency and day-of-week analysis to inform additional experiments, while checking for ad fatigue and audience differences.
3. **Measure profitability before scaling:** Conversion lift alone does not establish business profitability. Evaluate incremental gross margin, advertising cost, customer acquisition cost (CAC), average order value (AOV), and longer-term retention.
4. **Validate the experiment design:** The groups are highly imbalanced (approximately 96% `ad` and 4% `psa`). Review the assignment and exposure process, and consider a properly randomised, pre-planned holdout experiment before making causal or broad rollout claims.

## Key analytical concepts demonstrated

- A/B testing: control and treatment groups
- Data loading, cleaning, and quality checks
- Exploratory data analysis (EDA)
- Conversion-rate calculation
- Absolute lift and relative uplift
- Null and alternative hypotheses
- Two-proportion Z-test and p-value interpretation
- Statistical significance
- 95% confidence interval (Newcombe method)
- Segment analysis by ad frequency and day of week
- Business recommendations based on analytical findings

## Dataset

- **Source:** [Marketing A/B Testing — Kaggle](https://www.kaggle.com/datasets/faviovaz/marketing-ab-testing)
- **File used:** `marketing_AB.csv`
- **Main fields used:** `user_id`, `test_group`, `converted`, `total_ads`, `most_ads_day`, and `most_ads_hour`.

Please follow Kaggle's dataset terms and attribution requirements when reusing the data.

## How to run

The notebook was developed for Google Colab.

1. Download or clone this project repository.
2. Open `Matas_Marketing_Campaign_AB_Testing_Corrected.ipynb` in [Google Colab](https://colab.research.google.com/) or Jupyter Notebook.
3. Obtain the dataset from the Kaggle link above.
4. Configure Kaggle API credentials in Colab when prompted.
5. Run the notebook cells in order.

### Main Python libraries

```bash
pip install pandas numpy matplotlib seaborn statsmodels kaggle
```

## Project file

- `Matas_Marketing_Campaign_AB_Testing_Corrected.ipynb` — notebook containing the data preparation, analysis, statistical testing, visualisations, and recommendations.

## Important limitation

The dataset has a substantial difference in group sizes. A small p-value indicates strong statistical evidence of a difference under the test's assumptions; it does not, by itself, prove that the advertisement caused the difference or that the campaign generated additional profit. Random assignment, exposure comparability, and business economics should be validated before acting on the result.

---

*This is an independent portfolio analysis using a public Kaggle dataset. It is not an official Matas study and does not use Matas customer data.*
