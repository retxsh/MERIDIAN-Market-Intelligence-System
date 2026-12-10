# 03. Marketing Mathematics & Statistics
## Why marketers need mathematics and statistics

Marketing creates a ridiculous amount of data. Impressions, clicks, sessions, leads, conversions, revenue, retention, churn, audience growth, campaign costs, survey responses, experiments, attribution reports and forecasts arrive from different platforms, each with its own definitions and incentives.

The problem is not a lack of numbers. The problem is that people often do not know what the numbers actually mean.

A dashboard says conversion rate increased by 18%. Great. Was that an 18% relative increase or an 18-percentage-point increase? Did the number move because the campaign improved, because the audience changed, because the sample was tiny or because the tracking broke? Is the result statistically uncertain? Is it commercially meaningful? Did marketing cause the increase, or did sales, seasonality, pricing or a competitor's outage contribute?

A marketer who cannot answer those questions is at the mercy of whoever built the dashboard.

Mathematics gives you the ability to calculate performance correctly. Statistics gives you a way to reason about incomplete, noisy data. Together, they help you distinguish a real improvement from a random fluctuation, an attractive report from a profitable campaign, and a relationship from a causal effect.

You do not need to become a mathematician or a full-time data scientist. You do need to understand the mechanics well enough to challenge assumptions, check calculations, design sensible tests and make decisions without bluffing.

This document covers the maths behind everyday marketing metrics and the statistical methods used in research, experimentation, forecasting and measurement.

## How to use this document

The aim is not to turn every marketer into a statistician. The aim is to make it difficult for a dashboard, vendor report or confident colleague to mislead you with a number. Treat each formula as a model with a definition and assumptions, not as a magic incantation. When you use a metric in a decision, record its numerator, denominator, unit, population, period, source system and exclusions. When you use a statistical method, record the design, assumptions, uncertainty and decision it is meant to support.

This is one master document for the discipline—not 20 disconnected notes.

- Read the worked examples. The point is to understand the calculation, not memorise a formula.
- Use the tables to compare metrics and statistical concepts.
- Follow the diagrams to understand how calculations connect.
- Open the collapsible sections for deeper explanations and knowledge checks.
- Use the formula reference when analysing a campaign or reviewing a report.

All company and campaign numbers used in examples are illustrative unless explicitly stated otherwise. They are not industry benchmarks. Currency examples use Indian rupees (₹) where useful.

### Visual legend

| Signal | Meaning |
|---|---|
| 🟦 Blue | Inputs, definitions and measurement |
| 🟩 Green | Correct calculation or supported conclusion |
| 🟨 Yellow | Uncertainty, assumptions or caution |
| 🟥 Red | Error, bias, risk or misleading interpretation |
| 🟪 Purple | Experimentation, modelling and decision-making |

---

# 1. Arithmetic, percentages and ratios

Marketing mathematics starts with ordinary arithmetic. It sounds basic, but a surprising amount of reporting error comes from confusing percentages, percentage points, ratios, denominators and time periods.

## Percentages

A percentage expresses a value as a share of 100.


**Formula:** `Percentage = (Part) / (Whole) × 100`


If 240 out of 1,200 website visitors submit a form:


**Formula:** `(240) / (1,200) × 100 = 20%`


The denominator matters. “20% converted” is incomplete unless you say 20% of what: visitors, sessions, unique users, clicks, qualified leads or opportunities?

## Percentage change

Percentage change compares a new value with an old value.


**Formula:** `Percentage Change = (New Value - Old Value) / (Old Value) × 100`


If monthly leads increase from 800 to 1,000:


**Formula:** `(1,000-800) / (800)×100 = 25%`


Leads increased by 25%.

If leads fall from 1,000 to 800, the change is:


**Formula:** `(800-1,000) / (1,000)×100 = -20%`


Leads decreased by 20%.

## Percentage points vs. percentage change

This distinction is non-negotiable.

Suppose conversion rate moves from 4% to 5%.

- Absolute change = 1 percentage point.
- Relative percentage change = (5 − 4) ÷ 4 × 100 = 25%.

Saying “conversion increased by 1%” is ambiguous and often wrong. Say “increased by 1 percentage point” or “increased by 25% relative to the previous rate.”

| Old rate | New rate | Percentage-point change | Relative change |
|---:|---:|---:|---:|
| 2% | 3% | +1 pp | +50% |
| 4% | 5% | +1 pp | +25% |
| 10% | 12% | +2 pp | +20% |
| 20% | 18% | −2 pp | −10% |

## Ratios

A ratio compares two quantities.

If a company generates ₹5 lakh in revenue from ₹1 lakh in advertising spend, revenue-to-ad-spend is 5:1. That may be described as 5x ROAS if the revenue is the revenue attributed to those ads and the definitions are consistent.

Ratios can be expressed as:
- 5:1
- 5x
- 500%
- 5 units for every 1 unit

Do not mix the formats without explaining them. A 5:1 ratio is not 5%.

## Absolute values and relative values

“Revenue increased by ₹10 lakh” is an absolute change. “Revenue increased by 20%” is a relative change. Both are useful, but they answer different questions. A 20% increase on ₹50,000 is ₹10,000; a 20% increase on ₹5 crore is ₹1 crore.

### Common arithmetic mistakes

| Mistake | Why it is wrong | Better practice |
|---|---|---|
| Reporting a rate without its denominator | The audience or event being measured is unclear | State numerator, denominator and period |
| Confusing percentage points with percentage change | Exaggerates or understates the movement | Report both when useful |
| Comparing different time windows | Seasonality and duration distort comparison | Use equivalent periods |
| Adding percentages from different bases | The bases may not be comparable | Recalculate from raw counts |
| Averaging rates directly | Groups may have different sizes | Use a weighted rate |
| Ignoring zero or missing values | Can distort averages and ratios | Define missing-data treatment |

### Read the denominator before trusting the percentage

A percentage is not a complete metric until its denominator is named. A 4% conversion rate could mean four purchases per 100 ad clicks, four purchases per 100 landing-page sessions, or four purchases per 100 unique visitors. Those are different behaviours and often different populations. If one dashboard counts sessions and another counts people, the percentages can disagree without either calculation being arithmetically wrong.

Suppose a campaign receives 10,000 clicks. Analytics records 8,000 landing-page sessions because some clicks fail to load, repeat, or get blocked. The site records 320 purchases. Purchase rate per click is 320 / 10,000 = 3.2%. Purchase rate per session is 320 / 8,000 = 4.0%. Both calculations are valid, but they answer different questions. Use click-based conversion to evaluate the full ad-to-purchase path; use session-based conversion to evaluate what happened after the page loaded. State the denominator every time you report the rate.

**A practical audit:** write the metric as a fraction before writing it as a percentage. Name the numerator, denominator, population, time window and deduplication rule. For example: “first-time paid customers acquired from campaign X during 1–30 June / eligible unique landing-page visitors from the same campaign and period.” This level of precision prevents teams from quietly changing definitions when a result looks uncomfortable.

**Do not average percentages casually.** If one campaign has 10 conversions from 100 visits (10%) and another has 90 from 900 (10%), the combined rate is 100 / 1,000 = 10%. But if the second campaign has 90 from 300 (30%), the combined rate is 100 / 400 = 25%, not the unweighted average of 20%. The correct combined rate is calculated from combined counts, or from a weighted average using each denominator as its weight.


# 2. Growth rates and compound growth

Growth rate measures how quickly a metric changes over time.

## Period-over-period growth


**Formula:** `Growth Rate = (Current Period - Previous Period) / (Previous Period)×100`


If monthly revenue moves from ₹8 lakh to ₹9.2 lakh, growth is 15%.

## Month-over-month (MoM) and year-over-year (YoY)

- **MoM:** compares a month with the immediately preceding month.
- **Quarter-over-quarter (QoQ):** compares a quarter with the previous quarter.
- **Year-over-year (YoY):** compares a period with the same period in the previous year.

YoY comparisons can reduce some seasonal distortion, but do not automatically remove it. A festival calendar, product launch, pricing change or unusual event can still make periods incomparable.

## Compound growth

Growth compounds when each period's growth applies to the already increased base.


**Formula:** `Future Value = Starting Value×(1+g)^n`


Where:
- `g` = growth rate per period, expressed as a decimal.
- `n` = number of periods.

If a customer base of 10,000 grows 5% each month for 12 months:


**Formula:** `10,000×(1.05)^( 12 )≈17,959`


It does not become 16,000 by adding 5% of the original base every month. Each month's increase is calculated on the updated base.

## Compound annual growth rate (CAGR)

CAGR expresses the smoothed annual growth rate between a starting and ending value.


**Formula:** `CAGR = ((Ending Value) / (Starting Value))^( 1/n )-1`


If revenue rises from ₹1 crore to ₹1.5 crore over three years:


**Formula:** `CAGR = (1.5/1)^( 1/3 )-1 ≈ 14.47%`


CAGR does not mean the business grew by exactly 14.47% every year. It is the constant annual rate that would produce the same start and end values.

```mermaid
xychart-beta
    title "Illustrative compounding: 5% monthly growth"
    x-axis "Month" [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12]
    y-axis "Customers" 0 --> 20000
    line [10000, 10500, 11025, 11576, 12155, 12763, 13401, 14071, 14775, 15514, 16289, 17103, 17959]
```

### When growth rates mislead

- A small starting base can create a huge percentage increase.
- Growth in leads may not mean growth in customers.
- Growth in revenue may come from price increases rather than more customers.
- Growth can be negative while the absolute business remains large.
- One unusually strong month can distort a short-term trend.
- Compounding assumptions become unrealistic if the market, capacity or retention cannot support them.

### Growth is a comparison, not a story about cause

A growth rate tells you how two values compare. It does not explain why they changed. If leads rise from 800 to 1,000, growth is 25%; the calculation cannot tell you whether the cause was higher spend, a stronger offer, seasonality, a new channel, improved tracking or a change in lead qualification. Keep the descriptive statement (“leads rose 25%”) separate from the causal explanation (“the new campaign caused the increase”).

Compounding matters because each period's growth is applied to the new base. At 10% monthly growth, a starting value of 1,000 becomes 1,100, then 1,210, then 1,331. It does not become 1,300 after three months. The compound formula is ending value = starting value × (1 + rate)^number of periods. For a decline, use a negative rate: a 10% monthly decline multiplies the base by 0.90 each month. Repeated percentage declines also compound; they are not simple subtraction from the original value.

CAGR is useful for smoothing a multi-year path into one equivalent annual rate, but it hides the path. A business that grows 50%, falls 20%, then grows 30% can have the same start and end points as a much steadier business. The CAGR does not reveal volatility, cash constraints or the timing of growth. Always show the start, end, elapsed periods and, when the path matters, the intermediate values.

**Comparison discipline:** compare like with like. Month-over-month can be distorted by different month lengths, holidays, billing cycles and campaign schedules. Year-over-year controls some seasonality but can be distorted by a one-off event in the comparison year. For a young product with a small base, absolute change is important alongside percentage change: going from 2 to 6 customers is 200% growth, but it is only four additional customers.


# 3. CPM, CPC, CTR, CPL and CPA

