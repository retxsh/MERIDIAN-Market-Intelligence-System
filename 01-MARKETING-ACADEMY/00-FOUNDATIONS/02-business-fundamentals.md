# 02. Business Fundamentals for Marketers

## Why marketers need to understand the business

Marketing does not happen in a separate universe where the only things that matter are impressions, clicks, leads and engagement.

A company has customers, products, costs, revenue, cash constraints, competitors, investors and a reason to exist. Marketing operates inside that system. Its job is not simply to make people notice a brand. It helps the business find demand, turn demand into customers, create conditions for repeat purchases and communicate value in a way that supports sustainable growth.

If a campaign generates 10,000 leads but the sales team cannot convert them, the business has not automatically grown. If revenue doubles while gross margin collapses, the business may be getting weaker while the dashboard looks better. If a subscription company acquires customers cheaply but loses them after two months, its acquisition machine is filling a leaking bucket.

That is why a marketer needs to understand the economics underneath the campaign.

You do not need to become an accountant, investment banker or CFO. You do need to know what the numbers mean, how they connect and which business questions they help answer. You should be able to look at a campaign and ask:

- Does this attract the right customer, or just a cheap lead?
- Does the customer generate enough contribution to justify the acquisition cost?
- How long does it take to recover the money spent to acquire that customer?
- Does the offer fit the way the company makes money?
- Is the business constrained by demand, conversion, delivery capacity, retention, margin or cash?
- If marketing spends another ₹10 lakh, what should the business reasonably expect to get back, and over what period?

The point is not to turn every marketer into a spreadsheet addict. The point is to stop making expensive decisions with half the picture.

## How to use this document

This is one complete master document for the discipline. It is designed to be read as a connected system, not as 20 disconnected definitions.

- **Read the explanations** to understand the business logic.
- **Use the tables** to compare models, terms and decisions.
- **Follow the diagrams** to see how one business variable affects another.
- **Open the collapsible sections** for deeper notes, worked examples and knowledge checks.
- **Use the formula reference** when reviewing campaigns, forecasts or business performance.

All numerical examples are illustrative unless explicitly identified as sourced data. They are not industry benchmarks or promises of performance. Currency examples use Indian rupees (₹) where practical.

### Visual legend

| Signal | Meaning |
|---|---|
| 🟦 Blue | Business model, strategy and market |
| 🟩 Green | Revenue, value creation and healthy economics |
| 🟨 Yellow | Assumption, sensitivity or decision point |
| 🟥 Red | Risk, leakage, negative contribution or cash pressure |
| 🟪 Purple | Marketing, sales and growth connection |

---

# 1. Business models and the Business Model Canvas

A business model explains how a company works as an economic system. It describes who it serves, what problem it solves, how it delivers the solution, how it gets paid and what it costs to make the whole thing work.

A product is not a business model. An app is not a business model. A website is not a business model. Even a product people love is not automatically a viable business. The business model is the logic connecting customer value to a repeatable way of delivering that value and capturing enough of it to sustain the company.

Imagine three companies selling coffee:

1. A neighbourhood café sells individual drinks to walk-in customers.
2. A roaster sells monthly coffee subscriptions directly to households.
3. A supplier sells beans, equipment and training to restaurants.

They operate in the same broad category, but their customers, channels, costs, purchase frequency, cash cycles and revenue logic are different. Marketing cannot use the same assumptions for all three.

## The Business Model Canvas

The Business Model Canvas (BMC), developed by Alexander Osterwalder and Yves Pigneur, gives teams a one-page view of nine connected building blocks.

| Building block | The question it answers | Example for a subscription analytics product |
|---|---|---|
| Customer segments | Who are we serving? | Growth teams at mid-sized SaaS companies |
| Value propositions | What problem do we solve, and why does it matter? | Faster, clearer campaign and revenue analysis |
| Channels | How do customers discover, evaluate, buy and receive the product? | Website, content, partners, sales team |
| Customer relationships | What kind of relationship is required? | Self-serve onboarding plus customer success |
| Revenue streams | How does money come in? | Monthly or annual subscription |
| Key resources | What assets are essential? | Software, data infrastructure, product and engineering talent |
| Key activities | What must we do well? | Build, maintain, sell, onboard and support |
| Key partnerships | Who helps the model work? | Cloud providers, integration partners, agencies |
| Cost structure | What are the major costs? | Engineering, cloud usage, sales, marketing and support |

The canvas is useful because it forces the team to connect the customer-facing promise to the operational and financial reality behind it. A company cannot promise unlimited usage, white-glove support and low prices without understanding what those promises cost.

```mermaid
flowchart TB
    C["CUSTOMERS<br/>Segments • Relationships • Channels"]:::blue
    V["VALUE PROPOSITION<br/>The problem solved and outcome created"]:::purple
    O["OPERATING SYSTEM<br/>Activities • Resources • Partners"]:::teal
    F["FINANCIAL MODEL<br/>Revenue streams • Cost structure"]:::green
    C --> V
    V --> O
    O --> F
    F -. "Economics constrain the promise" .-> V
    F -. "Customer feedback changes the model" .-> C
    classDef blue fill:#dbeafe,stroke:#2563eb,color:#172554,stroke-width:2px
    classDef purple fill:#ede9fe,stroke:#7c3aed,color:#3b0764,stroke-width:2px
    classDef teal fill:#ccfbf1,stroke:#0f766e,color:#134e4a,stroke-width:2px
    classDef green fill:#dcfce7,stroke:#16a34a,color:#14532d,stroke-width:2px
```

### How marketers should use the canvas

Marketing should not fill in the canvas alone and treat it as a branding exercise. It should use the canvas to understand the commercial system.

- **Customer segments:** Which segment has the strongest need, budget and ability to buy?
- **Value proposition:** What outcome should the message make tangible?
- **Channels:** Where can the company reach buyers economically and credibly?
- **Customer relationships:** Does the business need education, onboarding, community, sales support or ongoing success management?
- **Revenue streams:** What behaviour creates revenue—purchase, subscription, usage, renewal, transaction or expansion?
- **Cost structure:** Which costs increase with every customer, order, transaction or unit of usage?

A canvas is a set of hypotheses, not proof that the model works. Mark assumptions clearly. Replace guesses with evidence from customer interviews, sales data, usage, retention and financial results.

<details>
<summary><strong>Deeper note: Business Model Canvas vs. Lean Canvas</strong></summary>

The Business Model Canvas is useful for understanding the whole operating and economic model. The Lean Canvas adapts the idea for early-stage ventures and places more emphasis on the problem, solution, key metrics and unfair advantage. Neither one proves demand. They are thinking tools that help a team expose assumptions before spending heavily.

Use the BMC when you need to map partners, resources, channels, relationships and costs. Use a Lean Canvas when the central uncertainty is whether a problem, customer segment and solution are worth pursuing. It is perfectly reasonable to use both at different stages.
</details>

# 2. Value creation, delivery and capture

A business needs to do three things:

1. **Create value:** solve a problem, satisfy a need or produce an outcome customers care about.
2. **Deliver value:** make that outcome accessible and reliable through a product, service, channel and customer experience.
3. **Capture value:** receive enough economic return—usually revenue and ultimately profit—to keep operating and investing.

These are connected, but they are not the same.

A free navigation app may create value by helping people find routes, deliver it through a mobile app and capture value through advertising, subscriptions or business partnerships. A premium consulting firm may create value through expertise, deliver it through senior people and capture value through project fees or retainers.

A company can fail at any of the three:

- It creates something useful but customers cannot find it.
- It attracts customers but the product does not deliver the promised result.
- It delivers real value but prices too low or carries too much delivery cost to capture enough of that value.

```mermaid
flowchart LR
    A["CREATE VALUE<br/>Solve a meaningful problem"]:::blue --> B["DELIVER VALUE<br/>Make the outcome accessible"]:::teal
    B --> C["CAPTURE VALUE<br/>Earn revenue and margin"]:::green
    C --> D["REINVEST<br/>Improve product, service and reach"]:::purple
    D --> A
    classDef blue fill:#dbeafe,stroke:#2563eb,color:#172554,stroke-width:2px
    classDef teal fill:#ccfbf1,stroke:#0f766e,color:#134e4a,stroke-width:2px
    classDef green fill:#dcfce7,stroke:#16a34a,color:#14532d,stroke-width:2px
    classDef purple fill:#ede9fe,stroke:#7c3aed,color:#3b0764,stroke-width:2px
```

### What this means for marketing

Marketing participates in all three stages:

- It helps identify customer problems and unmet demand.
- It translates product capability into a clear value proposition.
- It creates awareness and demand through channels.
- It reduces uncertainty through proof, education, demonstrations and customer stories.
- It helps customers understand how to get value after purchase.
- It communicates the reason to renew, upgrade, refer or buy again.

