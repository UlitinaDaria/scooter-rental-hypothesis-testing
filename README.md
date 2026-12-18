# Scooter Rental Data Analysis and Hypothesis Testing

## Project overview

Exploratory analysis of scooter rental trips, subscription plans and monthly revenue. The project compares subscribers and non-subscribers, tests business hypotheses and models trip duration and distance distributions.

## Data

Three datasets: users, rides and subscription plans. The source datasets are not included in this repository. The original notebook retains its source URLs. Names in saved table previews have been replaced with placeholders.

## Methodology

- Data quality checks, duplicate removal and date processing
- Exploratory analysis of user demographics, subscriptions and trip characteristics
- Joining user, ride and tariff data; calculating monthly revenue per user
- One-sided independent-sample and one-sample t-tests (significance level: 0.05)
- Normal distribution modeling using CDF and PPF

## Results

The analysis uses 18,068 rides and 1,534 users after duplicate removal (835 Free and 699 Ultra).

| Metric | Free | Ultra |
| --- | ---: | ---: |
| Mean trip duration (minutes) | 17.39 | 18.55 |
| Mean monthly revenue per user in observed months (RUB, integer display) | 322 | 359 |

| Alternative hypothesis | p-value | Original test decision |
| --- | ---: | --- |
| Subscribers take longer trips | 3.16e-35 | Reject H0 |
| Mean subscriber trip distance exceeds 3,130 m | 0.91954 | Fail to reject H0 |
| Subscribers generate higher mean monthly revenue | 1.73e-37 | Reject H0 |

Under the fitted normal distribution, the estimated probability of a subscriber trip lasting more than 30 minutes is 2.0%, and the probability of a trip lasting 20–30 minutes is 37.7%. The modeled 90th percentile of trip distance across both plans is 4,501.94 m.

These are results of the original exploratory analysis, not causal estimates. Repeated observations from the same user may limit the independence assumption of the t-tests. The normal distribution estimates are model-based, not observed population proportions.

## Usage

Install dependencies with `pip install -r requirements.txt` and open `scooter_rental_hypothesis_testing.ipynb` in Jupyter. Running the notebook requires authorized access to the original data sources. Saved outputs are retained for review.