Paid media reporting uses a family of metrics. Each one describes a different stage of the advertising process.

| Metric | Full form | Formula | What it measures |
|---|---|---|---|
| CPM | Cost per thousand impressions | Spend ÷ impressions × 1,000 | Cost of showing ads |
| CPC | Cost per click | Spend ÷ clicks | Average cost of a click |
| CTR | Click-through rate | Clicks ÷ impressions × 100 | Share of impressions that produced clicks |
| CPL | Cost per lead | Spend ÷ leads | Cost to generate a lead |
| CPA | Cost per acquisition/action | Spend ÷ defined acquisitions/actions | Cost of a defined conversion |

CPM uses 1,000 impressions because it is a cost per thousand, not cost per one impression.

### Worked campaign example

An advertiser spends ₹60,000 and receives:
- 300,000 impressions.
- 6,000 clicks.
- 300 leads.
- 30 customers.

Calculations:

| Metric | Calculation | Result |
|---|---|---:|
| CPM | ₹60,000 ÷ 300,000 × 1,000 | ₹200 |
| CPC | ₹60,000 ÷ 6,000 | ₹10 |
| CTR | 6,000 ÷ 300,000 × 100 | 2% |
| CPL | ₹60,000 ÷ 300 | ₹200 |
| Media CPA | ₹60,000 ÷ 30 | ₹2,000 |

The media CPA is ₹2,000 only under the stated scope. If agency fees, creative production, tools and salaries are included, fully loaded acquisition cost will be higher.

### How the metrics connect


**Formula:** `Impressions arrow Clicks arrow Leads arrow Customers`


A lower CPC is not automatically better. If cheaper clicks come from a low-intent audience and do not convert, the final CPA may increase.

```mermaid
flowchart LR
    A["300,000 impressions<br/>CPM ₹200"]:::blue --> B["6,000 clicks<br/>CTR 2% • CPC ₹10"]:::teal
    B --> C["300 leads<br/>CPL ₹200"]:::purple
    C --> D["30 customers<br/>Media CPA ₹2,000"]:::green
    classDef blue fill:#dbeafe,stroke:#2563eb,color:#172554,stroke-width:2px
    classDef teal fill:#ccfbf1,stroke:#0f766e,color:#134e4a,stroke-width:2px
    classDef purple fill:#ede9fe,stroke:#7c3aed,color:#3b0764,stroke-width:2px
    classDef green fill:#dcfce7,stroke:#16a34a,color:#14532d,stroke-width:2px
```

**Interpretation:** CPM diagnoses exposure cost, CTR helps evaluate the ad's ability to earn a click, CPC measures click cost, CPL measures lead cost and CPA measures the cost of a defined action or acquisition. None of these alone proves profitability.

### Diagnose the paid-media chain, not just the cheapest metric

CPM, CTR, CPC, CPL and CPA describe different points in a delivery chain. CPM reflects the cost of buying exposure. CTR reflects the proportion of impressions that generated clicks. CPC combines auction cost and click response. CPL adds the landing page and lead-capture experience. CPA adds whatever happens between lead capture and the defined conversion. A weak result at the bottom can originate much earlier in the chain—or after the lead has been handed to sales.

Consider two campaigns with equal spend of ₹60,000. Campaign A generates 300,000 impressions, 3,000 clicks, 180 leads and 18 customers. Campaign B generates 200,000 impressions, 2,000 clicks, 160 leads and 24 customers. A has more reach and clicks; B has fewer leads but more customers. A's lead-to-customer rate is 10%, while B's is 15%. If customer value is comparable, B may be the stronger acquisition source despite lower volume. Optimising only for CPL would miss this.

Use a consistent metric dictionary. Define whether impressions are served or viewable; whether clicks are all clicks or link clicks; whether leads are raw forms or validated leads; whether CPA means a purchase, qualified opportunity or paying customer; and whether spend includes agency fees, creative production and taxes. Platform-reported conversions may use different attribution windows and modelling from analytics or CRM records.

**Diagnostic sequence:** first check delivery (CPM and reach), then response (CTR and CPC), then page experience (click-to-session rate and landing-page conversion), then lead quality (qualified rate), then sales outcome (close rate and customer acquisition cost). Segment by audience, creative, placement, device and geography only when sample sizes support the comparison. Averages can hide a placement that spends heavily but contributes few qualified customers.


# 4. CAC, LTV, ROAS and MER

These metrics connect marketing activity to customer and revenue economics.

## Customer acquisition cost (CAC)


**Formula:** `CAC = (Included Sales and Marketing Acquisition Costs) / (New Customers Acquired)`


Define the cost scope. Media-only CAC, channel CAC, blended CAC and fully loaded CAC are not interchangeable.

## Lifetime value (LTV)

LTV estimates the economic value a customer generates over the relationship. A simplified subscription approximation is:


**Formula:** `LTV≈(ARPA×Gross Margin) / (Customer Churn Rate)`


This requires revenue and churn to use the same period. It is an approximation, not a universal formula. Cohort contribution models are often more useful.

## Return on ad spend (ROAS)


**Formula:** `ROAS = (Revenue Attributed to Ads) / (Advertising Spend)`


If ads spend ₹1 lakh and are credited with ₹4 lakh in revenue, ROAS is 4x or 400%.

ROAS is not profit. It does not automatically deduct product costs, fulfilment, discounts, refunds, sales salaries or other expenses. Attribution rules also determine which revenue receives credit.

## Marketing efficiency ratio (MER)


**Formula:** `MER = (Total Business Revenue) / (Total Marketing Spend)`


If total revenue is ₹50 lakh and total marketing spend is ₹10 lakh, MER is 5x.

MER is a blended efficiency indicator. It does not prove that marketing caused all the revenue in the numerator. Revenue may also come from organic demand, repeat purchases, sales activity, brand effects or other factors.

| Metric | Numerator | Denominator | Main use |
|---|---|---|---|
| CAC | Included acquisition costs | New customers | Customer acquisition cost |
| LTV | Expected customer value | Not a simple spend denominator | Customer relationship economics |
| ROAS | Ad-attributed revenue | Ad spend | Platform / campaign revenue efficiency |
| MER | Total revenue | Total marketing spend | Blended marketing efficiency |

### One campaign, four different stories

A campaign can have:
- Strong ROAS but weak contribution after product and delivery costs.
- Low CAC but customers who churn immediately.
- Strong LTV estimates but a very long payback period.
- Improving MER because organic demand grew, even though paid media performance did not change.

Always read these metrics together with margin, retention, cash timing, cohort performance and incrementality.

### These four metrics answer four different financial questions

CAC asks what it costs the business to acquire a customer. LTV estimates the economic value generated by a customer over a defined relationship. ROAS compares attributed revenue with advertising spend. MER compares total revenue with a broader marketing-spend denominator. They should not be treated as interchangeable “efficiency” scores.

A ₹1,00,000 campaign that reports ₹4,00,000 attributed revenue has 4.0x ROAS. That does not mean the campaign produced ₹3,00,000 profit. Revenue must still pay for product cost, fulfilment, discounts, refunds, payment fees, support, sales commissions, overhead and the cost of marketing itself. If gross margin is 40%, the ₹4,00,000 revenue contributes only ₹1,60,000 before other operating costs. After ₹1,00,000 ad spend, ₹60,000 remains before the other costs. The commercial interpretation changes dramatically.

CAC should use a clearly defined cost pool and customer count. If the company spends ₹5 lakh across paid media, agency, creative and relevant marketing tools and acquires 100 new customers, fully loaded marketing CAC is ₹5,000. If sales salaries and commissions are included, the result becomes a broader sales-and-marketing CAC. Neither is universally correct; label the scope and use it consistently. Do not divide spend by leads and call it customer CAC.

LTV is especially sensitive to assumptions. A simple subscription approximation is average revenue per account per period × gross margin ÷ customer churn rate per period, when churn is stable and the model's assumptions are appropriate. It is not a universal law. Cohort-based observed contribution is often more defensible: sum the gross profit or contribution generated by customers over the observed period, then be explicit about any extrapolation beyond that period. For non-contractual businesses, repeat-purchase behaviour and customer lifespan need separate treatment.

**Decision rule:** evaluate acquisition against contribution and payback, not revenue ratios alone. A high LTV:CAC estimate built on optimistic retention assumptions can justify spending that the cash flow cannot support. Show the calculation, cost scope, margin basis, cohort window and uncertainty.


# 5. AOV, conversion rates and retention

## Average order value (AOV)


**Formula:** `AOV = (Revenue from Orders) / (Number of Orders)`


If revenue from 500 orders is ₹10 lakh, AOV is ₹2,000.

Be explicit about whether the revenue figure includes taxes, shipping, discounts, cancellations and refunds. Different systems may calculate AOV differently.

## Conversion rate


**Formula:** `Conversion Rate = (Conversions) / (Eligible Opportunities)×100`


The phrase “eligible opportunities” matters. A website conversion rate might use sessions, users or clicks as the denominator. A sales conversion rate might use leads, qualified leads or opportunities.

Example: 400 purchases from 20,000 sessions = 2% session-to-purchase conversion.

## Retention rate

Retention measures the share of a starting cohort that remains active or continues to meet a defined condition after a period.

A common customer retention formula is:


**Formula:** `Retention Rate = (Customers at End - New Customers Acquired) / (Customers at Start)×100`


Suppose a subscription business starts the month with 1,000 customers, ends with 1,050 and acquired 150 new customers:


**Formula:** `(1,050-150) / (1,000)×100 = 90%`


This assumes the counts are defined consistently and that the difference between ending and new customers represents retained starting customers. For rigorous analysis, use customer-level cohort data.

## Cohort retention

A cohort is a group of customers who share a starting event or period, such as sign-up month or first purchase month. Cohort analysis tracks what happens to that same group over time.

| Acquisition cohort | Month 0 | Month 1 | Month 2 | Month 3 |
|---|---:|---:|---:|---:|
| January | 100% | 70% | 55% | 45% |
| February | 100% | 75% | 60% | 50% |
| March | 100% | 68% | 52% | — |

These figures are illustrative. They show that February's cohort retained better than January's by Month 3. March has not reached Month 3 yet; do not treat missing future periods as zero.

### Averages and rates need a population definition

Average order value is usually revenue divided by orders, but “revenue” may mean gross merchandise value, net sales after discounts, or net revenue after refunds and taxes. An AOV increase can come from customers buying more items, a price increase, fewer discounts, or a shift toward expensive products. It does not automatically mean customers are more satisfied or that profit improved.

Conversion rate is equally definition-sensitive. A purchase conversion rate can be orders / sessions, purchasers / unique visitors, or orders / clicks. If one person makes three orders, orders-per-visitor can exceed 100%; purchasers-per-visitor cannot. Choose the measure that matches the question. For a checkout optimisation test, session-to-order may be useful. For customer acquisition, new purchasers per eligible visitor may be more relevant.

Retention is not simply the inverse of churn unless both measures use the same population, time interval and definition. Logo retention counts customers; revenue retention weights the value of customer accounts. A business can retain 95% of accounts while losing a large share of revenue if its largest customers leave. Conversely, it can lose many small customers while expanding revenue among the remaining accounts.