Marketing does not create value by writing a clever headline about a product that does not work. It can amplify a real advantage; it cannot sustainably manufacture one.

# 3. Revenue models

A revenue model describes how a business earns money. It answers what the customer pays for, who pays, when payment happens and how the amount is calculated.

Do not confuse a revenue model with a pricing tactic. “₹999 per month” is a price. “Subscription revenue” is the model. “₹999 per month for up to five users, with usage-based charges beyond the limit” combines a recurring model with a pricing structure.

| Revenue model | How money is earned | Common examples | Marketing implication |
|---|---|---|---|
| One-time sale | Customer pays once per purchase | Furniture, books, devices | Repeat purchase, referrals and new-customer acquisition matter |
| Subscription | Customer pays at regular intervals | SaaS, memberships, streaming | Retention, activation, renewal and expansion matter |
| Usage-based | Customer pays for consumption | API calls, cloud storage, messaging | Drive valuable usage while controlling variable cost |
| Transaction fee | Business takes a fee per transaction | Payments, ticketing | Grow transaction volume and successful completion |
| Commission | Business receives a percentage or fixed amount from a sale | Brokers, marketplaces | Balance buyer and seller acquisition |
| Advertising | Advertisers pay for access to an audience | Media platforms, search and social networks | Audience quality, attention and advertiser outcomes matter |
| Licensing | Customer pays for rights to use IP or technology | Software licences, patents, media | Demonstrate utility, rights and renewal value |
| Freemium | Basic access is free; some users pay for more | Collaboration tools, apps | Free-to-paid conversion and serving cost are critical |
| Services / retainers | Customer pays for expertise or ongoing work | Agencies, consulting | Trust, reputation, pipeline and delivery capacity matter |
| Affiliate / referral | Business earns for qualified referrals or sales | Publisher partnerships | Intent, trust and partner economics matter |
| Data / insights | Customer pays for permitted data products or analysis | Research and intelligence services | Data quality, legality, trust and differentiated insight matter |
| Hybrid | Multiple models operate together | SaaS plus onboarding, usage and services | Explain the full value and avoid confusing billing |

A business may have several revenue streams. A software company might earn subscription revenue, implementation fees, usage charges and enterprise support fees. That can improve monetisation, but it can also make the model harder to explain and operate.

**Marketing question:** Does the revenue model reward the behaviour the campaign is trying to create? If the company earns money from retained usage, optimising only for free sign-ups is a weak strategy.

# 4. Revenue, profit and cash flow

These three words are often thrown around as if they mean the same thing. They do not.

- **Revenue** is the income earned from selling goods or services before deducting expenses.
- **Profit** is what remains after relevant expenses are deducted under the applicable accounting rules.
- **Cash flow** is the actual movement of cash into and out of the business over a period.

A company can report revenue and profit while still struggling to pay its bills because customers have not paid yet, inventory has absorbed cash or debt repayments are due. A company can also have positive cash flow in a month because it raised funding or borrowed money, even though its operations are losing money.

### A simple example

A company sells 100 annual software subscriptions for ₹12,000 each.

| Item | Amount |
|---|---:|
| Sales value / bookings in this illustration | ₹12,00,000 |
| Revenue recognised in the month, assuming service is delivered evenly over 12 months | ₹1,00,000 |
| Cash collected upfront, assuming all customers paid annually | ₹12,00,000 |
| Monthly delivery and operating expenses | Depends on the cost structure |

The company may collect ₹12 lakh in cash upfront, but it generally should not treat the entire annual subscription as revenue earned in one month if the service is delivered over the year. Revenue recognition depends on the applicable accounting framework and contract terms.

The distinction matters to marketers because campaign dashboards often mix leads, bookings, orders, billings, collections and recognised revenue. These are different stages.

```mermaid
flowchart TD
    A["Customer places an order"]:::blue --> B["Booking / order value"]
    B --> C["Invoice or payment request"]
    C --> D["Cash collected"]:::green
    B --> E["Product or service delivered"]
    E --> F["Revenue recognised"]:::teal
    F --> G["Expenses recognised"]
    G --> H["Profit or loss"]:::purple
    classDef blue fill:#dbeafe,stroke:#2563eb,color:#172554,stroke-width:2px
    classDef green fill:#dcfce7,stroke:#16a34a,color:#14532d,stroke-width:2px
    classDef teal fill:#ccfbf1,stroke:#0f766e,color:#134e4a,stroke-width:2px
    classDef purple fill:#ede9fe,stroke:#7c3aed,color:#3b0764,stroke-width:2px
```

### The marketer's version of the question

When someone says “the campaign generated ₹20 lakh,” ask:

- Is that pipeline, bookings, invoiced revenue, collected cash or recognised revenue?
- Is it gross merchandise value (GMV) or the platform's net revenue?
- Does the number include taxes, refunds, cancellations or discounts?
- Is it attributed revenue or incremental revenue?
- What period does it cover?
- What costs must be deducted to understand contribution and profit?

Without those answers, the number is a headline, not a useful business result.

# 5. Fixed and variable costs

A cost's behaviour matters because it changes how the business scales.

**Fixed costs** do not change directly with the number of units sold within a relevant range and time period. Rent, core salaries, insurance and some software contracts may behave as fixed costs.

**Variable costs** move with production, delivery or sales volume. Packaging, payment processing, shipping, transaction fees, usage-based cloud costs and sales commissions may be variable.

Some costs are mixed or step-fixed. A cloud bill may have a fixed base plus usage charges. A company may need another support agent once customer volume crosses a threshold. A salesperson's salary may be fixed while commission varies with sales.

| Cost type | Example | What happens as volume grows? |
|---|---|---|
| Fixed | Office rent | Usually unchanged until space or contract changes |
| Variable | Packaging per order | Increases with orders |
| Mixed | Cloud infrastructure | Base fee plus consumption |
| Step-fixed | Support team capacity | Jumps when another person or shift is needed |
| Direct | Materials used in a product | Can be traced to a product or service |
| Indirect | General administration | Supports the business but is not easily assigned to one unit |

Fixed does not mean permanent, and variable does not mean bad. The classification depends on the period, operating range and business model. A software licence may be fixed for a year and variable when the contract renews based on seats.

### Why marketers should care

A campaign that increases orders can increase shipping, payment fees, returns, support tickets and fulfilment costs. If the marketer only sees revenue, the campaign may look more successful than it really is.

Before scaling, understand the marginal cost of serving the next customer—not just the average cost of serving the customers already on the books.

# 6. Gross margin and contribution margin

**Gross profit** is revenue minus cost of goods sold (COGS) or the relevant direct cost of delivering the product or service. **Gross margin** expresses that gross profit as a percentage of revenue.

\[
\text{Gross Profit} = \text{Revenue} - \text{COGS}
\]

\[
\text{Gross Margin \%} = \frac{\text{Revenue} - \text{COGS}}{\text{Revenue}} \times 100
\]

If a product sells for ₹2,000 and its direct cost is ₹800:

- Gross profit = ₹1,200
- Gross margin = 60%

**Contribution margin** asks how much revenue remains after variable costs associated with a sale or unit are deducted. That contribution helps cover fixed costs and then profit.

\[
\text{Contribution per Unit} = \text{Selling Price} - \text{Variable Cost per Unit}
\]

\[
\text{Contribution Margin \%} = \frac{\text{Revenue} - \text{Variable Costs}}{\text{Revenue}} \times 100
\]

Gross margin and contribution margin are related, but they are not interchangeable. The treatment of costs varies by company and accounting policy. A management contribution analysis may deduct variable selling and fulfilment costs that do not sit inside reported COGS.

### Worked example

A D2C brand sells a product for ₹1,500.

| Per-order economics | Amount |
|---|---:|
| Selling price (excluding applicable taxes) | ₹1,500 |
| Product and manufacturing cost | ₹500 |
| Gross profit | ₹1,000 |
| Gross margin | 66.7% |
| Shipping and packaging | ₹100 |
| Payment fee | ₹30 |
| Variable fulfilment / handling | ₹40 |
| Contribution before marketing | ₹830 |
| Contribution margin before marketing | 55.3% |

If paid acquisition costs ₹500 per order, contribution after acquisition is ₹330. If the campaign cost is ₹900 per order, the first order loses ₹70 before fixed overhead. That does not automatically mean the campaign is bad—repeat purchases may change the economics—but the business must prove that future contribution exists and is retained.

<details>
<summary><strong>Deeper note: Why a high gross margin can still hide a weak business</strong></summary>

A company can have a 90% gross margin and still lose money because sales and marketing, research and development, general administration, interest and other operating expenses are high. A marketplace can report a high take rate on its net revenue while carrying substantial trust, support, fraud and incentive costs. A retailer can show healthy product margin but lose it through discounts, returns and delivery.

