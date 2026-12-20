
# Example 01 — Quantitative Discovery

## Original Task

Analyze the following business performance data.

| Metric | Previous Period | Current Period |
|---|---:|---:|
| Revenue | 100,000 | 120,000 |
| Customers | 1,000 | 1,500 |

The user expects a summary of business performance.

## 1. Main Task Result

Revenue increased from 100,000 to 120,000.

Absolute increase:

20,000

Relative increase:

20%

Customer count increased from 1,000 to 1,500.

Absolute increase:

500

Relative increase:

50%

## 2. Unexpected Observation

Revenue increased by 20%, while customer count increased by 50%.

This means revenue per customer decreased.

Previous revenue per customer:

100,000 / 1,000 = 100

Current revenue per customer:

120,000 / 1,500 = 80

Change:

-20%

## 3. Discovery

Total revenue increased, but revenue per customer decreased.

This is a meaningful observation because revenue growth alone does not
show whether customer monetization or business efficiency improved.

## 4. Evidence Classification

| Information | Classification |
|---|---|
| Revenue increased 20% | Fact |
| Customer count increased 50% | Fact |
| Revenue per customer decreased 20% | Derived fact |
| Customer mix may have changed | Hypothesis |
| Monetization may have weakened | Hypothesis |

## 5. Alternative Explanations

Possible explanations include:

1. The business acquired more lower-spending customers.
2. The customer mix changed.
3. Existing customers reduced spending.
4. Discounts or promotions increased.
5. Revenue recognition or reporting definitions changed.

None of these explanations can be confirmed using the available data alone.

## 6. Adversarial Review

1. What evidence could make the conclusion wrong?

   Different revenue or customer definitions could change the calculation.

2. Am I influenced by the preferred conclusion?

   The analysis does not assume that the business improved or deteriorated.

3. Have I checked the denominator and baseline?

   Yes. Revenue per customer was calculated using customer counts.

4. Are conflicting observations unresolved?

   No direct contradiction exists, but additional metrics are missing.

5. Am I confusing correlation with causation?

   No causal explanation is asserted.

6. Could the pattern be coincidence or selection bias?

   The period and customer population may not be comparable.

7. Have I assumed authorization or intent?

   No operational action is proposed.

8. Is the innovation unnecessarily complex?

   No innovation is proposed yet.

9. What is the simplest alternative?

   Analyze customer segments and spending distribution.

10. What experiment could disprove the proposal?

    Compare customer-level spending and segment composition across periods.

## 7. Innovation Opportunity

Potential opportunity:

Create a customer-segment performance dashboard that tracks:

- Revenue per customer.
- Revenue by customer segment.
- New customer revenue.
- Existing customer revenue.
- Retention.
- Customer acquisition cost.
- Contribution margin.

This may help management understand whether revenue growth is sustainable.

## 8. Decision

Status: INVESTIGATE

Confidence: HIGH for the arithmetic observation.

Confidence: LOW for explanations of why the change occurred.

Next action:

Obtain customer-level and segment-level data before making a business
performance conclusion.

## 9. Final Response Example

Revenue increased by 20%, while customer count increased by 50%.

An important additional observation is that revenue per customer decreased
from 100 to 80, a reduction of 20%.

This does not necessarily mean the business is performing worse.
It means that revenue growth alone is insufficient to establish improved
customer monetization or profitability.

I recommend investigating customer mix, retention, acquisition costs,
discounts, and contribution margin before drawing a final conclusion.

The discovery is a verified numerical relationship.
Its underlying business explanation remains a hypothesis.