Cohort analysis solves a major averaging problem: customers acquired at different times have had different amounts of time to behave. Group customers by a shared starting event—such as first purchase month—and compare their subsequent activity at equal customer ages. Month 1 retention should compare each cohort's first month after acquisition, not calendar months with different exposure. For subscription products, specify whether a retained customer must be active on the exact day, at any point during the month, or still subscribed at month-end.

**Interpretation check:** whenever AOV, conversion or retention moves, split the metric into its components. Check product mix, channel mix, new versus returning customers, device, geography, discounting, refunds and cohort age. The headline average tells you that something changed; segmentation and decomposition help identify what changed.


# 6. Churn and repeat purchase rates

## Customer churn

Customer churn measures the share of customers lost from a starting base during a period.


**Formula:** `Customer Churn Rate = (Customers Lost During Period) / (Customers at Start of Period)×100`


If a subscription business starts with 2,000 customers and loses 100, monthly logo churn is 5%.

Do not include newly acquired customers in the denominator when calculating a simple starting-cohort churn rate. Define how you handle pauses, reactivations, cancellations and downgrades.

## Revenue churn

Revenue churn measures recurring revenue lost from the starting base because of cancellations or contraction. Net revenue retention also includes expansion and is a different calculation.

## Repeat purchase rate

A common definition is:


**Formula:** `Repeat Purchase Rate = (Customers with 2+ Purchases) / (Customers with at least 1 Purchase)×100`


The exact definition varies. State the observation window and whether the measure counts customers, orders or transactions.

## Why the time window matters

A customer who bought yesterday has had almost no opportunity to make a second purchase. A customer acquired 12 months ago has had much more time. Compare cohorts with equal observation windows or use time-to-repeat methods.

### Churn is a relationship ending, and the definition changes the answer

Customer churn is commonly the number of customers lost during a period divided by the number of customers at the start of that period. That calculation assumes a defined starting population and a rule for what counts as “lost.” In a monthly subscription business, cancellation may be observable. In ecommerce, a customer who has not purchased for 60 days is not necessarily churned; the business needs a defensible inactivity window based on its normal repurchase cycle.

Suppose a subscription business starts the month with 1,000 customers and 40 cancel. Logo churn is 40 / 1,000 = 4%. If the business also adds 100 customers during the month, ending customers are 1,060, but churn should not be calculated as 40 / 1,060. The denominator is the opening customer base because those are the customers exposed to the risk of churning at the start of the period. New customers acquired mid-period need separate treatment in cohort or survival analysis.

Revenue churn adds another layer. If customers who leave represent ₹2 lakh of monthly recurring revenue from an opening ₹50 lakh, gross revenue churn is 4%. Net revenue retention also accounts for expansion and contraction among the starting customer base. Expansion can offset churn, so net revenue retention may exceed 100% even while some customers leave. Do not use net revenue retention as a substitute for logo retention; it answers a different question.

Repeat purchase rate is useful for transactional businesses, but define the observation window and eligible customer base. Customers who purchased yesterday have had less opportunity to repeat than customers acquired a year ago. A fair comparison uses cohorts with equal observation windows or a model that accounts for time at risk.

**Common trap:** annualising a monthly churn rate by multiplying it by 12 ignores compounding. If monthly churn is 4% and remains constant, the approximate annual retention is 0.96^12, or about 61.3%; annual churn is about 38.7%, not 48%. This assumes a stable rate and comparable monthly exposure.


# 7. Funnel conversion mathematics

A funnel breaks a journey into stages. Each stage has a volume and a conversion rate to the next stage.

Suppose a B2B funnel has:
- 10,000 website visitors.
- 1,000 leads.
- 300 marketing-qualified leads.
- 120 sales-qualified leads.
- 30 customers.

| Stage | Volume | Conversion from previous stage |
|---|---:|---:|
| Visitors | 10,000 | — |
| Leads | 1,000 | 10% |
| MQLs | 300 | 30% |
| SQLs | 120 | 40% |
| Customers | 30 | 25% |

Overall visitor-to-customer conversion:


**Formula:** `(30) / (10,000)×100 = 0.3%`


The overall conversion is also the product of the stage conversion rates:


**Formula:** `10%×30%×40%×25%=0.3%`


### Funnel leakage

If the business wants 50 customers and the last-stage SQL-to-customer conversion is 25%, it needs 200 SQLs. If MQL-to-SQL is 40%, it needs 500 MQLs. If lead-to-MQL is 30%, it needs about 1,667 leads. If visitor-to-lead is 10%, it needs about 16,667 visitors.

This is reverse funnel mathematics: start with the outcome and work backwards using explicit conversion assumptions.

```mermaid
flowchart TD
    A["10,000 visitors"]:::blue -->|10%| B["1,000 leads"]:::teal
    B -->|30%| C["300 MQLs"]:::purple
    C -->|40%| D["120 SQLs"]:::orange
    D -->|25%| E["30 customers"]:::green
    classDef blue fill:#dbeafe,stroke:#2563eb,color:#172554,stroke-width:2px
    classDef teal fill:#ccfbf1,stroke:#0f766e,color:#134e4a,stroke-width:2px
    classDef purple fill:#ede9fe,stroke:#7c3aed,color:#3b0764,stroke-width:2px
    classDef orange fill:#ffedd5,stroke:#ea580c,color:#7c2d12,stroke-width:2px
    classDef green fill:#dcfce7,stroke:#16a34a,color:#14532d,stroke-width:2px
```

### Funnel analysis rules

- Define each stage operationally.
- Use unique people or accounts when that is the intended unit.
- Avoid mixing sessions, users, leads and opportunities in one denominator.
- Account for time lag between stages.
- Segment by channel, audience, geography, offer and cohort.
- Check tracking and deduplication.
- Investigate the stage with the greatest business impact, not just the largest percentage drop.

A large drop is not automatically a problem. Some qualification is intentional. The question is whether the drop is expected, healthy and economically justified.

### Funnel maths is a flow model, not just a pretty pyramid

A funnel describes how a defined population moves through sequential stages. Each stage needs an entry rule, an exit rule, a time window and an identity rule. “Lead,” “qualified lead,” “opportunity” and “customer” must mean the same thing across marketing, sales and analytics. If teams change stage definitions, conversion rates can appear to improve even when the underlying customer journey has not.

For a simple sequential funnel, stage conversion equals the number entering the next stage divided by the number entering the current stage. Overall conversion from the first stage to the final stage equals final outcomes divided by the original eligible population. If 10,000 visitors generate 1,000 leads, 200 qualified leads, 80 opportunities and 20 customers, the stage rates are 10%, 20%, 40% and 25%. Overall visitor-to-customer conversion is 20 / 10,000 = 0.2%.

The multiplication identity is useful: 10% × 20% × 40% × 25% = 0.2%. It shows why modest losses at several stages compound into a low end-to-end conversion rate. It also helps scenario planning. If the business can realistically improve qualified-lead-to-opportunity conversion from 40% to 50%, the model estimates the potential downstream impact while holding other stages constant. That “holding constant” assumption must be stated; in reality, improving volume or qualification may change later-stage rates.

Funnel reports can be distorted by timing. A lead created in the final week of a month may not become a customer until the next month. Comparing same-month leads and same-month customers can therefore misstate conversion. Use cohort-based conversion windows, such as the percentage of leads that become customers within 30, 60 or 90 days, and report immature cohorts separately.

**Diagnose the largest economic leak, not automatically the largest percentage leak.** A 50% drop at a tiny low-value stage may matter less than a 10% drop among high-value opportunities. Estimate the value of recoverable volume, the cost of intervention and whether the stage is actually controllable by marketing.


# 8. Weighted averages and cohort calculations

A simple average gives every observation equal weight. A weighted average gives observations weight according to their size or importance.

## Why simple averages can mislead

Two campaigns:

- Campaign A: 100 clicks, 10 conversions = 10% conversion.
- Campaign B: 900 clicks, 90 conversions = 10% conversion.

Combined conversion is 100 conversions from 1,000 clicks = 10%.

Now change Campaign B to 900 clicks and 45 conversions = 5%.

The simple average of campaign rates is (10% + 5%) ÷ 2 = 7.5%. But the actual combined rate is:


**Formula:** `(10+45) / (100+900) = 5.5%`


The correct combined rate is weighted by the number of clicks.


**Formula:** `Weighted Rate = (Σ Conversions) / (Σ Eligible Opportunities)`


## Weighted average formula


**Formula:** `x_w = (Σ w_i x_i) / (Σ w_i)`


Where `x_i` is each value and `w_i` is its weight.

### Where marketers use weighted averages

- Combined conversion rates.
- Average selling price across products.
- Blended CPC and CPM.
- Average revenue per account.
- Channel-level CAC blended across acquisition volume.
- Cohort retention across different cohort sizes.

Do not average averages unless the weights are equal or the calculation is otherwise justified.

## Cohort calculations

A cohort analysis keeps the same group of customers together over time. It helps prevent a growing customer base from hiding poor retention among older customers.

For revenue retention, track the starting cohort's recurring revenue, expansion, contraction and churn. For ecommerce, track the first-purchase cohort's repeat purchase, revenue and contribution over subsequent months.

### Weighting is how you stop small groups from dominating the average

A simple average gives every observation equal weight. That is appropriate when each observation represents one equally relevant unit. It is wrong when observations represent different volumes, exposures or economic sizes. Marketing reports often combine campaigns, regions, channels, products or cohorts with very different denominators.

Imagine three campaigns with conversion rates of 2%, 4% and 10%. The unweighted average is 5.33%. But if they generated 10,000, 1,000 and 100 sessions respectively, conversions are 200, 40 and 10. The combined conversion rate is 250 / 11,100 = 2.25%. The 10% campaign contributes only 100 sessions, so it should not receive the same weight as the 10,000-session campaign when calculating the overall rate.

For rates, the natural weight is often the denominator: sessions for session conversion, impressions for CTR, spend for cost-weighted summaries only when that is the intended question, and customer count for per-customer averages. Be careful: “average CPC” can mean total spend / total clicks, which is click-weighted, or the simple average of campaign-level CPCs. These values answer different questions.

Cohorts add time and composition. If the mix shifts toward a high-converting channel, the overall conversion rate can rise even when every channel's own conversion rate is unchanged. This is a form of mix effect and can create Simpson's paradox, where the aggregate trend differs from the trends within subgroups. Always inspect both the total and meaningful segments before claiming an intervention improved performance.

**Practical reporting standard:** include the aggregate numerator and denominator, show segment rates with their volumes, and state the weighting method. Never average averages unless you know the underlying group sizes or have a reason to give each group equal importance.


# 9. Probability and distributions

Probability describes uncertainty. It gives a mathematical language for how likely an event is under a defined model.


**Formula:** `P(A) = (Number of favourable outcomes) / (Total equally likely outcomes)`


That simple ratio works only when outcomes are equally likely. In real marketing data, probabilities are usually estimated from observed frequencies or models.

## Basic probability rules