Gross margin tells you something important about the product or service economics. It does not tell you the whole story.
</details>

# 7. Unit economics

Unit economics is the financial performance of one defined unit of business. The unit might be one order, one customer, one subscription, one transaction, one delivery, one seat or one project.

The first job is to define the unit. If the business sells subscriptions, “one unit” might be one customer account per month. If it sells products, it might be one order. If it operates a marketplace, it might be one completed transaction.

Then calculate the revenue and costs associated with that unit.

### Example: one ecommerce order

| Item | Amount |
|---|---:|
| Average order value (AOV) | ₹2,000 |
| Product cost | ₹700 |
| Shipping and packaging | ₹120 |
| Payment fees | ₹40 |
| Returns / damage allowance | ₹60 |
| Contribution before acquisition | ₹1,080 |
| First-order CAC allocated to the order | ₹650 |
| Contribution after acquisition | ₹430 |

This example assumes the order-level costs are genuinely variable and the CAC allocation is measured consistently. It excludes fixed overhead, tax treatment and financing costs.

### Why unit economics matter to marketing

Marketing changes the number and mix of units acquired. If each additional unit loses money and there is no credible path to recovery through repeat purchases, expansion or lower costs, buying more volume makes the problem bigger.

On the other hand, a first transaction may be deliberately unprofitable if customers reliably repeat, expand or refer others. The business needs cohort evidence, not a hopeful story about lifetime value.

A useful unit economics review asks:

1. What is the unit?
2. What revenue does that unit generate?
3. Which costs are directly attributable to it?
4. What contribution remains before acquisition?
5. What acquisition cost is required?
6. Does repeat behaviour improve the economics?
7. How quickly does cash come back?
8. What happens when discounts, refunds, churn and support costs are included?

# 8. CAC, LTV and CAC payback

## Customer Acquisition Cost (CAC)

CAC estimates how much a business spends to acquire a new customer.

A basic blended formula is:

\[
\text{CAC} = \frac{\text{Acquisition Spend}}{\text{New Customers Acquired}}
\]

Suppose a company spends ₹6,00,000 across marketing and sales acquisition activity in a month and acquires 120 new customers:

\[
\text{CAC} = ₹6,00,000 \div 120 = ₹5,000
\]

The hard part is deciding what belongs in acquisition spend. Depending on the purpose of the calculation, it may include advertising, agency fees, marketing salaries, sales salaries, commissions, tools, events and allocated overhead. State the scope. A paid-media-only CAC is not the same as fully loaded CAC.

Also define the customer count. Do not divide by leads, opportunities, sign-ups or total customers. Use new customers acquired during the same measurement window, with a consistent attribution and timing method.

## Customer Lifetime Value (LTV or CLV)

LTV estimates the economic value a customer generates over the relationship. There are multiple methods, and a simple formula can hide substantial assumptions.

A simplified subscription model:

\[
\text{LTV} \approx \frac{\text{ARPA} \times \text{Gross Margin}}{\text{Customer Churn Rate}}
\]

Where:
- ARPA = average revenue per account per period.
- Gross margin = the share of revenue remaining after cost of service.
- Churn rate = customer churn per the same period.

Example: ARPA is ₹5,000 per month, gross margin is 80%, and monthly customer churn is 4%.

\[
\text{LTV} \approx \frac{₹5,000 \times 0.80}{0.04} = ₹1,00,000
\]

This is a simplified steady-state estimate. It assumes churn is stable and the customer relationship behaves in a way that makes the formula appropriate. It does not automatically account for expansion, discounting, cohort differences, variable retention, onboarding costs or the time value of money.

For a transactional business, estimate LTV using expected purchase frequency, average order contribution and relationship duration—not subscription churn by force.

## CAC payback period

CAC payback estimates how long it takes to recover the acquisition cost from the gross profit or contribution generated by a customer.

For a subscription business, a simplified formula is:

\[
\text{CAC Payback (months)} =
\frac{\text{CAC}}{\text{Monthly Revenue per Customer} \times \text{Gross Margin}}
\]

If CAC is ₹30,000, monthly revenue per customer is ₹10,000 and gross margin is 75%:

\[
\text{Payback} = \frac{₹30,000}{₹10,000 \times 0.75} = 4 \text{ months}
\]

A four-month payback means the customer has generated ₹30,000 of gross profit over four months under the assumptions above. It does not mean the company is profitable overall; fixed costs and other expenses still exist.

### CAC, LTV and payback: how they connect

```mermaid
flowchart TD
    A["Spend on marketing and sales"]:::purple --> B["Acquire a new customer"]
    B --> C["CAC: cost to acquire"]:::blue
    B --> D["Customer generates revenue over time"]
    D --> E["Gross profit / contribution"]:::green
    E --> F["Recover CAC"]:::teal
    F --> G["Further contribution can support overhead and profit"]:::green
    D --> H["Churn, refunds or low usage reduce value"]:::red
    classDef purple fill:#ede9fe,stroke:#7c3aed,color:#3b0764,stroke-width:2px
    classDef blue fill:#dbeafe,stroke:#2563eb,color:#172554,stroke-width:2px
    classDef green fill:#dcfce7,stroke:#16a34a,color:#14532d,stroke-width:2px
    classDef teal fill:#ccfbf1,stroke:#0f766e,color:#134e4a,stroke-width:2px
    classDef red fill:#fee2e2,stroke:#dc2626,color:#7f1d1d,stroke-width:2px
```

<details>
<summary><strong>Deeper note: CAC is not one universal number</strong></summary>

Teams use several CAC views:

- **Paid-media CAC:** media spend divided by customers attributed to paid media.
- **Channel CAC:** channel-specific acquisition cost using a declared cost scope.
- **Blended CAC:** total included acquisition spend divided by all new customers.
- **Fully loaded CAC:** includes broader sales and marketing costs, often including people and tooling.
- **New-logo CAC:** cost to acquire new customer accounts, excluding expansion revenue.

These metrics answer different questions. Never compare two CAC figures unless their numerator, denominator, period, attribution and customer definition match.
</details>

# 9. LTV:CAC and acquisition profitability

The LTV:CAC ratio compares estimated customer lifetime value with acquisition cost.

\[
\text{LTV:CAC} = \frac{\text{Customer Lifetime Value}}{\text{CAC}}
\]

If LTV is ₹1,00,000 and CAC is ₹20,000, the ratio is 5:1.

That is not a magic score. A high ratio can be produced by an inflated LTV estimate, undercounted acquisition costs or a customer base that has not lived long enough to reveal churn. A low ratio may reflect a young business investing ahead of retention, or it may reveal a structurally weak acquisition model.

Read the ratio alongside:
- CAC payback.
- Gross margin and contribution margin.
- Retention and churn by acquisition cohort.
- Expansion revenue and contraction.
- Cash runway and working capital.
- Channel concentration and incrementality.
- Customer segment and contract size.

### The acquisition decision

| Situation | What it may mean | What to investigate |
|---|---|---|
| Strong LTV:CAC, short payback | Potentially attractive acquisition economics | Validate retention, cost scope and scale limits |
| Strong LTV:CAC, very long payback | Value may arrive too slowly | Cash needs, churn risk and financing |
| Weak LTV:CAC, short payback | Customer value may be low but cash returns quickly | Expansion, repeat purchase and fixed-cost coverage |
| Weak LTV:CAC, long payback | Serious acquisition risk | Offer, segment, pricing, channel, conversion and retention |
| Good blended ratio, one channel is poor | Aggregate hides channel-level waste | Cohort and channel contribution |

**Do not scale because a ratio looks good in a slide. Scale when the underlying customer cohorts demonstrate that the economics survive real delivery costs and real retention behaviour.**

# 10. Break-even analysis

Break-even is the point at which total revenue equals total costs. At that point, the business is not making an operating profit or loss under the model being analysed.

For a single product with a constant price and variable cost:

\[
\text{Break-even Units} =
\frac{\text{Fixed Costs}}{\text{Selling Price per Unit} - \text{Variable Cost per Unit}}
\]

The denominator is contribution per unit.

### Worked example

A company has monthly fixed costs of ₹3,00,000. It sells a product for ₹1,500 and has variable costs of ₹900 per unit.

- Contribution per unit = ₹1,500 − ₹900 = ₹600.
- Break-even units = ₹3,00,000 ÷ ₹600 = 500 units.
- Break-even revenue = 500 × ₹1,500 = ₹7,50,000.

The business needs to sell 500 units per month to cover the fixed and variable costs included in this simplified model.

```mermaid
xychart-beta
    title "Break-even example: revenue and total cost"
    x-axis "Units sold" [0, 250, 500, 750, 1000]
    y-axis "₹ (thousands)" 0 --> 1500
    line [0, 375, 750, 1125, 1500]
    line [300, 525, 750, 975, 1200]
```

The first line represents revenue; the second represents total cost. They intersect at 500 units and ₹7.5 lakh. This chart uses the assumptions in the worked example above.

### What changes break-even?

- Higher fixed costs push break-even volume up.
- Higher variable cost reduces contribution and pushes break-even volume up.
- Higher price can reduce break-even volume, but only if demand and conversion do not fall enough to offset it.
- Discounts reduce realised price and contribution.
- Product mix changes the weighted average contribution.
- Returns, commissions and delivery costs can change the variable cost per unit.

### Multi-product break-even

If a business sells several products with different contribution margins, use a weighted average contribution margin based on the expected sales mix. If the mix changes, the break-even point changes too. Do not apply a single-product formula to a complex product portfolio without stating the assumptions.

# 11. Recurring and transactional revenue

**Recurring revenue** comes from an ongoing customer relationship, commonly through subscriptions, retainers, memberships or contracted usage. It can improve revenue visibility, but only if customers continue to receive value and renew.

**Transactional revenue** comes from individual purchases or transactions. It can be highly profitable, but revenue may be less predictable and the business may need to reacquire customers more frequently.

| Dimension | Recurring revenue | Transactional revenue |
|---|---|---|
| Payment pattern | Repeated over a defined period | Per purchase or transaction |
| Planning visibility | Often higher with stable renewals | Depends on purchase frequency and demand |
| Key marketing focus | Activation, retention, renewal, expansion | Acquisition, conversion, repeat purchase |
| Main risk | Churn and contraction | Volatile demand and repeat-purchase gaps |
| Common metrics | MRR, ARR, churn, NRR, GRR | Orders, AOV, purchase frequency, repeat rate |
| Cash timing | Monthly, annual or usage-based | At or around each transaction |

A recurring model is not automatically better. A subscription product that customers do not need after the first month will churn. A transactional product with strong repeat behaviour and healthy margins can be an excellent business.

## Common recurring revenue terms

- **MRR:** Monthly recurring revenue, generally the normalised recurring subscription value for a month.
- **ARR:** Annual recurring revenue, generally MRR multiplied by 12 for a stable monthly subscription base. ARR is not the same as cash collected or recognised revenue.
- **GRR:** Gross revenue retention; measures retained recurring revenue excluding expansion.
- **NRR:** Net revenue retention; includes expansion and subtracts churn and contraction from the starting customer cohort.
- **Logo churn:** Share of customer accounts lost over a period.
- **Revenue churn:** Share of recurring revenue lost over a period.
- **Expansion revenue:** Additional revenue from existing customers through upgrades, seats, usage or add-ons.

# 12. SaaS, marketplace, subscription and ecommerce economics

Different business models have different economic engines. The metrics that matter most depend on what the company sells, who pays and what costs increase as the business grows.

## SaaS economics

A SaaS company sells access to software, usually through recurring or usage-based pricing.

Important metrics include:
- MRR and ARR.
- New customer acquisition.
- Gross margin.
- CAC and CAC payback.
- Logo churn and revenue churn.
- GRR and NRR.
- Expansion revenue.
- Activation and product adoption.
- Support and infrastructure cost per account.

A SaaS business can have low marginal delivery cost, but “software scales for free” is nonsense. Cloud usage, support, implementation, security, compliance, customer success and product development still cost money.

## Marketplace economics

A marketplace connects two or more sides—often buyers and sellers—and facilitates discovery or transactions.

Important concepts:
- **GMV (Gross Merchandise Value):** total value of transactions facilitated through the marketplace, under the company's definition.
- **Take rate:** marketplace revenue divided by GMV.
- **Net revenue:** the amount the marketplace recognises as its own revenue, subject to its accounting treatment.
- **Liquidity:** the probability that a participant finds a suitable match or completes a transaction.
- **Repeat rate:** how often participants return and transact.
- **Contribution per transaction:** revenue less variable costs such as payment processing, incentives, refunds, support and fulfilment subsidies.

A marketplace can report ₹10 crore in GMV while recognising only a fraction of that as revenue. GMV is not the marketplace's revenue and certainly not its profit.

## Subscription economics

Subscriptions require customers to keep seeing enough value to justify another payment. The first sale is only the start of the relationship.

Marketing must help customers understand the promise, reach the first value moment, build habits and see reasons to renew. If the product has a long onboarding period, marketing promises and product experience must match. Otherwise the business acquires customers who never activate.

## Ecommerce economics

Ecommerce economics often revolve around:
- AOV.
- Gross margin.
- Contribution margin per order.
- CAC per new customer.
- Repeat purchase rate.
- Purchase frequency.
- Return and refund rate.
- Shipping and fulfilment cost.
- Discount rate.
- Inventory turns and working capital.

A high AOV can still be bad if the order is heavily discounted, expensive to ship or frequently returned. Revenue per order is not the same as contribution per order.

| Model | Economic engine | Marketing's central job | Common trap |
|---|---|---|---|
| SaaS | Recurring account revenue and expansion | Acquire, activate, retain and expand accounts | Celebrating sign-ups while ignoring churn |
| Marketplace | Completed transactions and take rate | Build trust and liquidity on both sides | Treating GMV as revenue |
| Subscription | Renewal and ongoing customer value | Make value repeatable and visible | Assuming recurring billing means recurring value |
| Ecommerce | Profitable orders and repeat purchase | Acquire profitable customers and grow basket/frequency | Scaling gross sales while contribution collapses |

# 13. Product-market fit

Product-market fit (PMF) means a product satisfies a meaningful market need strongly enough that customers adopt it, use it, pay for it or otherwise demonstrate sustained demand. The exact definition varies across practitioners, but the underlying idea is straightforward: the product is solving a problem that matters to a real group of people.

PMF is not the same as:
- A large waitlist.
- A viral launch.
- A founder's belief that the product is brilliant.
- A high number of downloads.
- A few enthusiastic testimonials.
- A temporary spike caused by discounts or paid incentives.

Look for evidence across multiple dimensions:

| Evidence | What to examine |
|---|---|
| Demand | Qualified inbound interest, conversion and willingness to pay |
| Activation | Whether new customers reach the product's core value |
| Engagement | Whether customers use the product in meaningful ways |
| Retention | Whether customers continue using or buying |
| Referral | Whether customers recommend it without being forced |
| Monetisation | Whether customers pay at a price that supports viable economics |
| Qualitative evidence | What customers say they would miss, why they stay and what alternatives they considered |

### The Sean Ellis survey

A frequently cited PMF signal asks active users how they would feel if they could no longer use the product. The response options commonly include “very disappointed,” “somewhat disappointed,” and “not disappointed.” The often-quoted 40% threshold is a heuristic associated with Sean Ellis's work—not a universal scientific law, a substitute for retention analysis or a guarantee of product-market fit.

Ask users who have experienced the product's core value, not random sign-ups who barely used it. Report the sample size, audience definition and survey timing.

### PMF and marketing

Before PMF, marketing is often about learning: which customer has the problem, what language they use, which use cases matter, what objections block adoption and what promise customers actually value.

After stronger PMF evidence, marketing can work on repeatable distribution, segmentation, positioning, channel expansion and efficient acquisition. But PMF is not a permanent trophy. Markets change, competitors improve and customer needs move.

```mermaid
flowchart TD
    A["Identify a painful customer problem"]:::blue --> B["Build a focused solution"]
    B --> C["Observe real usage and payment"]:::teal
    C --> D{"Do customers activate, retain and value it?"}
    D -->|No| E["Investigate problem, product, segment or experience"]:::red
    E --> B
    D -->|Yes, repeated evidence| F["Strengthen positioning and repeatable distribution"]:::green
    F --> G["Monitor cohorts as the market changes"]:::purple
    G --> C
    classDef blue fill:#dbeafe,stroke:#2563eb,color:#172554,stroke-width:2px
    classDef teal fill:#ccfbf1,stroke:#0f766e,color:#134e4a,stroke-width:2px
    classDef red fill:#fee2e2,stroke:#dc2626,color:#7f1d1d,stroke-width:2px
    classDef green fill:#dcfce7,stroke:#16a34a,color:#14532d,stroke-width:2px
    classDef purple fill:#ede9fe,stroke:#7c3aed,color:#3b0764,stroke-width:2px
```

# 14. Pricing and packaging

Pricing is one of the strongest commercial decisions a business makes. It affects who buys, how the product is perceived, conversion, margin, retention and the company's ability to invest.

**Price** is what the customer pays. **Packaging** is how features, services, limits, entitlements and outcomes are grouped into an offer.

A pricing page is not merely a design asset. It is a business model expressed in public.