- Probability is between 0 and 1.
- `P(A^c)=1-P(A)`, where `A^c` is the event not happening.
- For mutually exclusive events, `P(A∪ B)=P(A)+P(B)`.
- For independent events, `P(A∩ B)=P(A)P(B)`.
- Conditional probability is `P(A|B)=P(A∩ B)/P(B)`, when `P(B)>0`.

Do not assume events are independent simply because they are measured separately. A user clicking an ad and buying later are related events.

## Marketing examples

- Probability a lead becomes a customer.
- Probability a customer makes a repeat purchase within 90 days.
- Probability an email is opened under a defined measurement system.
- Probability a campaign exceeds a target conversion rate.
- Probability a customer churns in a given period.

## Common distributions

| Distribution | What it models | Marketing example |
|---|---|---|
| Bernoulli | One binary outcome: success/failure | Did a visitor convert? |
| Binomial | Number of successes across a fixed number of independent trials with the same probability | Purchases from a fixed number of eligible visitors |
| Poisson | Event counts over a fixed interval under specific assumptions | Support tickets per hour or leads per day |
| Normal | Continuous values with a symmetric bell-shaped distribution | Approximate sampling distribution of a mean under suitable conditions |
| Exponential | Waiting time between events in a Poisson process | Time between arrivals under model assumptions |
| Lognormal | Positive, right-skewed values whose logarithms are approximately normal | Customer spend or order values in some settings |
| Beta | Probability values between 0 and 1 | Bayesian modelling of a conversion probability |

A distribution is a model, not a decoration. Check whether its assumptions fit the process before using it.

### Probability describes uncertainty; it does not promise an outcome

Probability is a numerical description of how likely an event is under a defined model or set of assumptions. A 20% purchase probability does not mean exactly 20 out of every 100 customers will buy in every small batch. In repeated, comparable groups, the long-run frequency may approach 20%, but any particular group can vary substantially.

The addition rule applies to events that may overlap. The probability that a visitor clicks an ad or opens an email is not always P(click) + P(open), because some people may do both. For overlapping events, subtract the probability of the intersection: P(A or B) = P(A) + P(B) − P(A and B). The multiplication rule for independent events is P(A and B) = P(A) × P(B), but independence is a strong assumption. A customer who clicks an ad may be more likely to visit the site, so the events are not independent.

Conditional probability asks how likely an event is given that another event has occurred. For example, lead-to-customer probability is P(customer | lead), not the same as P(customer) among all website visitors. This distinction matters in lead scoring and sales forecasting. Bayes' theorem updates a prior probability when new evidence arrives; it does not magically make weak data reliable.

Distributions describe how values are spread. Conversion outcomes are often modelled as Bernoulli events at the individual level and binomial counts across a fixed number of trials under assumptions such as a common probability and independence. Revenue per customer is often skewed, with many modest purchases and a few very large ones. A normal distribution may be a poor model for such data. Time-to-conversion can be right-skewed and censored when some leads have not converted by the end of observation.

**Model before calculation:** identify the random variable, its possible values, the population, the observation process and the assumptions. Do not choose a distribution just because a software package offers it. A model is a simplification of reality; its usefulness depends on whether that simplification is adequate for the decision.


# 10. Mean, median, mode and variance

These are descriptive statistics. They summarise a dataset, but they do not tell the whole story.

## Mean

The arithmetic mean is the sum of values divided by the number of values.


**Formula:** `x = (Σ_i=1^( n )x_i) / (n)`


If five orders are ₹500, ₹600, ₹700, ₹800 and ₹2,400, the mean order value is ₹1,000.

## Median

The median is the middle value after sorting observations. If there is an even number of observations, it is commonly the average of the two middle values.

For the five orders above, median is ₹700.

The median is less affected by extreme values than the mean.

## Mode

The mode is the most frequently occurring value or category. If the most common order value is ₹699, that may be the mode.

## Variance

Variance measures average squared distance from the mean. Squaring prevents positive and negative deviations from cancelling and gives larger deviations more weight.

Population variance:


**Formula:** `σ^2 = (Σ_i=1^( N )(x_i-μ)^2) / (N)`


Sample variance:


**Formula:** `s^2 = (Σ_i=1^( n )(x_i-x)^2) / (n-1)`


The `n-1` denominator is used in the usual unbiased estimator of population variance when estimating from a sample under standard assumptions.

### Why all three measures matter

| Statistic | Useful for | Weakness |
|---|---|---|
| Mean | Overall average and many statistical models | Sensitive to outliers |
| Median | Typical middle observation in skewed data | Does not use the magnitude of every value |
| Mode | Most common value or category | Can be multiple or unstable |
| Variance | Quantifying spread in squared units | Harder to interpret directly |
| Standard deviation | Typical scale of spread around the mean | Sensitive to outliers and distribution shape |

### Example: campaign order values

Dataset A: ₹900, ₹950, ₹1,000, ₹1,050, ₹1,100.  
Dataset B: ₹300, ₹400, ₹500, ₹600, ₹3,200.

Both have a mean of ₹1,000. Their medians and spreads are very different. If you report only average order value, you miss the distribution.

### The average customer is often not a real customer

The mean is sensitive to extreme values. The median identifies the middle observation and is more resistant to outliers. The mode identifies the most common value or category. Each answers a different question, so reporting only the mean can hide the shape of customer behaviour.

Suppose five orders are ₹500, ₹550, ₹600, ₹650 and ₹5,000. The mean order value is ₹1,460, while the median is ₹600. If you use the mean to forecast what a typical customer will spend, you may substantially overstate the experience of most customers. The ₹5,000 order is real and important, but it should be understood as a high-value tail rather than allowed to distort every operational assumption.

Variance and standard deviation quantify spread around the mean. A campaign with an average of 100 leads per day and a standard deviation of 5 is more consistent than one with the same average and a standard deviation of 40, assuming comparable measurement and distribution. That consistency can matter for sales staffing, inventory and cash planning. The calculation of sample variance uses n−1 in the denominator to estimate population variance from a sample; population variance uses N when the full population is observed.

Before interpreting a mean and standard deviation, inspect a histogram, quantiles and outliers. A mean ± one standard deviation has a familiar interpretation for approximately normal data, but it does not automatically contain 68% of observations for every distribution. For heavily skewed campaign costs or revenue, quantiles and medians are often more informative.

**Choose the summary for the decision:** use the mean when total volume divided by count is economically relevant; the median for a typical observation under skew; the mode for the most common category; and spread measures to understand predictability and risk. For revenue planning, show both average and distribution rather than hiding the tail.


# 11. Standard deviation

Standard deviation is the square root of variance. It expresses spread in the same units as the original data.

Population standard deviation:


**Formula:** `σ = √(1) / (N)Σ_i=1^( N )(x_i-μ)^2`


Sample standard deviation:


**Formula:** `s = √(1) / (n-1)Σ_i=1^( n )(x_i-x)^2`


A low standard deviation means observations are relatively close to the mean. A high standard deviation means they are more spread out.

<LearningViz type_id="STANDARD_DEVIATION" locale_override="en-IN" />

### The empirical rule

For an approximately normal distribution:
- About 68% of observations fall within 1 standard deviation of the mean.
- About 95% fall within 2 standard deviations.
- About 99.7% fall within 3 standard deviations.

This is not a universal rule for all data. Marketing data is often skewed, heavy-tailed or multi-modal. Do not apply the empirical rule blindly.

### Marketing uses

- Variation in daily sales.
- Variation in order values.
- Spread of customer lifetime value.
- Variation in campaign conversion rates.
- Volatility in lead volume.
- Comparing consistency across channels.

Averages tell you the centre. Standard deviation helps you understand how much the values move around it. Also inspect histograms, percentiles and outliers; a single spread statistic cannot describe every distribution.

### Standard deviation is about dispersion, not performance quality

Standard deviation measures how far observations tend to vary around their mean, expressed in the same units as the original variable. A standard deviation of ₹200 describes spread in rupees; a standard deviation of 200 leads describes spread in lead counts. It does not tell you whether a campaign is good or bad without context. Low variance can mean reliable delivery, but it can also mean consistently poor performance.

The empirical rule—roughly 68%, 95% and 99.7% within one, two and three standard deviations—applies to an approximately normal, bell-shaped distribution. Marketing metrics often violate that shape. Spend is bounded below by zero, revenue can be highly skewed, conversion counts are discrete, and customer lifetime can be censored. Applying the rule mechanically to these distributions can produce false confidence.

Standard deviation also changes with scale. Comparing variability in revenue across a small and a large market using raw standard deviations can be misleading. The coefficient of variation (standard deviation divided by mean) can help compare relative variability when the mean is positive and the ratio is meaningful. It becomes unstable when the mean is near zero and should not be used blindly.

For campaign operations, variability has a practical cost. If daily lead volume swings widely, counsellor or sales capacity may be underused on some days and overwhelmed on others. If CAC fluctuates, a budget plan based on the mean alone may expose the business to cash risk. Consider distributions, confidence intervals and downside scenarios rather than treating the average as guaranteed.

**Separate variation sources:** observed spread may reflect real audience differences, seasonality, auction volatility, measurement noise or random sampling. Standard deviation describes the observed spread; it does not identify the cause. Segmenting data and designing experiments may help explain it.


# 12. Correlation vs. causation

Correlation measures the direction and strength of association between variables. Causation means a change in one variable produces a change in another, under a defined causal model.

Two variables can move together without one causing the other.

Examples:
- Ad spend and revenue may rise together because both increase during peak season.
- Branded search and sales may rise together because a product launch increases both.
- Email engagement and customer value may correlate because already-engaged customers are more valuable.
- Website traffic and conversions may correlate because both are driven by demand.

## Pearson correlation

Pearson's correlation coefficient `r` measures the strength and direction of a linear relationship between two variables. It ranges from −1 to +1.

- +1: perfect positive linear association.
- 0: no linear association.
- −1: perfect negative linear association.

<LearningViz type_id="CORRELATION" initial_values={{"pattern":"positive"}} locale_override="en-IN" />

A correlation near zero does not mean there is no relationship of any kind; the relationship may be nonlinear. Pearson correlation can also be sensitive to outliers.

## Why correlation does not establish causation

Common reasons:
1. **Confounding:** a third variable influences both.
2. **Reverse causality:** the outcome influences the supposed cause.
3. **Selection bias:** the observed sample differs systematically from the target population.
4. **Common trend:** two variables move together over time without a direct causal link.
5. **Measurement bias:** the variables are recorded in ways that create or distort the relationship.

### Example: ad spend and sales

A company increases ad spend during Diwali and sales increase. It would be a mistake to credit the entire sales increase to ads without considering:
- Seasonal demand.
- Discounts.
- Inventory availability.
- Competitor activity.
- Distribution and store traffic.
- Price changes.
- Existing brand demand.

To estimate causal impact, use a suitable experiment or causal design where possible. Regression can help control for observed variables, but it does not automatically eliminate unobserved confounding.

### A relationship between two metrics is not proof of a lever

Correlation measures the direction and strength of association between variables. A positive correlation means larger values of one variable tend to accompany larger values of another; a negative correlation means they tend to move in opposite directions. Correlation does not establish that changing one variable will change the other.

Suppose weekly advertising spend and revenue rise together. It is tempting to conclude that more advertising caused the revenue increase. But the business may increase spend during peak season, when demand would have risen anyway. A product launch may increase both spend and sales. A price promotion may drive sales while also triggering more advertising. The relationship can be real while the causal interpretation is wrong or incomplete.

Confounding occurs when a third variable influences both the supposed cause and outcome. Reverse causality is also possible: strong demand may lead the company to spend more, rather than spend causing demand. Selection bias appears when the analysed group is selected in a way related to both variables—for example, analysing only users who clicked an ad when click behaviour is itself influenced by intent.

Pearson's correlation captures linear association and is sensitive to outliers. A value near zero does not rule out a strong nonlinear relationship. Always plot the data, inspect outliers and consider whether the relationship is driven by a time trend or a small number of points. For ordinal or nonlinear relationships, other measures may be more appropriate.

**What supports a causal claim?** Random assignment is often the cleanest route because it balances observed and unobserved factors in expectation. When randomisation is not possible, causal designs such as difference-in-differences, regression discontinuity, instrumental variables or matched comparisons require explicit assumptions and careful diagnostics. A regression line through observational data is not, by itself, a causal design.


# 13. Confidence intervals

A confidence interval (CI) is a range produced by a statistical procedure that, under its assumptions, has a stated long-run coverage rate for the population parameter.

A common approximate interval for a sample mean when the relevant conditions hold is:


**Formula:** `Estimate ± Critical Value×Standard Error`


For a large-sample 95% normal-based interval, the critical value is approximately 1.96. For small samples with estimated population standard deviation, a t critical value is generally used.

## Worked example: conversion rate

A landing page receives 1,000 eligible visitors and 120 convert.

- Observed conversion rate = 12%.
- Approximate standard error for a proportion:


**Formula:** `SE = √(p(1- p)) / (n)`



**Formula:** `SE = √(0.12(0.88)) / (1,000) ≈ 0.0103`


A simple approximate 95% interval is:


**Formula:** `0.12 ± 1.96(0.0103)`


Approximately 9.98% to 14.02%.

This is a normal approximation. For proportions near 0 or 1, small samples or more rigorous reporting, use a method such as Wilson or an exact interval rather than blindly using this shortcut.

## Correct interpretation

A 95% confidence procedure is designed so that, over repeated samples under its assumptions, 95% of the intervals constructed this way would contain the fixed population parameter.

It is not technically correct in the frequentist framework to say there is a 95% probability that this already-calculated interval contains the fixed parameter. The parameter is treated as fixed; the interval varies across samples.

### What makes an interval wider or narrower?

- Larger sample size usually narrows the interval.
- Greater variability widens it.
- Higher confidence level widens it.
- Poor measurement and biased sampling are not repaired by a narrow interval.

A narrow confidence interval around a biased estimate is still misleading.

### A confidence interval communicates precision under a method

A confidence interval is produced by a procedure that, under its assumptions, would cover the true population parameter at the stated rate over repeated samples. A 95% confidence interval is not correctly interpreted as a 95% probability that this one fixed interval contains the true parameter in the standard frequentist framework. The parameter is treated as fixed; the interval varies from sample to sample.

For a conversion rate, the observed proportion is an estimate. Its uncertainty depends on the number of eligible observations and the observed rate. Larger samples generally produce narrower intervals, all else equal. But more rows do not fix a biased sample, broken tracking or non-independent observations. A million events from the wrong population can produce a very precise estimate of the wrong thing.

The simple normal approximation for a proportion can perform poorly with small samples or rates near zero or one. Wilson or exact binomial intervals are often preferable in those situations. If visitors are clustered by account, household, geography or repeated user identity, treating every event as independent can understate uncertainty. Use a method that reflects the actual experimental or sampling design.

When comparing two conversion rates, do not decide that they differ merely because their separate confidence intervals overlap or do not overlap. Use an interval or test for the difference between the two proportions, with the correct design assumptions. Report the estimated effect and its interval, not just a binary significant/not-significant label.

**Decision use:** a wide interval signals that the estimate is imprecise. It may justify collecting more data, pooling carefully comparable periods, or making a reversible decision. A narrow interval around a commercially trivial effect may justify no action. Precision and importance are different dimensions.


# 14. Hypothesis testing

Hypothesis testing is a structured method for evaluating whether observed data are sufficiently inconsistent with a specified null model.

In marketing, it is often used to compare:
- Two landing page conversion rates.
- Two email subject lines.
- A new onboarding flow against the existing one.
- Average order value between customer groups.
- Retention between product cohorts.

## The basic process

1. Define the business question.
2. Specify the outcome metric and population.
3. State the null hypothesis `H_0`.
4. State the alternative hypothesis `H_1`.
5. Choose a test and significance level before looking at results.
6. Calculate the test statistic and p-value or interval.
7. Check assumptions and data quality.
8. Interpret effect size, uncertainty and business impact.
9. Report the result transparently.

Example:
- `H_0`: Version A and Version B have the same conversion rate.
- `H_1`: Their conversion rates differ.

A one-sided alternative should only be used when the direction was justified and chosen before examining the data. Do not choose one-sided testing after seeing which version won.

## Type I and Type II errors

| Error | Meaning | Marketing example |
|---|---|---|
| Type I error | Rejecting a true null hypothesis | Declaring a new page better when there is no real improvement |
| Type II error | Failing to reject a false null hypothesis | Missing a real improvement because the test lacks power |

The significance level `α` is the chosen long-run Type I error rate under the test assumptions. Statistical power is `1-β`, the probability of detecting a specified effect when that effect is real under the model.

### Hypothesis testing is a disciplined comparison against a reference claim

A hypothesis test starts with a null hypothesis and an alternative hypothesis. In a landing-page experiment, the null may state that the treatment and control conversion rates are equal; the alternative may state that they differ. A one-sided alternative is appropriate only when the direction was chosen before seeing the data and an effect in the opposite direction would not be treated as evidence for the claim.

The test statistic measures how far the observed data are from what the null model would typically produce, scaled by estimated uncertainty. The p-value is the probability, assuming the null hypothesis and model assumptions, of observing a result at least as extreme as the one obtained. It is not the probability that the null is true, nor the probability the result happened “by chance.”

A valid test depends on design. Users should be assigned consistently; outcomes and windows should be defined before analysis; tracking should work in both groups; and the sample should not be repeatedly inspected with an unplanned stopping rule. If many metrics, segments and variants are tested, the chance of at least one false positive rises. Pre-specify a primary metric and account for multiple comparisons when needed.

Type I error is rejecting a true null; Type II error is failing to reject a false null. Power is the probability of detecting a specified effect under the alternative. The cost of these errors depends on the decision. A false positive in a small creative test may be cheap; a false positive that triggers a major budget reallocation can be expensive. The test threshold and design should reflect the risk, not a ritual preference for p < 0.05.

**A test does not make a bad experiment good.** If treatment and control groups differ systematically, the p-value cannot repair the bias. Randomisation, sample-ratio checks, instrumentation validation and pre-defined analysis are part of the method, not optional admin.


# 15. Statistical significance

A result is called statistically significant under a chosen test when the data meet a pre-specified decision rule, often involving a p-value and significance level such as 0.05.

A p-value is the probability, assuming the null hypothesis and model assumptions are true, of observing data at least as incompatible with the null as the data actually observed.

It is not:
- The probability that the null hypothesis is true.
- The probability the result happened “by chance” in a general sense.
- The size of the effect.
- Proof that the result matters commercially.
- A guarantee that the finding will replicate.

The American Statistical Association has explicitly warned against these common misinterpretations. See the ASA statement in the references.

### Statistical vs. practical significance

Imagine a test finds a conversion increase from 10.00% to 10.05% with a very large sample. The difference may be statistically detectable but commercially trivial.

Now imagine conversion rises from 10% to 13% in a small sample, but uncertainty is high. The estimated effect is potentially valuable, but the evidence may not yet be strong enough for a confident decision.

A responsible report includes:
- Baseline rate.
- Variant rate.
- Absolute effect in percentage points.
- Relative lift.
- Confidence interval.
- Sample size.
- Test method and assumptions.
- p-value, if used.
- Business impact and implementation cost.

<LearningViz type_id="Z_SCORE_P_VALUE" initial_values={{"zScore":1.96,"testType":"two-sided"}} locale_override="en-IN" />

### Statistical significance is not the same as a meaningful win

A statistically significant result indicates that the observed data would be relatively unusual under a specified null model and test procedure. It does not tell you whether the effect is large, profitable, durable or worth the implementation cost. With a huge sample, a tiny improvement can become statistically significant. With a small sample, a commercially valuable effect can remain uncertain.

Imagine a new checkout increases conversion from 4.00% to 4.08%. That is a 0.08-percentage-point absolute increase and a 2% relative lift. If the site receives millions of eligible sessions, the estimate may be statistically distinguishable from zero. Whether it matters depends on incremental orders, margin, engineering cost, customer experience and whether the effect persists across devices and customer types.

Conversely, a test that increases conversion from 4% to 5% may look commercially attractive but be based on too few observations to distinguish signal from noise. The correct conclusion is not “it definitely works”; it is “the estimate is promising but uncertain.” Decisions under uncertainty can still be made, but label the evidence honestly and consider the reversibility of the action.

Avoid binary thinking around a threshold. Report the effect size, confidence interval, p-value where appropriate, sample size, test duration, pre-specified metric and guardrails. A result just above 0.05 is not fundamentally different from one just below 0.05. Nor does statistical significance validate every segment discovered after slicing the data.

**Commercial significance checklist:** translate the estimated lift into incremental customers and contribution; subtract recurring and one-off implementation costs; assess operational capacity and downside risk; check guardrail metrics such as refunds, cancellations and lead quality; and test whether the effect is robust across relevant cohorts. A statistically credible change can still be a bad business decision.


# 16. Sample size and statistical power

Sample size is the number of observations included in a study or experiment. Too little data can make it difficult to distinguish a real effect from noise. More data usually improves precision, but it does not fix biased sampling, broken tracking, confounding or a badly designed experiment.

## Four major inputs

1. **Baseline rate:** the current conversion rate or outcome level.
2. **Minimum detectable effect (MDE):** the smallest effect worth detecting.
3. **Significance level (`α`):** often 5%, chosen before the test.
4. **Power (1 − `β`):** often 80% or 90%, chosen before the test.

A smaller MDE generally requires a larger sample. Higher power generally requires a larger sample. A lower significance level generally requires a larger sample.

## Approximate sample size for comparing two conversion rates

For equal-sized groups, a planning approximation for a two-sided test of two proportions depends on the baseline rate, target rate, significance level and power. In practice, use a validated sample-size calculator or statistical package and state its assumptions.

A rough normal-approximation formula is:


**Formula:** `n ≈ ([ z_1-α/2√2 p(1- p) + z_1-β√p_A(1-p_A)+p_B(1-p_B) ]^2) / ((p_B-p_A)^2)`


Where:
- `p_A` = baseline conversion rate.
- `p_B` = target conversion rate.
- `p=(p_A+p_B)/2`.
- `n` = approximate sample size per group.
- `z` values correspond to the selected confidence and power.