## Common pricing approaches

| Approach | How it works | Useful when | Risk |
|---|---|---|---|
| Cost-plus | Cost plus a target markup | Costs are predictable and differentiation is limited | Ignores willingness to pay |
| Competitor-based | Anchored to alternatives | Buyers compare similar offers | Can trigger a race to the bottom |
| Value-based | Based on customer-perceived value and outcomes | Value is differentiated and understood | Requires strong customer insight |
| Penetration | Low initial price to reduce adoption friction | Entering a market or building adoption | Can anchor customers too low |
| Premium | Higher price supports a differentiated position | Brand, quality or outcomes justify it | Premium claims must be delivered |
| Freemium | Free core offer with paid upgrades | Free usage creates a viable path to paid value | Free users can be expensive to serve |
| Usage-based | Price follows consumption | Usage correlates with customer value | Bills can become unpredictable |
| Tiered | Different packages for different needs | Customer segments have distinct requirements | Tiers can become confusing |
| Dynamic | Price changes with demand or conditions | Inventory or demand fluctuates | Trust and fairness concerns |

## Pricing and packaging decisions

A strong process:

1. Understand the customer's problem and desired outcome.
2. Identify what customers compare the offer against—including doing nothing.
3. Estimate the value created, time saved, revenue gained or risk reduced.
4. Understand direct and variable delivery costs.
5. Choose a value metric customers understand.
6. Build packages around meaningful customer segments.
7. Test price, packaging and messaging.
8. Monitor conversion, discounting, upgrades, churn, expansion and contribution.

For SaaS, a value metric might be seats, contacts, projects, transactions, usage or revenue processed. The metric should scale with the value customers receive. Charging by a metric customers do not understand or cannot predict can create friction.

### Example: three-tier packaging

| Plan | Customer segment | Included value | Commercial role |
|---|---|---|---|
| Starter | Individual or small team | Core workflow and limited usage | Reduce entry barrier |
| Growth | Scaling team | Collaboration, automation and reporting | Main value / upgrade tier |
| Enterprise | Complex organisation | Security, controls, integrations and support | Higher-complexity requirements |

Do not create three tiers just because every SaaS pricing page has three columns. Each tier should represent a real difference in customer needs and willingness to pay.

### The discount trap

A discount can increase conversion while damaging contribution, perceived value and future pricing power. If the original price is ₹10,000 and the customer pays ₹7,000, the discount is 30%. The business needs to know whether the extra conversion or volume compensates for the lower contribution per sale.

Track realised price, not only list price. Include coupons, sales concessions, bundles, free months, refunds and credits where relevant.

# 15. TAM, SAM and SOM

Market sizing helps a company understand the size of the opportunity and the part it can realistically serve.

- **TAM — Total Addressable Market:** the total demand or revenue opportunity if the company could serve the entire defined market.
- **SAM — Serviceable Available Market:** the portion of TAM the company's product, geography, business model and capabilities can serve.
- **SOM — Serviceable Obtainable Market:** the portion of SAM the company can realistically capture over a defined period, given competition, capacity, channels and execution.

```mermaid
flowchart TD
    A["TAM<br/>Entire defined market"]:::blue --> B["SAM<br/>Market the business can serve"]:::teal
    B --> C["SOM<br/>Share realistically obtainable"]:::green
    classDef blue fill:#dbeafe,stroke:#2563eb,color:#172554,stroke-width:2px
    classDef teal fill:#ccfbf1,stroke:#0f766e,color:#134e4a,stroke-width:2px
    classDef green fill:#dcfce7,stroke:#16a34a,color:#14532d,stroke-width:2px
```

### Bottom-up example

Assume a hypothetical B2B product targets 20,000 companies in a defined geography and segment. The estimated annual contract value is ₹1,20,000.

- TAM = 20,000 × ₹1,20,000 = ₹240 crore annually.
- The product can currently serve 8,000 of those companies based on language, integrations and sales coverage.
- SAM = 8,000 × ₹1,20,000 = ₹96 crore annually.
- The company estimates it can win 3% of SAM over a defined three-year period.
- Illustrative SOM = ₹96 crore × 3% = ₹2.88 crore annual revenue.

This is only as credible as the assumptions. The 3% share is not a forecast unless it is supported by a go-to-market plan, sales capacity, conversion assumptions and competitive evidence.

### Bottom-up vs. top-down

| Method | How it works | Strength | Weakness |
|---|---|---|---|
| Top-down | Start with an industry figure and narrow it | Fast orientation | Can hide weak assumptions and broad definitions |
| Bottom-up | Estimate reachable customers × realistic spend | Transparent and testable | Requires reliable customer counts and pricing assumptions |
| Value-based | Estimate economic value created across customers | Useful for differentiated solutions | Depends on defensible value and adoption assumptions |

A market size is not a revenue forecast. A company operating in a ₹500 crore market does not automatically have a path to ₹50 crore in revenue. Market size describes opportunity; execution and economics determine capture.

# 16. Revenue forecasting

A revenue forecast is an explicit model of what the business expects to sell and recognise over a future period. It should be built from drivers, not from a target someone typed into a slide.

For a simple ecommerce business:

\[
\text{Revenue} = \text{Orders} \times \text{Average Order Value}
\]

Orders might be forecast from traffic and conversion:

\[
\text{Orders} = \text{Qualified Sessions} \times \text{Conversion Rate}
\]

For a subscription business, forecast new customers, starting recurring revenue, expansion, contraction and churn. For B2B, forecast opportunities by stage, expected deal size, win rate and expected close timing—while recognising that pipeline value is not recognised revenue.

### Illustrative ecommerce forecast

| Driver | Assumption |
|---|---:|
| Monthly qualified sessions | 100,000 |
| Conversion rate | 2.0% |
| Orders | 2,000 |
| Average order value | ₹1,800 |
| Gross order value before adjustments | ₹36,00,000 |

This is a driver-based estimate. It is not necessarily recognised revenue. Adjust for cancellations, returns, discounts, taxes, marketplace treatment and revenue recognition.

### Scenario planning

Create at least three cases:

- **Downside:** lower traffic, conversion or deal close rate; higher churn, returns or costs.
- **Base:** the most defensible assumptions based on current evidence.
- **Upside:** stronger outcomes with an explicit explanation of what must go right.

Do not label the most optimistic case “the forecast.” It is a scenario.

### Forecasting discipline

- State the period and currency.
- Separate actuals from forecast.
- Show assumptions and their sources.
- Keep volume, price, mix and timing visible.
- Include seasonality where it matters.
- Reconcile bookings, billings, collections and recognised revenue.
- Compare forecast with actuals and explain variance.
- Update assumptions when evidence changes.

# 17. Marketing budgets and financial planning

A marketing budget is a resource allocation plan. It connects business objectives to the money, people, tools, media, production and time required to achieve them.

A budget should not be selected because “companies spend 10% of revenue on marketing” or because last year's number is easy to copy. Industry ratios can be context, but they are not a strategy.

## Build a budget from the objective

Start with the commercial goal. For example, if the business needs 200 new customers, work backwards:

1. How many customers are expected from existing channels?
2. How many qualified opportunities or orders are required?
3. What conversion rates are supported by historical data?
4. What acquisition volume is needed?
5. Which channels can realistically deliver it?
6. What is the expected CAC and contribution?
7. What cash is required, and when?
8. What delivery capacity is available if the target is achieved?

### Example: reverse funnel budget

Assume the target is 100 new customers. The historical lead-to-customer conversion rate is 5%.

- Required qualified leads = 100 ÷ 5% = 2,000.
- If qualified lead cost is ₹300, estimated media cost = ₹6,00,000.
- If agency, creative, tools and campaign operations add ₹1,00,000, the estimated campaign budget is ₹7,00,000.
- Fully scoped acquisition cost = ₹7,00,000 ÷ 100 = ₹7,000 per customer.

This is a planning model, not a guarantee. The conversion rate, lead quality and capacity assumptions must be validated. A 5% conversion rate from a warm referral channel cannot be copied into a cold paid campaign without evidence.

## Budget categories

| Category | Examples |
|---|---|
| Paid media | Search, social, display, retail media |
| Content and creative | Strategy, design, video, copy, production |
| People | Marketing salaries, contractors, commissions where applicable |
| Technology | CRM, analytics, automation, research and experimentation tools |
| Agency and services | Media buying, PR, production, specialist support |
| Events and partnerships | Conferences, sponsorships, webinars, co-marketing |
| Research | Customer interviews, surveys, market data |
| Measurement | Tracking, data infrastructure, incrementality tests |
| Contingency | Reserved capacity for volatility or validated opportunities |

### Budget governance