This is a planning approximation, not a replacement for a suitable test design. Adjust for clustering, repeated observations, unequal allocation, multiple comparisons and attrition when relevant.

### Example planning question

A page converts at 5%. The team wants to detect an increase to 6%, with 5% two-sided significance and 80% power. That is a one-percentage-point absolute effect and a 20% relative lift. The sample requirement can be substantial. Do not run a test for two days, see a temporary lead and declare victory.

## Peeking and stopping

Repeatedly checking results and stopping the moment a p-value crosses 0.05 inflates false-positive risk under common fixed-horizon testing procedures. Use a pre-defined sample size and duration, or use a sequential method designed for repeated monitoring.

Also account for:
- Weekly patterns.
- Seasonality.
- Sales-cycle delay.
- Conversion lag.
- Novelty effects.
- Returning users.
- Multiple metrics and variants.

### Sample size is a design choice, not a number to discover after launch

A sample-size calculation forces the team to define what it wants to detect. The key inputs for a two-group conversion test are the baseline conversion rate, minimum detectable effect, significance level, desired power, allocation ratio and analysis method. The minimum detectable effect should be the smallest change worth acting on—not an optimistic number chosen to make the required sample look small.

Smaller effects require larger samples because they are harder to distinguish from ordinary variation. Higher power and stricter significance thresholds also increase required sample size. If baseline conversion is 2%, detecting a relative lift of 10% means detecting a change from 2.0% to 2.2%, only 0.2 percentage points. That generally requires far more traffic than detecting a move from 2% to 3%.

Power is conditional on the assumed effect and model. A test powered for a 20% lift may have poor power to detect a 5% lift. If the true effect is smaller than the chosen minimum detectable effect, a non-significant result does not prove no effect. It may simply mean the experiment was not designed to resolve that difference.

Duration matters as much as raw sample count. Running a test across a full business cycle can reduce weekday or pay-cycle imbalance, but extending a test also increases exposure to seasonality, competitor actions and product changes. Do not stop the test the moment a dashboard turns green unless a valid sequential design was planned. Repeated peeking inflates false-positive risk under ordinary fixed-horizon testing.

**Operational planning:** estimate eligible traffic per day, required sample per arm and expected duration before launch. Add time for instrumentation QA and allow for exclusions, bot filtering and sample-ratio mismatch. If the required sample is unrealistic, choose a larger minimum effect, improve measurement, test a higher-traffic surface, or use another evidence strategy. Do not pretend an underpowered test is definitive.


# 17. Bayesian statistics

Bayesian statistics updates beliefs about unknown quantities using observed data.

Bayes' theorem:


**Formula:** `P(H|D)=(P(D|H)P(H)) / (P(D))`


Where:
- `P(H)` is the prior probability or prior belief.
- `P(D|H)` is the likelihood of the observed data under the hypothesis or parameter.
- `P(H|D)` is the posterior after observing the data.
- `P(D)` is the evidence term that normalises the result.

In Bayesian estimation, a prior distribution represents what was believed about a parameter before the new data. The likelihood describes how the data could have arisen for different parameter values. The posterior combines the two.

## Marketing example: conversion probability

Suppose a new campaign has only a small number of conversions. Instead of relying solely on a noisy point estimate, a Bayesian model can represent uncertainty about the underlying conversion rate and update that uncertainty as data arrive.

For a simple beta-binomial model:
- Prior conversion probability: `p sim Beta(α,β)`.
- Observed conversions: `x` from `n` trials.
- Posterior: `p|data sim Beta(α+x,β+n-x)`.

A prior is not permission to force the result you want. Document why it was chosen and test how sensitive the conclusion is to reasonable alternative priors.

### Bayesian vs. frequentist thinking

| Question | Frequentist approach | Bayesian approach |
|---|---|---|
| What is uncertain? | Long-run properties of procedures and estimates | Unknown parameter represented by a probability distribution |
| What is a confidence interval? | Interval procedure with long-run coverage | Not the same as a credible interval |
| What is a credible interval? | Not a standard frequentist object | Posterior interval containing a stated probability mass |
| Role of prior | No prior distribution in classical estimation | Explicit prior information |
| Interpretation | Based on repeated-sampling framework | Based on posterior probability conditional on model and prior |

Bayesian and frequentist methods can both be useful. Neither eliminates the need for sound design, valid measurement and honest assumptions.

### Bayesian updating makes prior knowledge explicit

Bayesian statistics combines a prior distribution with observed data to produce a posterior distribution. The prior represents uncertainty before the new data; the likelihood describes how probable the data are under different parameter values; the posterior is the updated uncertainty after observing the data. The result is not “subjective guessing” by default. It is a formal way to make assumptions visible and update them consistently.

For a conversion rate, a Beta prior is often paired with a Binomial likelihood because the Beta distribution is conjugate to the Binomial model. If the prior is Beta(1,1), it is uniform over rates from zero to one. After observing 20 conversions from 100 eligible visitors, the posterior is Beta(21,81) under this simple model. The posterior mean is 21 / 102, about 20.6%. This is an illustrative calculation; the prior and independence assumptions matter.

A Bayesian analysis can answer questions such as “What is the posterior probability that treatment conversion exceeds control?” or “What is the probability the lift is greater than the minimum commercially useful threshold?” These questions can map more directly to decisions than a binary p-value threshold. However, Bayesian methods do not eliminate bias, poor randomisation, bad tracking or model misspecification.

Prior choice deserves attention. A weakly informative prior can stabilise estimates in sparse data without forcing an extreme belief. Historical data may be informative, but only if the population, product, measurement and conditions are sufficiently comparable. A prior built from a different market or a previous funnel can mislead if behaviour has changed.

**Use Bayesian thinking responsibly:** document the prior and why it was chosen; show sensitivity to plausible alternatives; check the likelihood assumptions; and communicate the posterior distribution rather than only its mean. Do not use “Bayesian” as a label to make an uncertain result sound more sophisticated.


# 18. Regression

Regression models relationships between an outcome variable and one or more explanatory variables. It is used for explanation, prediction and adjustment—but a regression coefficient is not automatically a causal effect.

## Simple linear regression


**Formula:** `y = b_0 + b_1x`


Where:
- `y` = predicted outcome.
- `b_0` = intercept.
- `b_1` = slope.
- `x` = predictor.

If a simple model estimates that each additional ₹1 lakh of advertising spend is associated with ₹2 lakh more revenue, the slope is 2 in the relevant units. That is an association estimated from the data, not proof that spending another ₹1 lakh will cause ₹2 lakh in incremental revenue.

<LearningViz type_id="LEAST_SQUARE_REGRESSION" initial_values={{"fitMode":"with_intercept"}} locale_override="en-IN" />

## Multiple regression

Multiple regression includes several predictors:


**Formula:** `y = b_0+b_1x_1+b_2x_2+×s+b_kx_k`


A marketing model might include:
- Paid search spend.
- Paid social spend.
- Price or discount.
- Seasonality.
- Distribution.
- Website traffic.
- Competitor activity.
- Product availability.

The model's usefulness depends on data quality, variable selection, assumptions, sample size, multicollinearity, functional form and validation.

## Common regression risks

- **Overfitting:** the model learns noise in historical data.
- **Multicollinearity:** predictors are highly correlated, making individual coefficients unstable.
- **Omitted variable bias:** a relevant factor is left out.
- **Extrapolation:** predicting far outside the range of observed data.
- **Nonlinearity:** a straight line does not fit the real relationship.
- **Data leakage:** information unavailable at prediction time enters the model.
- **Causal overclaim:** treating association as proof of impact.

Check residuals, outliers, model fit, validation performance and the context behind the data. A high `R^2` does not prove the model is correct or causal.

### Regression is a model of conditional relationships

Linear regression estimates how an outcome varies with one or more predictors under a specified functional form. In simple regression, the fitted line is often written y = intercept + slope × x. The slope describes the expected change in y associated with a one-unit change in x in the fitted model. It is not automatically the causal effect of x.

For marketing, a model might relate weekly sales to media spend, price, promotions, seasonality and distribution. Multiple regression can help separate associations conditional on included variables, but it cannot control for important variables that were omitted or measured badly. If spend rises when demand is expected to rise, the spend coefficient may be biased by the planning process itself.

Inspect residuals—the differences between observed and predicted outcomes. Patterns in residuals can indicate nonlinearity, omitted structure, unequal variance or time dependence. Outliers can exert substantial influence. Multicollinearity occurs when predictors are strongly related, making individual coefficient estimates unstable even when overall prediction remains reasonable. A high R-squared does not guarantee a useful model or causal explanation.

Prediction and explanation are different objectives. A model can predict well using variables that are not actionable or causal. A causal model needs a credible identification strategy and assumptions beyond a good fit. For forecasting, validate on data not used to fit the model and respect time order; randomly splitting time-series observations can leak future information into training.

**Marketing use cases:** estimate demand response, forecast lead volume, understand drivers of conversion, model customer value and explore media response. For each, state the outcome, predictors, unit of analysis, time window, transformations, validation method and limitations. Treat coefficients as model-dependent estimates, not universal truths.


# 19. Forecasting and predictive analysis

Forecasting estimates future outcomes using historical data, known drivers and assumptions. Predictive analysis estimates the likelihood or value of future events at a customer, campaign, product or market level.

## Simple moving average

A moving average smooths short-term fluctuations by averaging a fixed number of recent periods.


**Formula:** `MA_t = (Y_t+Y_t-1+×s+Y_t-k+1) / (k)`


If sales over the last three months are ₹8 lakh, ₹10 lakh and ₹9 lakh, the three-month moving average is ₹9 lakh.

## Exponential smoothing

Exponential smoothing gives more weight to recent observations. A simple form is:


**Formula:** `F_t+1=α Y_t+(1-α)F_t`


Where:
- `Y_t` = actual value in the current period.
- `F_t` = forecast for the current period.
- `α` = smoothing parameter between 0 and 1.

A higher alpha reacts more strongly to recent changes. This simple form does not explicitly model trend or seasonality; more advanced variants do.

## Driver-based forecasting

Marketing forecasts should use operational drivers rather than arbitrary growth percentages.

Examples:
- Traffic × conversion rate × AOV = ecommerce revenue estimate.
- Leads × qualification rate × win rate × average deal value = simplified sales outcome.
- Starting customers + new customers − churned customers = ending customers.
- MRR movements = starting MRR + new + expansion − contraction − churn.

### Forecast accuracy

Forecasting is not about pretending to know the future. It is about making assumptions visible and updating them when reality changes.

Common error measures include:


**Formula:** `MAE = (1) / (n)Σ |Actual-Forecast|`



**Formula:** `RMSE = √(1) / (n)Σ(Actual-Forecast)^2`



**Formula:** `MAPE = (100) / (n)Σ|(Actual-Forecast) / (Actual)|`


MAPE is undefined when actual values are zero and can behave badly when actuals are very small. Choose an error measure that fits the data and decision.

Use:
- A baseline forecast.
- Downside, base and upside scenarios.
- Holdout periods for validation.
- Forecast-versus-actual reviews.
- Explicit assumptions about seasonality and known events.

### A forecast is a conditional view of the future

A forecast is not a promise. It is an estimate conditional on assumptions about demand, spend, conversion, pricing, capacity, seasonality and external conditions. A useful forecast makes those assumptions visible and shows how the result changes when they change.

A moving average smooths short-term noise by averaging a fixed number of recent periods. It is simple and useful when the series is relatively stable, but it lags when the underlying level changes quickly and can miss seasonal patterns. Exponential smoothing gives more weight to recent observations; the smoothing parameter controls how quickly the model responds. Neither method understands why a campaign launched, why a competitor changed price or why a sales team lost capacity.

Driver-based forecasts connect activity to outcomes. For example: budget → impressions (via CPM) → clicks (via CTR) → leads (via landing-page conversion) → qualified leads → customers → revenue. This is more interpretable than applying a single growth percentage to last month's result. It also makes bottlenecks visible. But every conversion assumption carries uncertainty, and multiplying several uncertain rates can produce a wide range of outcomes.

Build at least three scenarios: a base case using the most defensible assumptions, an upside case and a downside case. Do not label the upside as the “target” and quietly use it as the cash plan. Include constraints such as sales capacity, inventory, onboarding, service delivery and budget limits. Forecast revenue and cash collection separately when payment timing matters.

Measure forecast error with a metric suited to the data. MAE is easy to interpret in the original units. RMSE penalises large misses more heavily. MAPE can become unstable or undefined when actual values are zero or near zero. Track bias as well as error: a forecast that is consistently optimistic can damage budget and hiring decisions even if its average error looks acceptable.


# 20. Incrementality and marketing mix modeling

This is where marketing measurement becomes more demanding.

Attribution asks which touchpoints receive credit under a chosen rule. Incrementality asks what additional outcome happened because marketing activity occurred. Marketing mix modeling (MMM) estimates how different marketing and non-marketing factors relate to outcomes over time, often to support budget planning.

These are related but not interchangeable.

## Attribution vs. incrementality

| Method | Main question | Strength | Limitation |
|---|---|---|---|
| Last-click attribution | Which last recorded touchpoint gets credit? | Simple and operational | Ignores earlier influences and may over-credit bottom-funnel channels |
| Multi-touch attribution | How should credit be distributed across observed touchpoints? | Uses more journey information | Depends on tracking and attribution assumptions |
| Incrementality experiment | What changed because a treatment was applied? | Can estimate causal lift with sound randomisation/design | Requires design, sufficient sample and operational control |
| Marketing mix modeling | How do marketing channels and other factors relate to aggregate outcomes over time? | Holistic and useful for budget planning | Observational assumptions, data requirements and model uncertainty |

## Incrementality

Incrementality is the additional outcome caused by a marketing intervention compared with a credible counterfactual: what would likely have happened without the intervention.


**Formula:** `Incremental Lift = Outcome_Treatment - Outcome_Control`


For a rate, report the absolute difference and relative lift separately.

Example:
- Treatment conversion: 6%.
- Control conversion: 5%.
- Absolute lift: +1 percentage point.
- Relative lift: (6% − 5%) ÷ 5% = 20%.

The causal interpretation depends on valid randomisation or another credible design, no major contamination and consistent measurement.

## Common experiment designs

- **User-level randomised experiment:** randomly assign eligible users to treatment or control.
- **Geo experiment:** assign comparable geographic regions to treatment and control.
- **Holdout:** deliberately withhold a campaign or treatment from a random or matched group.
- **Switchback:** alternate treatment and control across time periods under suitable conditions.
- **Matched-market design:** compare markets selected to be similar, with careful adjustment and assumptions.

Not every business can randomise every channel. In those cases, use a design appropriate to the constraints and be honest about the strength of causal evidence.

## Marketing mix modeling (MMM)

MMM uses aggregated time-series or geo-level data to estimate the relationship between marketing activity, non-marketing factors and a business outcome such as sales.

A model may include:
- Media spend, impressions, reach or frequency.
- Adstock or lagged advertising effects.
- Saturation or diminishing returns.
- Price and promotions.
- Distribution and product availability.
- Seasonality and holidays.
- Economic conditions.
- Competitor or category effects where measurable.

```mermaid
flowchart TD
    A["Collect aggregated data<br/>Outcome • Media • Controls"]:::blue --> B["Prepare and inspect data"]:::teal
    B --> C["Fit model<br/>Trend • Seasonality • Adstock • Saturation"]:::purple
    C --> D["Validate and calibrate"]:::orange
    D --> E["Estimate channel contribution and uncertainty"]:::green
    E --> F["Simulate budget scenarios"]:::blue
    F --> G["Compare recommendations with experiments and business reality"]:::teal
    G --> A
    classDef blue fill:#dbeafe,stroke:#2563eb,color:#172554,stroke-width:2px
    classDef teal fill:#ccfbf1,stroke:#0f766e,color:#134e4a,stroke-width:2px
    classDef purple fill:#ede9fe,stroke:#7c3aed,color:#3b0764,stroke-width:2px
    classDef orange fill:#ffedd5,stroke:#ea580c,color:#7c2d12,stroke-width:2px
    classDef green fill:#dcfce7,stroke:#16a34a,color:#14532d,stroke-width:2px
```

MMM is not magic. If two channels always move together, it may be difficult to separate their effects. If a major promotion is missing from the data, the model may attribute its impact elsewhere. If the historical period is short or the model is poorly specified, the estimates may be unstable.

## Adstock and saturation

- **Adstock:** represents the carryover or lagged effect of advertising after the original exposure.
- **Saturation:** represents diminishing returns as additional spend or exposure produces smaller incremental gains.

A channel may keep generating some response after spend stops, and a channel may reach a point where additional spend produces less incremental value. MMM attempts to represent these patterns, but the estimated shape depends on the data and model assumptions.

## Practical measurement stack

A mature measurement system combines methods rather than expecting one dashboard to answer everything:

1. Platform and web analytics for operational monitoring.
2. CRM and revenue data for customer and commercial outcomes.
3. Experiments for causal questions where feasible.
4. MMM for broader channel and budget planning.
5. Finance reconciliation to align the measurement with actual business results.

Google's Meridian and Meta's Robyn are open-source MMM frameworks. Their documentation is useful for understanding modern modelling workflows, but running a package does not automatically make a model reliable. Data preparation, model validation, calibration and interpretation still require expertise.

### Incrementality asks what would have happened without the marketing

Attribution and incrementality are not competing labels for the same thing. Attribution allocates credit according to a rule—last click, first click, position-based or a platform model. Incrementality estimates the additional outcome caused by an intervention relative to a counterfactual. A channel can receive attributed conversions that would have happened anyway, especially when it reaches people already close to purchase.

The fundamental challenge is that the same person cannot simultaneously be observed both exposed and unexposed under identical conditions. Experiments approximate that counterfactual by randomising eligible units into treatment and control groups. The difference in outcomes estimates the average treatment effect for the tested population, subject to correct assignment, measurement, compliance and spillover assumptions.

Geo experiments randomise or compare geographic areas rather than individuals. They can be useful when exposure cannot be assigned at user level, but require enough comparable geographies and careful handling of regional differences. Holdout tests with CRM audiences can estimate the effect of email or lifecycle interventions, but contamination occurs if control users receive the treatment through another route.

Marketing mix modelling uses aggregated time-series or geo-level data to estimate the relationship between marketing activity and business outcomes while accounting for other drivers. It can help with strategic allocation across channels and longer time horizons, especially where user-level tracking is incomplete. Yet correlated media spend, short histories, changing measurement systems and omitted variables can make channel contributions hard to identify. Adstock represents carryover effects; saturation represents diminishing marginal returns. Both need plausible functional forms and validation.

**Triangulate evidence:** use platform attribution for operational optimisation, experiments for causal calibration where feasible, and MMM for broader allocation questions. Compare results rather than forcing them to agree. Document the estimand, population, time horizon, outcome, assumptions and uncertainty. A model output is evidence to interrogate—not a machine that prints the truth.


# 21. A worked A/B test: landing page conversion

A company tests two landing pages.

| Metric | Version A | Version B |
|---|---:|---:|
| Eligible visitors | 10,000 | 10,000 |
| Conversions | 500 | 560 |
| Conversion rate | 5.0% | 5.6% |

## Step 1: Absolute difference

5.6% − 5.0% = +0.6 percentage points.

## Step 2: Relative lift


**Formula:** `(5.6%-5.0%) / (5.0%)×100=12%`


Version B has a 12% relative lift in the observed conversion rate.

## Step 3: Check design and data quality

Before interpreting significance, check:
- Was assignment random?
- Were visitors eligible under the same rules?
- Did each visitor see only one version?
- Did tracking fire consistently?
- Were bots and internal traffic handled consistently?
- Did the test run across complete business cycles?
- Was the primary metric selected in advance?
- Were multiple variants or metrics tested?

## Step 4: Statistical and commercial interpretation

The observed difference is not enough by itself. Calculate an appropriate interval or test for the difference in proportions, then interpret the uncertainty and practical value. Also ask whether the extra conversions are qualified and whether the page changes refunds, order value, lead quality or downstream retention.

A statistically significant improvement in a low-value proxy can still be a bad business decision.

# 22. Common analytical mistakes marketers should stop making

1. **Reporting a percentage without the denominator.** The number cannot be interpreted properly.
2. **Confusing percentage points with relative percentage change.** This creates misleading lift claims.
3. **Averaging conversion rates without weights.** The combined result can be wrong.
4. **Treating platform attribution as causal proof.** Attribution assigns credit; it does not automatically estimate incrementality.
5. **Treating ROAS as profit.** Revenue is not contribution.
6. **Comparing different cohorts or time windows.** The underlying populations may not be comparable.
7. **Stopping an A/B test when the result looks good.** Repeated peeking can inflate false-positive risk.
8. **Calling a result significant because p is below 0.05, then ignoring effect size.** Statistical significance is not commercial importance.
9. **Assuming p ≥ 0.05 proves no effect.** The test may be underpowered or imprecise.
10. **Using a small sample and making a big claim.** Uncertainty may be substantial.
11. **Treating correlation as causation.** Confounding and reverse causality can explain the pattern.
12. **Using regression as a causal machine.** Model adjustment does not guarantee identification.
13. **Ignoring outliers.** A few extreme values can distort the mean and standard deviation.
14. **Using the mean for heavily skewed data without context.** Median and percentiles may describe the typical customer better.
15. **Using MAPE when actual values can be zero.** The metric breaks or becomes unstable.
16. **Forecasting from a single growth rate forever.** Markets, capacity and retention impose constraints.
17. **Treating a narrow confidence interval as proof of good data.** Bias can remain.
18. **Ignoring multiple comparisons.** Testing many variants and metrics increases the chance of false discoveries.
19. **Changing metric definitions mid-report.** The apparent trend may be a measurement change.
20. **Hiding failed tests.** Selective reporting makes the organisation less intelligent over time.

# 23. Formula reference