A useful budget has:
- A business objective.
- A named owner.
- A defined period.
- A channel and activity breakdown.
- Expected output and outcome metrics.
- A measurement method.
- Spending limits and approval rules.
- A reallocation process.
- A record of actuals and variance.

Do not confuse budget utilisation with performance. Spending 100% of the budget is not a win. The goal is to create the best defensible business outcome within the financial constraints.

# 18. P&L and financial statements

Marketers should be able to read the basic financial statements and understand where marketing activity appears in the business.

## Profit and Loss statement (P&L)

The P&L, also called the income statement, reports income and expenses over a period.

A simplified structure:

| Line item | What it represents |
|---|---|
| Revenue | Income recognised from ordinary business activity |
| Cost of goods sold / cost of revenue | Direct costs associated with goods or services sold |
| Gross profit | Revenue minus direct cost of revenue |
| Operating expenses | Sales and marketing, R&D, general and administrative costs, depending on classification |
| Operating profit / loss | Result after operating expenses, before certain non-operating items |
| Interest and other non-operating items | Financing and other items |
| Tax | Applicable income tax expense |
| Net profit / loss | Final accounting result for the period |

The exact line items and presentation vary by accounting framework and company. A management P&L may classify costs differently from statutory financial statements.

## Balance sheet

A balance sheet shows the company's financial position at a point in time.

\[
\text{Assets} = \text{Liabilities} + \text{Equity}
\]

- **Assets:** cash, receivables, inventory, equipment, software assets where recognised and other resources.
- **Liabilities:** payables, loans, accrued expenses, deferred revenue and other obligations.
- **Equity:** owners' residual interest after liabilities.

Marketing campaigns can affect the balance sheet through inventory, receivables, prepaid expenses, customer incentives, deferred revenue and cash.

## Cash flow statement

The cash flow statement tracks cash movements and is commonly grouped into:

- **Operating activities:** cash generated or used by core operations.
- **Investing activities:** purchases or sales of long-term assets and investments.
- **Financing activities:** borrowing, repayments, equity funding and distributions.

A profitable business can have cash pressure if customers pay slowly, inventory grows or large costs are paid before revenue is collected.

```mermaid
flowchart TB
    A["P&L<br/>Did we make a profit over the period?"]:::blue
    B["Balance Sheet<br/>What do we own and owe today?"]:::teal
    C["Cash Flow<br/>Where did cash come from and go?"]:::green
    A --- B
    B --- C
    C --- A
    classDef blue fill:#dbeafe,stroke:#2563eb,color:#172554,stroke-width:2px
    classDef teal fill:#ccfbf1,stroke:#0f766e,color:#134e4a,stroke-width:2px
    classDef green fill:#dcfce7,stroke:#16a34a,color:#14532d,stroke-width:2px
```

### Where marketing appears

Marketing expense may sit within operating expenses, but the exact accounting treatment depends on the nature of the cost and the applicable standards. Some costs may be treated differently under specific rules. Marketers should not assume every campaign payment maps neatly to the same accounting line.

The useful operating view is to connect marketing spend with:
- Demand generated.
- Customers acquired.
- Revenue recognised.
- Contribution and gross profit.
- Receivables and collection timing.
- Retention and expansion.
- Cash requirements.

# 19. Sales and marketing alignment

Sales and marketing are not two departments competing to prove which one is more important. They are parts of one revenue system.

Marketing creates awareness, educates the market, develops demand, captures intent and helps buyers understand the offer. Sales qualifies, diagnoses, handles complex objections, negotiates and closes—depending on the business model. Customer success, service and product then influence whether the customer gets value and stays.

The exact boundary varies. In product-led businesses, the product may do much of the conversion work. In enterprise sales, salespeople may be involved early. In ecommerce, the checkout replaces much of the traditional sales conversation.

## The shared revenue system

```mermaid
flowchart LR
    A["Market understanding"]:::blue --> B["Marketing<br/>Reach • Educate • Create demand"]:::purple
    B --> C["Qualified demand"]:::teal
    C --> D["Sales / conversion"]:::green
    D --> E["Customer onboarding"]:::teal
    E --> F["Value, retention and expansion"]:::green
    F --> G["Customer insight and referrals"]:::blue
    G --> A
    classDef blue fill:#dbeafe,stroke:#2563eb,color:#172554,stroke-width:2px
    classDef purple fill:#ede9fe,stroke:#7c3aed,color:#3b0764,stroke-width:2px
    classDef teal fill:#ccfbf1,stroke:#0f766e,color:#134e4a,stroke-width:2px
    classDef green fill:#dcfce7,stroke:#16a34a,color:#14532d,stroke-width:2px
```

### What alignment actually requires

- A shared definition of the ideal customer profile (ICP).
- Agreed lead and opportunity definitions.
- Clear qualification criteria.
- Service-level expectations for follow-up.
- Shared pipeline and revenue reporting.
- Feedback on lead quality, objections and lost deals.
- Consistent positioning, pricing and claims.
- A closed loop from customer outcomes back to marketing and product.

### Useful shared metrics

| Metric | What it helps reveal |
|---|---|
| Lead-to-opportunity rate | Whether captured demand is qualified |
| Opportunity-to-win rate | Whether opportunities convert |
| Sales cycle length | How long conversion takes |
| Pipeline coverage | Whether enough qualified pipeline exists for the target |
| CAC / cost per new customer | Acquisition efficiency |
| Win rate by source | Which sources create customers, not just leads |
| Revenue by cohort or channel | The quality and value of acquired customers |
| Retention by source | Whether customers from a source stay |
| Forecast accuracy | Whether the revenue system can predict outcomes |

Marketing should not be judged only by lead volume. Sales should not be judged without considering lead quality, offer fit, pricing and market conditions. Both teams need shared definitions and reliable data.

# 20. Marketing's contribution to enterprise value

Enterprise value is a measure of the value of a company's operating business, commonly expressed as market capitalisation plus debt and other claims, minus cash and cash equivalents, with adjustments depending on the valuation context. It is not the same as revenue, brand awareness or a company's latest funding headline.

Marketing can contribute to enterprise value when it helps build durable economic advantages.

Examples include:

- **Stronger demand:** a larger pool of qualified buyers and repeatable ways to reach them.
- **Pricing power:** customers recognise differentiated value and are less dependent on discounts.
- **Retention:** customers stay longer, renew and expand.
- **Brand trust:** buyers have more confidence, reducing friction and perceived risk.
- **Distribution advantage:** the company owns or earns access to efficient channels, partnerships or communities.
- **Customer insight:** the business understands segments, needs and market changes better.
- **Revenue quality:** growth is repeatable, diversified and supported by sound economics.
- **Category position:** the company becomes a preferred or distinctive choice.

But marketing does not create enterprise value merely by increasing impressions, followers or media mentions. Those may be useful leading indicators, but they need a credible connection to customer behaviour and economic outcomes.

### From marketing activity to business value

| Marketing activity | Potential customer / commercial effect | Evidence to track |
|---|---|---|
| Improve positioning | Better-fit demand and clearer differentiation | Win rate, conversion, price realisation |
| Build trusted brand | Lower perceived risk and stronger preference | Consideration, direct traffic, branded search, win/loss feedback |
| Improve onboarding communication | Faster activation | Time to first value, activation and retention |
| Lifecycle marketing | More repeat purchase or renewal | Repeat rate, churn, NRR, incremental revenue |
| Better customer research | Stronger product and segment decisions | Adoption, satisfaction, retention and product performance |
| Build efficient acquisition channels | Lower or more predictable acquisition cost | Incremental CAC, payback and cohort contribution |

### The long-term test

A marketing organisation should be able to explain how its work changes the economics of the business—not just how much activity it produces.

That means asking whether marketing improves the quality of demand, customer value, retention, pricing power, distribution efficiency or the durability of revenue. These effects can take time to appear. Measure short-term outcomes and long-term indicators separately rather than pretending every brand investment can be attributed to a last-click sale.

---

# 21. The business metrics marketers should know

This section brings the recurring concepts together. Definitions can vary across companies, so always document the exact calculation used.

| Metric | Basic formula / definition | What it tells you |
|---|---|---|
| Revenue | Recognised sales under accounting policy | Business income for the period |
| Gross profit | Revenue − cost of revenue | Amount remaining after direct delivery costs |
| Gross margin | Gross profit ÷ revenue | Share of revenue remaining after direct costs |
| Contribution | Revenue − defined variable costs | Amount available to cover fixed costs and profit |
| Contribution margin | Contribution ÷ revenue | Contribution as a share of revenue |
| CAC | Acquisition spend ÷ new customers | Cost to acquire a customer under stated scope |
| LTV | Expected customer value over relationship | Potential economic value of a customer |
| LTV:CAC | LTV ÷ CAC | Estimated customer value relative to acquisition cost |
| CAC payback | CAC ÷ periodic gross profit per customer | Time to recover acquisition cost |
| AOV | Revenue ÷ orders | Average order value |
| ARPA | Recurring revenue ÷ average accounts | Average recurring revenue per account |
| MRR | Normalised monthly recurring revenue | Current recurring revenue run rate |
| ARR | Normalised annual recurring revenue | Annualised recurring revenue run rate |
| Logo churn | Customers lost ÷ customers at start | Customer account loss |
| Revenue churn | Recurring revenue lost ÷ starting recurring revenue | Revenue lost from the starting base |
| GRR | Starting recurring revenue less churn/contraction, divided by starting recurring revenue | Revenue retained before expansion |
| NRR | Starting recurring revenue plus expansion less churn/contraction, divided by starting recurring revenue | Revenue retained after expansion |
| Take rate | Marketplace net revenue ÷ GMV | Share of transaction value captured as revenue |
| Break-even units | Fixed costs ÷ contribution per unit | Units required to cover included costs |
| ROAS | Attributed ad revenue ÷ ad spend | Revenue attributed to advertising relative to media cost |
| MER | Total revenue ÷ total marketing spend | Blended revenue relative to marketing spend |
| Payback | Acquisition cost recovered by contribution over time | Cash recovery speed |

**ROAS is not profit.** A 4x ROAS does not mean a campaign made four times its spend in profit. It compares attributed revenue with ad spend and ignores product costs, discounts, fulfilment, salaries and other expenses unless they are explicitly included in a different metric.

**MER is not incrementality.** It can show a blended relationship between revenue and marketing spend, but revenue may have happened without the marketing activity. Use experiments, holdouts or other credible methods when the question is whether spend caused additional outcomes.

# 22. Common business mistakes marketers should stop making

1. **Treating leads as customers.** A lead is an intermediate signal. The business needs qualified demand, customers, revenue and contribution.
2. **Treating revenue as profit.** Revenue is the top line. Costs still exist.
3. **Treating profit as cash.** Timing, receivables, inventory, debt and payment terms matter.
4. **Using media spend as total CAC.** This ignores other acquisition costs and may understate the true cost.
5. **Using theoretical LTV as proven value.** Cohort retention and actual contribution matter more than a convenient formula.
6. **Scaling a channel because its CPL is low.** Cheap leads can be commercially useless.
7. **Treating GMV as marketplace revenue.** The marketplace usually captures only part of transaction value.
8. **Calling annualised revenue cash collected.** ARR is a run-rate metric, not a bank balance.
9. **Calling a big market a forecast.** TAM is not a sales plan.
10. **Assuming subscriptions guarantee retention.** Customers can cancel. Billing frequency is not loyalty.
11. **Discounting without measuring contribution.** More conversions can still produce less economic value.
12. **Confusing attribution with causation.** A tracking platform can assign credit without proving incrementality.
13. **Optimising one department's metric at the expense of the business.** The lowest CPL or highest lead count may not produce the best customer economics.
14. **Ignoring cash timing.** A campaign can be profitable on paper and still create a cash crunch.
15. **Treating benchmarks as universal targets.** Segment, ACV, gross margin, channel, geography, maturity and accounting definitions all matter.

# 23. Worked business case: evaluate a campaign like an operator

A hypothetical ecommerce company is considering a paid campaign. The numbers below are illustrative.

## Campaign assumptions

| Input | Value |
|---|---:|
| Media spend | ₹3,00,000 |
| Other campaign acquisition costs | ₹50,000 |
| New customers acquired | 100 |
| First-order revenue per customer | ₹2,500 |
| Product and delivery variable costs per order | ₹1,250 |
| Refund / return allowance per order | ₹100 |

## Step 1: Calculate fully scoped acquisition cost

Total included acquisition spend = ₹3,00,000 + ₹50,000 = ₹3,50,000.

CAC = ₹3,50,000 ÷ 100 = ₹3,500.

## Step 2: Calculate first-order contribution before acquisition

First-order contribution = ₹2,500 − ₹1,250 − ₹100 = ₹1,150.

## Step 3: Calculate first-order contribution after acquisition

₹1,150 − ₹3,500 = −₹2,350 per acquired customer.

The first order does not recover acquisition cost. That is not automatically a failed campaign if repeat purchases create enough future contribution. But the business must demonstrate repeat purchase behaviour and account for the time and cost required to earn it.

## Step 4: Ask what repeat behaviour is required

If a repeat order contributes ₹1,150, the customer needs more than two additional repeat orders to recover the ₹2,350 acquisition shortfall, before fixed overhead and financing costs. Two repeat orders contribute ₹2,300, still slightly short. Three repeat orders contribute ₹3,450, leaving ₹1,100 after the acquisition shortfall, under these simplified assumptions.

## Step 5: Ask the questions that actually matter

- What percentage of new customers make a second purchase?
- How long does it take them to repeat?
- Do customers acquired through this campaign repeat at the same rate as organic customers?
- Does the campaign attract discount-seeking customers who churn after the offer?
- What happens when returns and customer support costs are included?
- Can the business finance the time required to recover CAC?
- Is the campaign incremental, or would some customers have purchased anyway?

The decision is not “ROAS looks good, scale it.” The decision is whether the acquired customer cohorts produce enough contribution, quickly enough, to justify the cash and operational capacity invested.

# 24. Formula reference

| Calculation | Formula |
|---|---|
| Gross profit | Revenue − COGS / cost of revenue |
| Gross margin | (Revenue − COGS) ÷ Revenue × 100 |
| Contribution per unit | Selling price − variable cost per unit |
| Contribution margin | Contribution ÷ Revenue × 100 |
| CAC | Acquisition spend ÷ new customers |
| Simplified subscription LTV | ARPA × gross margin ÷ customer churn rate |
| LTV:CAC | LTV ÷ CAC |
| CAC payback | CAC ÷ periodic gross profit per customer |
| Break-even units | Fixed costs ÷ (price − variable cost per unit) |
| Break-even revenue | Break-even units × selling price |
| AOV | Revenue ÷ number of orders |
| Conversion rate | Conversions ÷ eligible visits or leads × 100 |
| Revenue forecast (simple ecommerce) | Orders × AOV |
| Orders forecast | Qualified sessions × conversion rate |
| Marketplace take rate | Marketplace revenue ÷ GMV × 100 |
| ROAS | Attributed advertising revenue ÷ ad spend |
| MER | Total revenue ÷ total marketing spend |
| TAM (simple bottom-up) | Total potential customers × annual spend per customer |
| SAM (simple bottom-up) | Serviceable customers × annual spend per customer |
| SOM (simple estimate) | SAM × defensible obtainable share |

### Formula cautions

- Do not divide by zero or use a formula when its assumptions do not fit the business.
- Use the same time period in numerator and denominator.
- Define whether revenue includes taxes, refunds, discounts and cancellations.
- State whether CAC includes sales salaries, agency fees, commissions and tools.
- Use gross profit or contribution consistently when calculating payback.
- Churn-based LTV formulas are approximations; cohort-based cash contribution models are often more useful.
- For a multi-product business, account for sales mix and weighted contribution.
- Use recognised revenue, billings, bookings and cash collections as separate fields.

# 25. Knowledge checks — with answers

<details>
<summary><strong>1. A company doubles revenue but its contribution margin falls sharply. Is the business automatically healthier?</strong></summary>

No. Revenue growth can be low quality if discounts, fulfilment, returns, payment fees or other variable costs consume the additional revenue. Check contribution, cash and customer retention before calling it healthy.
</details>

<details>
<summary><strong>2. A SaaS company has ₹10,000 monthly ARPA, 80% gross margin and 5% monthly customer churn. What is simplified LTV?</strong></summary>

₹10,000 × 80% ÷ 5% = ₹1,60,000. This is a simplified steady-state estimate, not a guaranteed realised value. It assumes churn and margin remain stable and ignores several possible costs and cohort effects.
</details>

<details>
<summary><strong>3. Why is GMV not the same as marketplace revenue?</strong></summary>

GMV measures the value of transactions facilitated under the marketplace's definition. Revenue is the amount the marketplace earns or recognises for its role, such as a commission or transaction fee. The marketplace does not necessarily own the full transaction value.
</details>

<details>
<summary><strong>4. A product sells for ₹2,000, has variable cost of ₹1,200 and monthly fixed costs of ₹4,00,000. What is break-even volume?</strong></summary>

Contribution per unit = ₹800. Break-even volume = ₹4,00,000 ÷ ₹800 = 500 units per month, assuming one product, stable price and cost, and no additional excluded costs.
</details>

<details>
<summary><strong>5. Why can a company be profitable but short on cash?</strong></summary>