| Concept | Formula |
|---|---|
| Percentage | Part ÷ whole × 100 |
| Percentage change | (New − old) ÷ old × 100 |
| Percentage-point change | New rate − old rate |
| Compound growth | Starting value × (1 + growth rate)^periods |
| CAGR | (Ending ÷ starting)^(1/years) − 1 |
| CPM | Spend ÷ impressions × 1,000 |
| CPC | Spend ÷ clicks |
| CTR | Clicks ÷ impressions × 100 |
| CPL | Spend ÷ leads |
| CPA | Spend ÷ defined acquisitions/actions |
| CAC | Included acquisition costs ÷ new customers |
| ROAS | Ad-attributed revenue ÷ ad spend |
| MER | Total revenue ÷ total marketing spend |
| AOV | Order revenue ÷ number of orders |
| Conversion rate | Conversions ÷ eligible opportunities × 100 |
| Retention rate | (Ending customers − new customers) ÷ starting customers × 100 |
| Customer churn | Lost customers ÷ starting customers × 100 |
| Repeat purchase rate | Repeat customers ÷ purchasing customers × 100 |
| Weighted average | Σ(weight × value) ÷ Σ(weights) |
| Mean | Σ(values) ÷ number of values |
| Population variance | Σ(x − μ)² ÷ N |
| Sample variance | Σ(x − x̄)² ÷ (n − 1) |
| Standard deviation | Square root of variance |
| Standard error of a proportion | √[p̂(1 − p̂) ÷ n] |
| Approximate CI | Estimate ± critical value × standard error |
| Power | 1 − β |
| Pearson correlation | Covariance(X,Y) ÷ [SD(X) × SD(Y)] |
| Simple linear regression | ŷ = b₀ + b₁x |
| MAE | Mean absolute forecast error |
| RMSE | Square root of mean squared forecast error |
| MAPE | Mean absolute percentage error |
| Incremental lift | Treatment outcome − control outcome |

# 24. Glossary

| Term | Meaning |
|---|---|
| A/B test | Controlled comparison of two variants |
| Adstock | Carryover or lagged advertising effect |
| Alpha (α) | Chosen Type I error rate in a hypothesis test |
| Attribution | Rule or model assigning credit to touchpoints |
| Bayesian inference | Updating a probability distribution using data and a prior |
| Bias | Systematic error in measurement, sampling or estimation |
| CAGR | Compound annual growth rate |
| Causation | A relationship in which a change in one variable produces a change in another under a causal model |
| Confidence interval | Interval from a procedure with stated long-run coverage |
| Cohort | Group sharing a defined starting event or period |
| Correlation | Statistical association between variables |
| CPA | Cost per acquisition or defined action |
| CPC | Cost per click |
| CPL | Cost per lead |
| CPM | Cost per thousand impressions |
| CTR | Click-through rate |
| Distribution | Model or pattern describing possible values and their probabilities |
| Effect size | Magnitude of an observed or estimated effect |
| Incrementality | Additional outcome caused by an intervention relative to a counterfactual |
| LTV | Lifetime value |
| MAPE | Mean absolute percentage error |
| Mean | Arithmetic average |
| Median | Middle value in sorted data |
| MER | Marketing efficiency ratio |
| MDE | Minimum detectable effect |
| MMM | Marketing mix modeling |
| Mode | Most frequently occurring value or category |
| Null hypothesis | Default statistical model or claim tested against data |
| P-value | Probability, under the null model and assumptions, of data at least as incompatible with the null as observed |
| Power | Probability of rejecting a false null under a specified alternative |
| Prior | Probability distribution representing assumptions before new data |
| Regression | Model of relationships between an outcome and predictors |
| Retention | Share of a starting group that remains under a defined activity condition |
| Sample | Observed subset of a target population |
| Significance level | Pre-specified threshold for a test's Type I error rate |
| Standard deviation | Square root of variance; spread in original units |
| Standard error | Estimated sampling variability of a statistic |
| Statistical significance | Test result meeting a pre-specified statistical decision rule |
| Variance | Average squared deviation from the mean, with population/sample conventions |

# 25. Knowledge checks — with answers

<details>
<summary><strong>1. Conversion rate rises from 4% to 5%. What is the absolute and relative increase?</strong></summary>

The absolute increase is 1 percentage point. The relative increase is (5 − 4) ÷ 4 = 25%.
</details>

<details>
<summary><strong>2. A campaign spends ₹50,000 and generates 250 leads. What is CPL?</strong></summary>

₹50,000 ÷ 250 = ₹200 per lead. This is media CPL if the ₹50,000 includes only media spend.
</details>

<details>
<summary><strong>3. Two campaigns have conversion rates of 10% and 5%. Can you simply average them to get the combined conversion rate?</strong></summary>

Only if their denominators are equal. Otherwise calculate total conversions divided by total eligible opportunities.
</details>

<details>
<summary><strong>4. What does a p-value of 0.03 mean?</strong></summary>

Assuming the null hypothesis and model assumptions are true, the probability of observing data at least as incompatible with the null as the observed data is 3%. It does not mean there is a 97% probability the treatment works.
</details>

<details>
<summary><strong>5. Does a statistically significant result guarantee a commercially valuable result?</strong></summary>

No. Statistical significance does not measure effect size, implementation cost, customer quality or business value. Evaluate the effect and its uncertainty in context.
</details>

<details>
<summary><strong>6. Why can a 95% confidence interval be narrow but misleading?</strong></summary>

A confidence interval can be narrow because the sample is large while the estimate is still biased due to poor sampling, broken tracking or confounding. Precision does not guarantee validity.
</details>

<details>
<summary><strong>7. Why is correlation between ad spend and revenue not enough to prove ad impact?</strong></summary>

Seasonality, promotions, distribution, pricing or underlying demand may affect both. A credible experiment or causal design is needed to estimate incremental impact.
</details>

<details>
<summary><strong>8. What happens to sample size when the minimum detectable effect becomes smaller?</strong></summary>

The required sample generally increases. Detecting a subtle difference is harder than detecting a large one.
</details>

<details>
<summary><strong>9. What is the difference between attribution and incrementality?</strong></summary>

Attribution assigns credit under a measurement rule. Incrementality estimates the additional outcome caused by marketing relative to a counterfactual.
</details>

<details>
<summary><strong>10. What does MMM add to the measurement system?</strong></summary>

MMM uses aggregated historical data and controls to estimate how marketing channels and other factors relate to business outcomes. It can support strategic budget planning, but its estimates depend on data, model assumptions and validation.
</details>

# 26. Sources and further reading

These references are selected to support the mathematical and statistical foundations as well as modern marketing measurement. Official statistical bodies, academic institutions and primary technical documentation should take precedence over vendor blog posts when interpreting methods.

1. **NIST/SEMATECH e-Handbook of Statistical Methods.** A detailed reference covering exploratory data analysis, distributions, process modelling, comparisons and statistical methods.  
   https://www.itl.nist.gov/div898/handbook/

2. **NIST — Engineering Statistics Handbook overview.** Background and scope of the NIST statistical handbook.  
   https://www.nist.gov/programs-projects/nistsematech-engineering-statistics-handbook

3. **Penn State — STAT 200: Hypothesis Testing, Part 1.** Hypotheses, test statistics and p-values.  
   https://online.stat.psu.edu/stat200/Lesson05

4. **Penn State — STAT 200: Hypothesis Testing, Part 2.** Type I and Type II errors, power and sample size concepts.  
   https://online.stat.psu.edu/stat200/Lesson06

5. **Penn State — Basic Statistical Concepts.** Confidence intervals, hypothesis testing, proportions and power analysis.  
   https://online.stat.psu.edu/statprogram/reviews/statistical-concepts

6. **American Statistical Association — Statement on Statistical Significance and P-Values.** Essential guidance on what p-values do and do not mean.  
   https://www.amstat.org/asa/files/pdfs/p-valuestatement.pdf

7. **Wasserstein and Lazar — The ASA Statement on p-Values: Context, Process, and Purpose.** The original peer-reviewed statement and discussion.  
   https://doi.org/10.1080/00031305.2016.1154108

8. **Google Ads Help — Use data to optimise Search campaigns.** Platform definitions and use of conversion rate, cost per conversion, CPC and ROAS.  
   https://support.google.com/google-ads/answer/9451527

9. **Google Analytics — Analytics Help.** Definitions and implementation guidance for events, conversions and reporting.  
   https://support.google.com/analytics/

10. **Google Meridian — Open-source Marketing Mix Modeling.** Technical documentation for MMM, data requirements, modelling, calibration and budget optimisation.  
    https://developers.google.com/meridian

11. **Google Meridian — ROI priors and calibration.** Guidance on combining domain knowledge and experimental evidence when specifying model priors.  
    https://developers.google.com/meridian/docs/advanced-modeling/roi-priors-and-calibration

12. **Google Meridian GeoX.** Open-source geo-experimentation methods for measuring incrementality and calibrating MMM.  
    https://developers.google.com/meridian/geox

13. **Meta Robyn — Marketing Mix Modeling.** Open-source MMM framework and technical documentation.  
    https://facebookexperimental.github.io/Robyn/

14. **Meta Robyn — Analyst's Guide to MMM.** Introduction to MMM, model inputs, incremental impact and budget allocation.  
    https://facebookexperimental.github.io/Robyn/docs/analysts-guide-to-MMM/

15. **Google — A/B testing and experimentation resources.** Practical guidance on experimentation and decision-making.  
    https://developers.google.com/optimization

16. **OpenIntro Statistics.** Free, accessible statistics textbook covering probability, inference, regression and experimental design.  
    https://www.openintro.org/book/os/

17. **Causal Inference: The Mixtape — Scott Cunningham.** Accessible introduction to causal inference and research design.  
    https://mixtape.scunning.com/

18. **The Effect — Nick Huntington-Klein.** Open textbook on causal inference, identification and applied research.  
    https://theeffectbook.net/

19. **Evan Miller — A/B Testing Sample Size Calculator.** Practical calculator and explanation for conversion experiments; validate its assumptions for the chosen test.  
    https://www.evanmiller.org/ab-testing/sample-size.html

20. **Statsig — Experimentation and statistical testing resources.** Practical material on experimentation, power, sample sizing and analysis.  
    https://www.statsig.com/

## Source and interpretation notes

- Metric definitions can vary by platform and organisation. Document the exact event, numerator, denominator, attribution window, currency and reporting period.
- Statistical methods depend on assumptions. A formula is not a substitute for checking sampling, independence, measurement and study design.
- A p-value does not measure the probability that a hypothesis is true or the commercial importance of an effect. See the ASA statement.
- Confidence intervals and credible intervals are different concepts. Do not use the terms interchangeably.
- Regression and correlation alone do not establish causation.
- Sample-size calculations require a defined outcome, baseline, effect size, significance level, power and design. Clustered or repeated observations may require different methods.
- MMM is an observational modelling approach. Experiments can provide valuable calibration evidence, but experiments also have design limitations.
- This document is educational. It is not a substitute for a statistician's review of high-stakes experiments, financial forecasts or causal claims.

---

## The operating principle

A number is not an insight just because it has a decimal point.

Know what was counted. Know what was divided by what. Know how uncertain the estimate is. Know which assumptions make the calculation valid. And before claiming marketing caused a result, ask what would have happened without the marketing.

That is how you move from reporting numbers to doing marketing science.