Revenue may be recognised before cash is collected. Inventory, prepaid expenses, capital expenditure, debt repayments and working-capital changes can also consume cash. Profit and cash flow answer different questions.
</details>

<details>
<summary><strong>6. A channel has the lowest cost per lead. Should it receive the biggest budget?</strong></summary>

Not automatically. Compare lead quality, conversion to customer, CAC, contribution, retention and incrementality. Cheap leads that never become valuable customers are not an efficient acquisition channel.
</details>

<details>
<summary><strong>7. What is the difference between TAM and a revenue forecast?</strong></summary>

TAM estimates the total defined market opportunity. A revenue forecast estimates what a particular company expects to earn over a defined period based on its customers, pricing, capacity, conversion, retention and execution assumptions.
</details>

<details>
<summary><strong>8. Does a 5:1 LTV:CAC ratio prove the company has a healthy business?</strong></summary>

No. The ratio may rely on optimistic LTV, incomplete CAC or immature cohorts. Read it with payback, gross margin, retention, cash flow, cohort contribution and the cost scope used.
</details>

<details>
<summary><strong>9. What should sales and marketing agree on before arguing about lead quality?</strong></summary>

They should define the ICP, lead stages, qualification criteria, handoff rules, follow-up expectations, attribution windows and shared revenue metrics. Without shared definitions, teams can use the same words to describe different things.
</details>

<details>
<summary><strong>10. How can marketing contribute to enterprise value?</strong></summary>

By building durable demand, stronger customer relationships, pricing power, retention, trusted brand preference, efficient distribution and more predictable revenue. The contribution should be connected to evidence of customer and economic outcomes, not vanity metrics alone.
</details>

# 26. Glossary

| Term | Meaning |
|---|---|
| AOV | Average order value |
| ARPA | Average revenue per account |
| ARR | Annual recurring revenue |
| Bookings | Contracted or committed sales value under the company's definition |
| Break-even | Point where revenue equals the costs included in the analysis |
| CAC | Customer acquisition cost |
| Cash flow | Cash entering and leaving the business |
| Churn | Loss of customers or recurring revenue |
| Contribution margin | Revenue remaining after defined variable costs |
| COGS | Cost of goods sold |
| Cost of revenue | Direct costs associated with delivering revenue |
| Deferred revenue | Cash billed or received for goods/services not yet recognised as revenue |
| EBITDA | Earnings before interest, taxes, depreciation and amortisation; a non-GAAP / non-IFRS measure in many contexts |
| Enterprise value | Measure of operating business value, with definition depending on valuation context |
| Fixed cost | Cost that does not vary directly with output within a relevant range and period |
| GMV | Gross merchandise value |
| Gross margin | Gross profit as a percentage of revenue |
| GRR | Gross revenue retention |
| LTV / CLV | Lifetime value / customer lifetime value |
| MER | Marketing efficiency ratio, commonly total revenue divided by total marketing spend |
| MRR | Monthly recurring revenue |
| NRR | Net revenue retention |
| P&L | Profit and Loss / income statement |
| Payback period | Time needed to recover an investment or acquisition cost |
| PMF | Product-market fit |
| Revenue | Income recognised from ordinary business activity |
| ROAS | Return on ad spend; attributed ad revenue divided by ad spend |
| SAM | Serviceable available market |
| SOM | Serviceable obtainable market |
| TAM | Total addressable market |
| Take rate | Marketplace revenue as a share of GMV |
| Unit economics | Revenue and costs associated with one defined business unit |
| Variable cost | Cost that changes with activity or volume |

# 27. Sources and further reading

The references below support the core frameworks and provide paths for deeper study. They are not all equivalent in authority: official financial and regulatory sources should be preferred for accounting or legal interpretation; academic and original framework sources are useful for concepts; vendor guides can be useful for practical examples but should be read with awareness of their commercial perspective.

1. **OpenStax — Designing the Business Model.** Open educational resource explaining business models and the Business Model Canvas.  
   https://openstax.org/books/entrepreneurship/pages/11-2-designing-the-business-model

2. **OpenStax — Business Model Canvas.** Overview of the nine building blocks and the logic of a business model.  
   https://openstax.org/books/organizational-behavior/pages/19-3-business-model-canvas

3. **World Intellectual Property Organization (WIPO) — Business Model Canvas toolkit.** Practical description of the canvas and its use in evaluating commercial viability.  
   https://www.wipo.int/documents/d/tisc/docs-en-tisc-toolkit-business-model-canvas-description.pdf

4. **Teece, David J. — Business Models, Business Strategy and Innovation.** Research on business model design, value creation and value capture.  
   https://doi.org/10.1016/j.lrp.2009.07.003

5. **U.S. Securities and Exchange Commission — Beginners' Guide to Financial Statements.** Accessible explanation of balance sheets, income statements and cash flow statements.  
   https://www.sec.gov/about/reports-publications/investorpubsbegfinstmtguide

6. **Stripe — TAM, SAM and SOM.** Market sizing definitions, methods and common mistakes.  
   https://stripe.com/resources/more/tam-sam-and-som

7. **Stripe — Value-driven pricing.** Practical explanation of pricing around customer outcomes and willingness to pay.  
   https://stripe.com/resources/more/value-driven-pricing

8. **Stripe — Pricing strategy.** Overview of common pricing methods and how to develop and test a pricing model.  
   https://stripe.com/resources/more/strategy-of-pricing

9. **Stripe — SaaS pricing and packaging strategy.** Value metrics, pricing models, tiers and packaging decisions.  
   https://stripe.com/resources/more/saas-pricing-and-packaging-strategy

10. **Benchmarkit / Pavilion — 2025 SaaS Performance Benchmarks.** SaaS metric definitions and survey-based benchmark data. Treat benchmark figures as sample- and segment-dependent, not universal targets.  
    https://5242563.fs1.hubspotusercontent-na1.net/hubfs/5242563/Pavilion%20Benchmarkit%202025%20SaaS%20Performance%20Benchmarks.pdf

11. **The SaaS CFO — SaaS Metrics Benchmarks.** A further benchmark reference with segment-level metric definitions and sample information. Check its methodology and date before comparing.  
    https://www.thesaascfo.com/saas-metrics-benchmarks/

12. **FDIC — Developing a Marketing Plan.** Practical guidance on setting marketing budgets, connecting spending to objectives and keeping budgets flexible.  
    https://www.fdic.gov/system/files/2024-08/15.pdf

13. **Sean Ellis / Venture Hacks — Product-market fit survey discussion.** Historical source for the often-cited “very disappointed” survey heuristic.  
    https://venturehacks.com/sean-ellis-interview

14. **Marc Andreessen — The Only Thing That Matters.** A foundational practitioner essay on product-market fit.  
    https://pmarchive.com/guide_to_startups_part4.html

15. **Osterwalder and Pigneur — Business Model Generation.** Original book-length treatment of the Business Model Canvas.  
    https://www.strategyzer.com/library/business-model-generation

16. **Osterwalder et al. — Value Proposition Design.** Framework for connecting customer jobs, pains and gains to a value proposition.  
    https://www.strategyzer.com/library/value-proposition-design

17. **AICPA & CIMA — Global Management Accounting Principles / business model resources.** Useful context on value, performance and management accounting.  
    https://www.aicpa-cima.com/

18. **IFRS Foundation — Standards and educational material.** Primary reference point for international financial reporting standards.  
    https://www.ifrs.org/issued-standards/list-of-standards/

19. **Institute of Chartered Accountants of India (ICAI).** Indian accounting standards, guidance and professional resources.  
    https://www.icai.org/

20. **U.S. Small Business Administration — Manage your finances.** Practical small-business guidance on financial management and cash flow.  
    https://www.sba.gov/business-guide/manage-your-business/manage-your-finances

## Source and interpretation notes

- Financial statement presentation and revenue recognition depend on the applicable accounting framework, jurisdiction, contract and facts. This document is educational, not accounting, tax, investment or legal advice.
- SaaS benchmark data varies by company size, ACV, geography, growth stage, gross margin, sales motion and survey methodology. Do not copy a benchmark without checking its definition and sample.
- LTV and CAC formulas are not universal accounting standards. They are management metrics. Document the exact numerator, denominator, time period, cohort and cost scope.
- The 40% PMF survey threshold is a practitioner heuristic, not a universal scientific threshold.
- TAM, SAM and SOM are estimates. State the market definition, date, geography, customer count, pricing assumption and source.
- Illustrative examples in this document are invented for teaching and are not claims about actual companies.

---

## The operating principle

A marketer who understands business does not stop at “the campaign performed well.”

They ask whether it brought in the right customers, whether those customers received value, whether the company earned enough contribution, whether the cash came back in time and whether the result can be repeated without breaking the business.

That is the difference between reporting marketing activity and understanding commercial performance.
