# 19. Search Advertising & Search Intelligence

Search advertising looks deceptively simple. A person types a query, an ad appears, and a click costs money. In practice, it is a system of decisions: which demand to enter, which queries to exclude, what promise to make, what experience to send the visitor into, how to value the resulting action, and how to feed better evidence back into the next auction.

The platform is not the strategy. Google Ads and Microsoft Advertising are auction systems with automation layered on top. They can help execute a good strategy at scale, but they cannot rescue a broken offer, vague positioning, poor landing page, inaccurate conversion data, or economics that do not work.

This discipline covers all 25 requested topics, with practical workflows, decision models, operating templates, formulas, audit checklists, knowledge checks, and a capstone. Mermaid diagrams render natively on GitHub. Illustrative graphs and numerical scenarios are teaching examples, not market benchmarks.

<details>
<summary><strong>Learning outcomes</strong></summary>

- Explain SEM and the role of paid search in demand capture.
- Design Google Ads campaign architecture around business controls.
- Use match types and negative keywords intentionally.
- Write and evaluate responsive search ads.
- Understand Quality Score, bidding, Smart Bidding, and budget constraints.
- Select and evaluate Shopping, Performance Max, Display, YouTube, and remarketing.
- Diagnose performance using impression share and search-term analysis.
- Build reliable conversion tracking and interpret attribution carefully.
- Forecast spend, qualified outcomes, and contribution using explicit assumptions.
- Turn search behaviour into product, customer, and competitive intelligence.

</details>

## The search advertising system

```mermaid
flowchart TD
 A["Customer need"] --> B["Search query"]
 B --> C["Eligibility and auction"]
 C --> D["Ad impression"]
 D --> E["Click"]
 E --> F["Landing page"]
 F --> G{"Meaningful action?"}
 G -->|Yes| H["Lead / order"]
 H --> I["CRM / revenue validation"]
 I --> J["Optimisation feedback"]
 J --> C
 G -->|No| K["Exit / continued research"]
 classDef demand fill:#DCEBFF,stroke:#3973B9,color:#16324F
 classDef platform fill:#E8E1FF,stroke:#7052B8,color:#30205A
 classDef outcome fill:#DDF4E4,stroke:#398454,color:#163D27
 class A,B demand
 class C,D,E,F platform
 class G,H,I,J,K outcome
```

There are three connected layers:

1. **Demand and intent:** the problem, query, category language, urgency, and alternatives in the buyer's mind.
2. **Auction and experience:** eligibility, ad rank, creative, click cost, landing page, and conversion friction.
3. **Business outcome:** qualified leads, revenue, margin, retention, and the quality of customers acquired.

A campaign can look strong at one layer and fail at another. A high CTR can hide low-quality traffic. A low cost per lead can hide leads that never answer the phone. A high platform-reported return can include conversions that would have happened anyway. Optimisation must connect all three layers.

## How to use this document

Read the chapters in order the first time. Later, use the diagrams, decision trees, checklists, and templates as operating references. The diagrams are not decoration: each one models a process, decision, system, or feedback loop. Use the expandable audit and knowledge-check sections as self-assessment. Platform interfaces and feature availability change, so verify current settings in official documentation before making account-wide changes.

## 1. Search engine marketing

Search engine marketing (SEM) is commonly used to describe paid visibility on search results pages. It captures demand expressed through a query: a person is looking for a product, service, answer, comparison, provider, or next step. This makes search different from interruption advertising. The user has supplied a signal of interest, but the signal is incomplete. “Best accounting software” could be a buyer comparing vendors, a student doing research, or an existing customer looking for support. The operator must interpret intent, not merely buy the keyword.

Paid search works as a connected system: demand creates a query; the query makes eligible ads enter an auction; the auction determines whether and where an ad appears; the ad sets an expectation; the landing page either fulfils or breaks that expectation; and the resulting action must be validated against business outcomes. A high click-through rate is not proof of success. A cheap lead is not necessarily a good lead. A platform-reported conversion is not automatically incremental revenue.

Search is most attractive when demand already exists, customers can describe the problem, the business can serve the market, and the value of an acquired customer supports the cost of buying attention. It is less reliable as the only channel for a new category that customers do not yet know how to search for. In that case, content, community, partnerships, PR, and video may need to create the category language before search can capture it.

Paid search and SEO should inform each other. Paid campaigns can test commercial language and offers quickly; organic search can build durable discovery. But do not assume that a paid keyword that converts is automatically the best SEO investment. Competition, ranking difficulty, content cost, conversion behaviour, and the durability of the result are different.

```mermaid
flowchart TD
 A["Need or problem"] --> B["Search query"] --> C["Auction eligibility"] --> D["Ad impression"] --> E["Click"] --> F["Landing page"]
 F --> G{"Meaningful action?"}
 G -->|Yes| H["Lead / purchase"] --> I["CRM or revenue validation"] --> J["Optimisation feedback"] --> C
 G -->|No| K["Exit / continued research"]
 classDef demand fill:#DCEBFF,stroke:#3973B9,color:#16324F
 classDef platform fill:#E8E1FF,stroke:#7052B8,color:#30205A
 classDef outcome fill:#DDF4E4,stroke:#398454,color:#163D27
 class A,B demand
 class C,D,E,F platform
 class G,H,I,J,K outcome
```

## 2. Google Ads fundamentals

Google Ads is an advertising platform in which advertisers configure campaigns, targeting, budgets, bids, creative assets, and conversion measurement. The account contains campaigns; campaigns contain settings and, for Search, ad groups; ad groups contain keywords and ads. The hierarchy is an operating design, not just a filing system. It determines which decisions can be controlled independently and how performance can be understood.

A keyword is an advertiser's targeting input. A search term is the actual query typed by a user, when reported. One keyword can match multiple queries, and the query may not share the same literal wording. This distinction is fundamental to optimisation: the keyword list describes what the advertiser intended to target, while the search-term report provides evidence about what the platform actually matched.

Each eligible search can trigger an auction. Advertisers do not simply buy a fixed position at a fixed price. Ad Rank considers bid and other auction-time factors such as ad and landing-page quality, thresholds, competition, context, and expected impact of assets and formats. The full calculation is not a public fixed formula. A higher bid can help but does not guarantee the top placement. Quality Score is a diagnostic, not the auction itself.

The basic operating units are account, campaign, ad group, keyword, search term, ad, landing page, conversion action, and auction. Keep their meanings clear in reporting and in team conversations.

```mermaid
flowchart TB
 A["Ads account"] --> B["Campaign: budget / goal / geography"]
 B --> C["Ad group: related intent"]
 C --> D["Keywords and match behaviour"]
 C --> E["Responsive search ads"]
 D --> F["Actual search terms"]
 E --> G["Impression and click"]
 F --> G
 G --> H["Landing page"]
 H --> I["Conversion and business value"]
 classDef account fill:#DCEBFF,stroke:#3973B9,color:#16324F
 classDef campaign fill:#E8E1FF,stroke:#7052B8,color:#30205A
 classDef outcome fill:#DDF4E4,stroke:#398454,color:#163D27
 class A account
 class B,C,D,E campaign
 class F,G,H,I outcome
```

## 3. Search campaign architecture

Campaign architecture should reflect meaningful business differences. Separate campaigns when you need independent control over objective, budget, geography, language, product economics, conversion value, or landing-page strategy. Use ad groups to organise related themes that can share a message and destination. Do not create one campaign per keyword simply because the platform permits it. Excessive segmentation fragments data, creates maintenance work, and can make automated bidding less stable.

A useful B2B structure might separate brand, non-brand category demand, competitor comparisons, and a high-value segment if the latter needs its own budget or economics. A retailer may separate product categories or margin groups. A multi-country business may separate markets because currency, language, legal requirements, pricing, and sales coverage differ. Start with the smallest structure that provides the controls the business actually needs.

Use a naming convention that is readable and sortable, such as `IN | SEARCH | NONBRAND | PAYROLL | HIGH-INTENT`. Document the purpose of each campaign, its primary conversion, its budget owner, and its landing-page family. A campaign should have a reason to exist beyond a convenient label.

```mermaid
flowchart TD
 A["New campaign need"] --> B{"Different objective, budget or market?"}
 B -->|Yes| C["Separate campaign"]
 B -->|No| D{"Different economics or conversion value?"}
 D -->|Yes| C
 D -->|No| E{"Different message / landing page theme?"}
 E -->|Yes| F["Consider separate ad groups"]
 E -->|No| G["Keep current structure"]
 F --> H{"Needs independent budget or bidding?"}
 H -->|Yes| C
 H -->|No| G
 classDef decision fill:#FFF0CC,stroke:#B78121,color:#573A08
 classDef action fill:#DDF4E4,stroke:#398454,color:#163D27
 class A,B,D,E,H decision
 class C,F,G action
```

## 4. Keyword match types

Match types control how closely a keyword must relate to a query for an ad to be eligible. Modern matching is semantic and contextual, not a simple literal string comparison. Broad match can reach related searches; phrase match can reach searches that include the meaning of the phrase; exact match can reach searches with the same meaning or intent. Exact does not guarantee identical wording, phrase is not merely a fixed phrase with extra words around it, and broad is not random.

The practical trade-off is reach versus control. Tighter matching can be useful in expensive markets, low-volume accounts, narrow offers, or early tests where query relevance is uncertain. Broader matching can discover demand when conversion measurement is reliable, the offer is clear, and the advertiser can afford exploration. Judge the result on qualified conversions and marginal economics, not just CPC or CTR.

Treat match type as a control, not a substitute for query analysis. Review actual search terms, identify patterns, and make exclusions or structural changes only when the evidence supports them. Platform behaviour evolves, so confirm current matching rules in official documentation before building a strategy around an old definition.

```mermaid
flowchart LR
 A["Exact: tighter control"] --> B["Phrase: balanced reach"] --> C["Broad: wider discovery"]
 classDef tight fill:#DDF4E4,stroke:#398454,color:#163D27
 classDef middle fill:#FFF0CC,stroke:#B78121,color:#573A08
 classDef wide fill:#DCEBFF,stroke:#3973B9,color:#16324F
 class A tight
 class B middle
 class C wide
```

## 5. Negative keywords

Negative keywords prevent ads from showing for unwanted searches, subject to negative-match behaviour and scope. They protect budget, but careless exclusions can block valuable demand. A payroll software company might exclude “jobs”, “salary”, “course”, or “definition”; a company selling payroll training might want those terms. A business offering a free calculator as a lead magnet should not automatically exclude every query containing “free”.

Review search terms, classify intent, and ask whether the query can create business value. Add an exclusion only when the evidence supports it. Apply it at the narrowest useful level: ad group, campaign, or shared list. Check for accidental blocking across other products and campaigns. Negative matching does not behave exactly like positive matching, so verify the actual effect. Record why an exclusion was added and revisit it when the offer changes.

Do not add a negative merely because one query received a click without a conversion. One click is not a statistically useful verdict. Look at intent, spend, repeated patterns, and downstream lead quality.

```mermaid
flowchart TD
 A["Search-term review"] --> B["Classify intent"]
 B --> C{"Can it create value?"}
 C -->|No| D["Add suitable negative"]
 C -->|Maybe| E["Investigate quality and fit"]
 C -->|Yes| F["Retain and assess"]
 E --> G{"Evidence supports exclusion?"}
 G -->|Yes| D
 G -->|No| F
 D --> H["Check scope and match type"]
 H --> I["Monitor blocked traffic"]
 classDef decision fill:#FFF0CC,stroke:#B78121,color:#573A08
 classDef action fill:#DDF4E4,stroke:#398454,color:#163D27
 class A,B,C,E,G decision
 class D,F,H,I action
```

## 6. Search ad copy

A search ad should connect the query to a credible reason to click. A practical message structure is relevance, value, proof, differentiation, and action. Relevance tells the searcher that the offer addresses the query. Value explains the result. Proof gives a reason to believe it. Differentiation answers why this option deserves consideration. The call to action makes the next step clear.

Avoid empty claims such as “best”, “number one”, and “revolutionary” unless they are substantiated and meaningful. Specificity usually works harder: “Payroll for multi-location teams” says more than “Transform your business”. The ad must not promise something the landing page or product cannot deliver. Misleading copy can lift clicks while damaging conversion quality and trust.

Write to the searcher's stage. A high-intent pricing query may need transparent pricing or a demo. A broad category query may need a concise explanation of the product and its differentiator. A comparison query may need a fair, factual comparison. Keep claims accurate, check policy requirements, and test message themes rather than changing random words without a hypothesis.

```mermaid
flowchart TD
 A["Query and intent"] --> B["Relevant headline"] --> C["Specific value"] --> D["Proof / differentiation"] --> E["Clear action"] --> F["Matching landing page"]
 classDef message fill:#E8E1FF,stroke:#7052B8,color:#30205A
 classDef experience fill:#DDF4E4,stroke:#398454,color:#163D27
 class A,B,C,D,E message
 class F experience
```

## 7. Responsive search ads

Responsive search ads let advertisers supply multiple headline and description assets. The platform combines eligible assets in different arrangements. The job is therefore to build a coherent portfolio of messages, not ten near-identical headlines. Include category language, audience or use-case references, distinct benefits, proof, differentiators, and calls to action. Each asset should make sense in combination with others.

Pinning forces an asset into a position. It can be justified for legal language, brand requirements, or a statement that must always appear, but it reduces the combinations available to the system. Do not pin simply because you prefer one fixed order. Evaluate campaign outcomes, search terms, conversion quality, and asset diagnostics together. Asset-level labels are not a complete causal test because each asset appears in different combinations and auction contexts.

```mermaid
flowchart LR
 A["Asset pool"] --> B["Category / relevance"]
 A --> C["Benefits"]
 A --> D["Proof"]
 A --> E["Differentiation"]
 A --> F["Calls to action"]
 B --> G["Eligible combinations"]
 C --> G
 D --> G
 E --> G
 F --> G
 G --> H["Auction-time delivery"]
 H --> I["Performance feedback"]
 I --> A
 classDef pool fill:#DCEBFF,stroke:#3973B9,color:#16324F
 classDef assets fill:#E8E1FF,stroke:#7052B8,color:#30205A
 classDef loop fill:#DDF4E4,stroke:#398454,color:#163D27
 class A pool
 class B,C,D,E,F,G assets
 class H,I loop
```

## 8. Quality Score

Quality Score is a keyword-level diagnostic intended to help advertisers understand aspects of ad quality and relevance. Commonly documented components are expected click-through rate, ad relevance, and landing-page experience. It is not a complete public formula for Ad Rank and should not be treated as a business KPI. Auction-time Ad Rank also considers other factors, including bid, thresholds, competition, context, and expected asset impact.

Improve the underlying experience rather than chasing the number. Expected CTR is influenced by how relevant and compelling the ad is. Ad relevance improves when the keyword theme, ad message, and landing page address the same need. Landing-page experience improves when the page is useful, clear, navigable, fast enough for the context, and consistent with the promise. Clickbait may increase clicks while lowering qualified outcomes. A better diagnostic score can be a useful signal, but revenue and customer quality remain the business measures.

```mermaid
flowchart TD
 A["Quality diagnostic"] --> B["Expected CTR"]
 A --> C["Ad relevance"]
 A --> D["Landing-page experience"]
 B --> E["Improve message fit"]
 C --> F["Tighten query and theme"]
 D --> G["Improve page usefulness and usability"]
 E --> H["Reassess qualified outcomes"]
 F --> H
 G --> H
 classDef diag fill:#FFF0CC,stroke:#B78121,color:#573A08
 classDef action fill:#DDF4E4,stroke:#398454,color:#163D27
 class A,B,C,D diag
 class E,F,G,H action
```

## 9. Bidding strategies

A bid strategy determines how the platform participates in auctions. Strategy families include Manual CPC where available, Maximize Clicks, Maximize Conversions, Target CPA, Maximize Conversion Value, and Target ROAS. Names, compatibility, and controls change over time; verify current settings in the interface and official help.

Choose the strategy from the business objective and the quality of available data. Traffic bidding can support research, but it does not promise valuable traffic. Conversion bidding requires reliable conversion actions. Value-based bidding requires trustworthy values that represent business value rather than arbitrary numbers. Target CPA and target ROAS are goals for an automated system, not guaranteed outcomes for every conversion or period.

If a company counts every form submission equally, the platform may learn to find cheap form submissions rather than customers. If a page view is mistakenly configured as a primary conversion, the system may optimise toward page views. The advertiser defines the goal; automation executes toward it. Fix the measurement before expecting bidding automation to fix performance.

```mermaid
flowchart TD
 A["Choose objective"] --> B{"Tracking reliable?"}
 B -->|No| C["Repair measurement"]
 B -->|Yes| D{"Conversion values reliable?"}
 D -->|Yes| E["Consider value-based bidding"]
 D -->|No| F{"Need conversions?"}
 F -->|Yes| G["Consider conversion-based bidding"]
 F -->|No| H["Traffic or controlled research test"]
 C --> I["Validate business events"]
 I --> A
 classDef decision fill:#FFF0CC,stroke:#B78121,color:#573A08
 classDef action fill:#DDF4E4,stroke:#398454,color:#163D27
 class A,B,D,F decision
 class C,E,G,H,I action
```

## 10. Smart bidding

Smart Bidding is Google's automated auction-time bidding approach for conversion or conversion-value goals. It uses contextual signals available at auction time to adjust bids. The exact signal set is not fully exposed and may evolve. The advertiser still owns the strategy: which conversions matter, what values mean, which queries are eligible, what budget is available, and how results are judged.

Automation is most useful when conversion tracking is accurate, conversion delays are understood, business outcomes are fed back consistently, and the offer and landing page work. It is less useful when the system is trained on noisy or low-value events. Do not invent a universal minimum conversion count. Requirements and recommendations vary by strategy, account, and current platform behaviour.

Avoid changing targets, budgets, conversion actions, structure, and landing pages simultaneously. Significant changes can affect learning and make cause-and-effect difficult to interpret. Keep an experiment log with the change, hypothesis, primary metric, guardrail, and review date.

```mermaid
flowchart LR
 A["Business goal"] --> B["Conversion / value data"]
 B --> C["Auction-time prediction"]
 C --> D["Bid decision"]
 D --> E["Auction outcome"]
 E --> F["Measured behaviour"]
 F --> G["Conversion feedback"]
 G --> B
 classDef setup fill:#DCEBFF,stroke:#3973B9,color:#16324F
 classDef model fill:#E8E1FF,stroke:#7052B8,color:#30205A
 classDef loop fill:#DDF4E4,stroke:#398454,color:#163D27
 class A,B setup
 class C,D,E model
 class F,G loop
```

## 11. Search budgeting

Budget should come from customer economics and available demand, not an arbitrary round number. Start with the number of customers the business can serve, acceptable acquisition cost, qualified conversion rate, likely CPC, eligible search volume, payback period, and cash constraints. A campaign can spend its full budget and still be a bad investment; underspending can mean demand is limited, targeting is narrow, bids are uncompetitive, or the target is unrealistic.

Core planning equations:
`Estimated clicks = Budget / Average CPC`
`Estimated conversions = Clicks × Conversion rate`
`CPA = Spend / Conversions`
`ROAS = Conversion value / Ad spend`

Worked example: with ₹1,50,000 spend and ₹75 average CPC, the model estimates 2,000 clicks. At 4% landing-page conversion, that is 80 leads. If 40% qualify, there are 32 qualified leads. If 20% of qualified leads close, expected sales are 6.4. At ₹30,000 first-year gross profit per sale, expected gross profit is ₹1,92,000, leaving ₹42,000 after media before sales, fulfilment, overhead, taxes, and other costs. Fractional sales are expected values across repeated periods, not literal partial customers.

This is a planning model, not a promise. CPC and conversion rates often change as spend expands. Build conservative, base, and upside cases, and label the assumptions. Do not quietly convert an optimistic target into a forecast.

```mermaid
flowchart TD
 A["Business capacity and unit economics"] --> B["Acceptable acquisition cost"]
 B --> C["Budget and eligible demand"]
 C --> D["Clicks and CPC"]
 D --> E["Leads / orders"]
 E --> F["Qualification / fulfilment"]
 F --> G["Customers and value"]
 G --> H["Contribution and payback"]
 H --> I["Budget decision"]
 classDef input fill:#DCEBFF,stroke:#3973B9,color:#16324F
 classDef output fill:#DDF4E4,stroke:#398454,color:#163D27
 class A,B,C input
 class D,E,F,G,H,I output
```

## 12. Brand vs non-brand campaigns

Brand campaigns target a company's own name, product names, and distinctive branded terms. Non-brand campaigns target category, problem, feature, or use-case searches. Brand traffic often converts efficiently because the user already knows the business. That can make blended account performance look strong even when new-customer acquisition is weak.

Report the two separately. Examine whether brand ads protect against competitors, add incremental conversions, or mostly claim credit for people who would have clicked the organic result anyway. Consider existing customers, support queries, careers searches, and login activity. Use experiments or geographic holdouts where feasible to estimate incrementality. A platform attribution report alone cannot establish whether the sale would have happened without the ad.

```mermaid
flowchart TD
 A["Paid search"] --> B["Brand demand"]
 A --> C["Non-brand demand"]
 B --> D["Existing awareness / navigation"]
 C --> E["Category / problem discovery"]
 D --> F["Separate reporting"]
 E --> F
 F --> G["Test incrementality and economics"]
 classDef split fill:#DCEBFF,stroke:#3973B9,color:#16324F
 classDef insight fill:#DDF4E4,stroke:#398454,color:#163D27
 class A,B,C,D,E split
 class F,G insight
```

## 13. Competitor keyword targeting

Competitor keyword targeting reaches people searching for another provider or product. The person may be comparing alternatives, researching the category, looking for support, or already committed to the competitor. A competitor query is not proof of switching intent.

Check platform policies and local trademark rules. Do not imply affiliation, misuse competitor marks, or make unsupported claims. Build a genuinely useful comparison page that states differences accurately. Separate the campaign and budget so its economics are visible. Monitor navigational and irrelevant searches. Judge performance on qualified pipeline and contribution, not click volume. Competitor campaigns can be expensive and low-converting, yet one high-value enterprise deal may justify the cost; the business case must be evidenced.

```mermaid
flowchart TD
 A["Competitor query"] --> B{"Policy and legal review passed?"}
 B -->|No| C["Do not launch"]
 B -->|Yes| D{"Truthful comparison and relevant page?"}
 D -->|No| C
 D -->|Yes| E["Run controlled test"]
 E --> F["Measure qualified outcomes"]
 F --> G{"Incremental economics work?"}
 G -->|Yes| H["Scale carefully"]
 G -->|No| I["Pause or redesign"]
 classDef decision fill:#FFF0CC,stroke:#B78121,color:#573A08
 classDef action fill:#DDF4E4,stroke:#398454,color:#163D27
 class A,B,D,F,G decision
 class C,E,H,I action
```

## 14. Shopping ads

Shopping ads present product information such as image, title, price, store details, and eligible attributes. Product data is usually supplied through a feed connected to Merchant Center. The feed is part of the advertising system: title, description, category, image, price, availability, identifiers, shipping, and landing-page consistency influence eligibility and relevance.

A useful title communicates product type and important attributes; a vague model name gives less information. Keep product data synchronised with the website. A mismatch in price, availability, or shipping can damage trust and eligibility. Diagnose low impressions by checking feed eligibility and demand; low clicks by checking image, title, price, and relevance; high clicks but low purchases by checking product page, shipping, stock, reviews, and checkout. Revenue-only optimisation can favour low-margin products, so incorporate margin or contribution value where supported.

```mermaid
flowchart LR
 A["Product catalogue"] --> B["Feed"]
 B --> C["Merchant Center"]
 C --> D["Data / policy checks"]
 D --> E["Eligible products"]
 E --> F["Shopping auction"]
 F --> G["Product page"]
 G --> H["Purchase and value"]
 H --> I["Feed and campaign improvement"]
 I --> B
 classDef data fill:#DCEBFF,stroke:#3973B9,color:#16324F
 classDef platform fill:#E8E1FF,stroke:#7052B8,color:#30205A
 classDef outcome fill:#DDF4E4,stroke:#398454,color:#163D27
 class A,B,C,D,E data
 class F platform
 class G,H,I outcome
```

## 15. Performance Max

Performance Max is a goal-based campaign type designed to access eligible Google inventory across multiple channels from one campaign. It uses advertiser assets, audience signals, product data where relevant, conversion goals, and automated optimisation. It can broaden reach, but its automation can make diagnosis harder than a tightly controlled Search structure.

The advertiser still needs to define conversion goals and values, budget, asset groups, product feed, URL settings, audience signals, and available exclusions. Feature availability and reporting evolve. Be cautious when conversion tracking is weak, brand traffic is not understood, strict query control is required, creative is poor, or feeds are inaccurate.

Evaluate it against a clear question: incremental conversions, new customers, incremental revenue, or total efficiency. Do not compare campaign types using only platform-reported conversions when they may reach overlapping users or claim credit differently. Use controlled experiments or geographic tests where practical.

```mermaid
flowchart TD
 A["Define business goal"] --> B["Validate conversion signals"]
 B --> C["Assets, feed and audience signals"]
 C --> D["Automated delivery"]
 D --> E["Inspect available insights"]
 E --> F["Validate CRM / revenue"]
 F --> G{"Incremental business value?"}
 G -->|Yes| H["Maintain or scale"]
 G -->|Unclear / no| I["Investigate overlap and quality"]
 I --> J["Revise or run controlled test"]
 J --> F
 classDef setup fill:#DCEBFF,stroke:#3973B9,color:#16324F
 classDef delivery fill:#E8E1FF,stroke:#7052B8,color:#30205A
 classDef outcome fill:#DDF4E4,stroke:#398454,color:#163D27
 class A,B,C setup
 class D,E delivery
 class F,G,H,I,J outcome
```

## 16. Display campaigns

Display campaigns use visual ads across eligible websites, apps, and other inventory. Unlike Search, they are not generally triggered by an explicit search query. They can support awareness, consideration, and remarketing, but the intent signal is usually less direct. Do not judge a display click against a high-intent search click using identical expectations.

Control audience and contextual targeting, placement suitability, creative formats, geography, language, frequency where available, and conversion measurement. Review placements and exclude irrelevant environments when evidence supports it. Cheap impressions are not useful if they generate accidental clicks or appear in unsuitable contexts. Evaluate reach, attention, assisted outcomes, and incremental lift where possible, while keeping brand-safety and privacy requirements in view.

```mermaid
flowchart TD
 A["Objective"] --> B["Audience / context"]
 B --> C["Creative and placement"]
 C --> D["Impression"]
 D --> E["Attention / interaction"]
 E --> F["Site visit or later search"]
 F --> G["Conversion measurement"]
 G --> H["Incrementality review"]
 classDef plan fill:#DCEBFF,stroke:#3973B9,color:#16324F
 classDef delivery fill:#E8E1FF,stroke:#7052B8,color:#30205A
 classDef measure fill:#DDF4E4,stroke:#398454,color:#163D27
 class A,B plan
 class C,D,E delivery
 class F,G,H measure
```

## 17. YouTube advertising

YouTube advertising is video-led and can support reach, consideration, demand creation, remarketing, and conversion goals. It is not simply another search campaign. A viewer is in a different behavioural context from someone actively searching for a solution. Creative must earn attention before it can communicate the offer.

A useful sequence is opening hook, problem or desire, product demonstration or story, proof, and next action. Make the first seconds relevant to the intended audience. Use captions, clear visual hierarchy, and sound-off comprehension where appropriate. Create multiple concepts rather than many edits of one idea. Evaluate reach and attention alongside downstream business outcomes. Video may contribute before a later search or direct visit, but that contribution should be tested rather than assumed.

```mermaid
flowchart TD
 A["Audience and objective"] --> B["Opening hook"]
 B --> C["Problem / desire"]
 C --> D["Demonstration or story"]
 D --> E["Proof"]
 E --> F["Next action"]
 F --> G["Destination"]
 G --> H["Attention and business measurement"]
 H --> B
 classDef strategy fill:#DCEBFF,stroke:#3973B9,color:#16324F
 classDef creative fill:#E8E1FF,stroke:#7052B8,color:#30205A
 classDef outcome fill:#DDF4E4,stroke:#398454,color:#163D27
 class A strategy
 class B,C,D,E,F creative
 class G,H outcome
```

## 18. Remarketing

Remarketing reaches eligible people who previously interacted with a business, subject to consent, privacy requirements, platform policies, and available audience features. Segment by behaviour and recency where permitted: category visitors, product viewers, pricing visitors, cart abandoners, demo visitors, and existing customers. Each group has a different question. A category visitor may need education; a pricing visitor may need proof; a checkout abandoner may need friction removed.

A previous visit does not prove purchase intent. Use frequency controls where available, exclude converted users from irrelevant acquisition messages, and avoid sensitive-category targeting or unlawful data use. Remarketing often looks efficient because it targets people already inclined to return. Measure whether it creates incremental conversions rather than assuming every attributed conversion was caused by the ad.

```mermaid
flowchart TD
 A["Eligible prior interaction"] --> B{"Behaviour"}
 B --> C["Category view"]
 B --> D["Pricing / product view"]
 B --> E["Checkout / demo start"]
 C --> F["Educate"]
 D --> G["Proof and objections"]
 E --> H["Remove final friction"]
 F --> I["Frequency / recency controls"]
 G --> I
 H --> I
 I --> J["Conversion or audience expiry"]
 classDef behaviour fill:#DCEBFF,stroke:#3973B9,color:#16324F
 classDef message fill:#E8E1FF,stroke:#7052B8,color:#30205A
 classDef control fill:#DDF4E4,stroke:#398454,color:#163D27
 class A,B,C,D,E behaviour
 class F,G,H message
 class I,J control
```

## 19. Search impression share

Search impression share estimates the percentage of eligible impressions received. Related metrics include lost impression share due to budget or rank, top impression share, and absolute top impression share. Availability and exact labels can vary by campaign type. These metrics help diagnose how much eligible opportunity the account captures and why it may be missing.

Low impression share is not automatically a problem. If lost share is due to budget, check whether additional impressions are profitable at the margin. If due to rank, review bids, relevance, assets, and landing-page experience. If neither explains the gap, inspect eligibility, targeting, and demand. A 100% share is not a universal goal: the remaining impressions may be expensive or low quality. The useful question is whether the next unit of spend creates acceptable incremental value.

```mermaid
flowchart TD
 A["Impression share below goal"] --> B{"Lost to budget?"}
 B -->|Yes| C["Check marginal economics"]
 B -->|No| D{"Lost to rank?"}
 D -->|Yes| E["Review bid, relevance and page"]
 D -->|No| F["Check eligibility and demand"]
 C --> G{"More impressions profitable?"}
 G -->|Yes| H["Increase budget in steps"]
 G -->|No| I["Prioritise stronger queries"]
 classDef diag fill:#FFF0CC,stroke:#B78121,color:#573A08
 classDef action fill:#DDF4E4,stroke:#398454,color:#163D27
 class A,B,D,G diag
 class C,E,F,H,I action
```

## 20. Search term analysis

Search-term analysis examines queries that triggered ads and asks what they reveal about intent, relevance, language, and business outcomes. It is not merely a negative-keyword exercise. Queries can expose new use cases, customer vocabulary, competitor comparisons, research questions, misunderstandings about the offer, product gaps, and content opportunities.

Classify queries by intent and relevance, then connect them to conversion quality. A query with no conversion may still be valuable if it is early in a long journey; a query with many form fills may be poor if leads are unqualified. Some queries are not reported because of privacy thresholds and reporting limits, so the visible report is not a complete census. Combine search-term evidence with sales notes, customer interviews, product analytics, and support conversations.

```mermaid
flowchart TD
 A["Search-term report"] --> B["Clean and group"]
 B --> C["Classify intent"]
 C --> D{"Relevant?"}
 D -->|No| E["Consider negative"]
 D -->|Yes| F{"Business outcome?"}
 F -->|Yes| G["Assess quality and value"]
 F -->|No| H["Assess opportunity and page fit"]
 G --> I["Promote useful themes"]
 H --> J["Test content or message"]
 I --> K["Update strategy"]
 J --> K
 classDef data fill:#DCEBFF,stroke:#3973B9,color:#16324F
 classDef decision fill:#FFF0CC,stroke:#B78121,color:#573A08
 classDef action fill:#DDF4E4,stroke:#398454,color:#163D27
 class A,B,C data
 class D,F decision
 class E,G,H,I,J,K action
```

## 21. Search campaign optimization

Optimisation is a repeatable cycle: identify the business outcome below target, locate the largest constraint, form a hypothesis, make a controlled change, and evaluate the result with guardrails. Diagnose in order: measurement, query quality, auction competitiveness, ad relevance, landing-page conversion, lead or order quality, and realised revenue or margin.

If impressions are low, investigate demand, targeting, eligibility, and impression share. If impressions are high but CTR is low, inspect search terms, offer competitiveness, and creative. If CTR is high but conversion rate is low, inspect the promise-to-page match and user experience. If leads are high but qualified leads are low, inspect query intent and qualification. If ROAS is high but profit is low, inspect margin, refunds, discounting, and attribution.

Avoid random daily changes. A broken URL should be fixed immediately; a bid strategy should not be changed because of one bad afternoon. Set an observation period appropriate to conversion delay and volume. Log the change, hypothesis, owner, primary metric, guardrail, and review date.

```mermaid
flowchart TD
 A["Outcome below target"] --> B["Measurement"]
 B --> C["Query quality"]
 C --> D["Auction competitiveness"]
 D --> E["Ad relevance"]
 E --> F["Landing-page conversion"]
 F --> G["Lead / order quality"]
 G --> H["Revenue and margin"]
 H --> I["Choose largest constraint"]
 I --> J["Controlled test"]
 J --> K["Evaluate result"]
 K --> A
 classDef diagnose fill:#DCEBFF,stroke:#3973B9,color:#16324F
 classDef test fill:#DDF4E4,stroke:#398454,color:#163D27
 class A,B,C,D,E,F,G,H,I diagnose
 class J,K test
```

## 22. Conversion tracking

Conversion tracking records actions that matter to the business: purchases, qualified leads, demo bookings, calls, subscriptions, or offline sales. The key decision is not which tag to install; it is what counts as a conversion. A page view or button click may be useful as a diagnostic micro-conversion, but should not automatically be a primary bidding goal.

Design a conversion hierarchy from click to interaction, micro-conversion, lead or transaction, qualified lead or fulfilled order, and finally revenue or margin. Define the event, owner, primary or secondary status, value, deduplication logic, consent requirements, and validation process. Test across browsers and devices. Reconcile platform conversions with analytics, CRM, and transaction records.

For lead generation, imagine 100 form submissions, 30 qualified leads, 12 opportunities, and 3 customers. If bidding optimises only to form submissions, the platform may find people who submit forms cheaply. Where data quality, identifiers, consent, and CRM process allow, feeding qualified stages or offline outcomes back can align optimisation more closely with business value.

```mermaid
flowchart TD
 A["Ad interaction"] --> B["Website / app event"]
 B --> C["Micro-conversion"]
 C --> D["Lead / transaction"]
 D --> E["Qualified lead / fulfilled order"]
 E --> F["Revenue and margin"]
 F --> G["Value signal for optimisation"]
 classDef event fill:#DCEBFF,stroke:#3973B9,color:#16324F
 classDef business fill:#DDF4E4,stroke:#398454,color:#163D27
 class A,B,C event
 class D,E,F,G business
```

## 23. Search attribution

Attribution assigns credit for a conversion across recorded marketing touchpoints. Models can include last click, first click, linear, position-based, and data-driven approaches. Product defaults and model availability change, so verify current documentation. Attribution is a model of observed paths, not proof that an ad caused the sale.

Incrementality asks a different question: what additional outcome happened because the advertising ran? A branded search ad may receive last-click credit for a sale that would have occurred through the organic result. A remarketing campaign may look highly efficient because it targets people already inclined to return. Controlled experiments, geographic holdouts, audience holdouts where supported, and carefully designed time-based tests can help estimate lift. Simple before-and-after comparisons are weak when seasonality, pricing, competitors, or other channels change simultaneously.

Use platform reporting for delivery diagnosis, analytics for on-site behaviour, CRM or commerce records for qualified outcomes and revenue, experiments for causal lift where feasible, and finance data for margin and payback.

```mermaid
flowchart LR
 A["Observed customer journey"] --> B["Touchpoints"]
 B --> C["Attribution model"]
 C --> D["Assigned channel credit"]
 A --> E["Counterfactual"]
 E --> F["Would conversion happen without ads?"]
 F --> G["Incrementality estimate"]
 classDef observed fill:#DCEBFF,stroke:#3973B9,color:#16324F
 classDef causal fill:#DDF4E4,stroke:#398454,color:#163D27
 class A,B,C,D observed
 class E,F,G causal
```

## 24. Microsoft Advertising

Microsoft Advertising offers paid search and other advertising inventory across Microsoft's eligible network and partners. It can add reach beyond Google, depending on market, audience, and query behaviour. Do not assume a Google campaign will perform identically after import. Volume, competition, CPC, device mix, audience composition, and match behaviour may differ.

Start with campaigns whose economics are stable. Review supported campaign types, keyword and match behaviour, location, language, device, conversion goals, tracking templates, URLs, negative lists, and policy requirements. Launch with a separate controlled budget and compare qualified outcomes and marginal CPA. The objective is incremental demand, not duplication for its own sake.

```mermaid
flowchart TD
 A["Stable search economics"] --> B["Identify expansion campaigns"]
 B --> C["Assess Microsoft opportunity"]
 C --> D["Import / rebuild and validate"]
 D --> E["Controlled launch"]
 E --> F["Compare qualified outcomes"]
 F --> G{"Incremental value?"}
 G -->|Yes| H["Expand"]
 G -->|No| I["Refine or stop"]
 classDef setup fill:#DCEBFF,stroke:#3973B9,color:#16324F
 classDef test fill:#E8E1FF,stroke:#7052B8,color:#30205A
 classDef result fill:#DDF4E4,stroke:#398454,color:#163D27
 class A,B,C,D setup
 class E,F test
 class G,H,I result
```

## 25. Search forecasting

Forecasting estimates possible outcomes under explicit assumptions. It is a decision tool, not a promise. Model eligible impressions, expected impression share, CTR, clicks, CPC, spend, landing-page conversion rate, qualification rate, close rate, customer value, gross profit, conversion delay, and payback.

Equations:
`Impressions = Eligible impressions × Impression share`
`Clicks = Impressions × CTR`
`Spend = Clicks × Average CPC`
`Leads = Clicks × Landing-page conversion rate`
`Qualified leads = Leads × Qualification rate`
`Customers = Qualified leads × Close rate`
`Gross profit = Customers × Gross profit per customer`
`Contribution before other costs = Gross profit − Ad spend`

Build conservative, base, and upside scenarios. Make every input visible and replace assumptions with account, market, CRM, and sales data as it becomes available. Fractional customers are expected values across repeated periods, not literal partial people. Test sensitivity: if qualification rate changes from 20% to 50%, does the business case change more than it would from a small CPC reduction? Better data about the largest driver may be more valuable than another round of bid tweaks.

```mermaid
flowchart TD
 A["Market demand"] --> B["Eligible impressions"]
 B --> C["Impression share"]
 C --> D["Impressions"]
 D --> E["CTR and clicks"]
 E --> F["CPC and spend"]
 E --> G["Conversion rate"]
 G --> H["Leads / orders"]
 H --> I["Qualification / fulfilment"]
 I --> J["Customers and value"]
 J --> K["Contribution and payback"]
 classDef demand fill:#DCEBFF,stroke:#3973B9,color:#16324F
 classDef media fill:#E8E1FF,stroke:#7052B8,color:#30205A
 classDef business fill:#DDF4E4,stroke:#398454,color:#163D27
 class A,B,C demand
 class D,E,F media
 class G,H,I,J,K business
```


# Search Intelligence: the operating layer

Paid search produces a stream of evidence about customer language, problems, alternatives, urgency, and product expectations. Treat the account as a listening system, not only a media dashboard. Search terms, auction insights, organic query data, sales notes, support conversations, and product analytics can be combined into a more complete picture. Search data is biased toward people who use search and toward the queries the platform reports; it is not a representative survey of the whole market.

```mermaid
flowchart LR
 A["Search terms"] --> E["Query intelligence"]
 B["Auction insights"] --> E
 C["Organic query data"] --> E
 D["CRM and sales notes"] --> E
 E --> F["Intent and language clusters"]
 F --> G["Product / positioning"]
 F --> H["Content / SEO"]
 F --> I["Campaign / landing-page changes"]
 G --> J["Business decisions"]
 H --> J
 I --> J
 J --> K["New evidence"]
 K --> E
 classDef source fill:#DCEBFF,stroke:#3973B9,color:#16324F
 classDef intelligence fill:#E8E1FF,stroke:#7052B8,color:#30205A
 classDef action fill:#DDF4E4,stroke:#398454,color:#163D27
 class A,B,C,D source
 class E,F intelligence
 class G,H,I,J,K action
```

## Account audit

An audit should end with prioritised decisions, not a spreadsheet of observations. Review business economics, campaign structure, query eligibility, creative, landing pages, bidding, budget, measurement, attribution, policy, and governance. For every finding, record evidence, business impact, confidence, effort, owner, and next action.

<details>
<summary><strong>Strategy and economics audit</strong></summary>

- [ ] Objective and ideal customer are explicit.
- [ ] Serviceable geography and sales capacity are defined.
- [ ] Target CPA or ROAS is connected to unit economics.
- [ ] Brand and non-brand performance are separated.
- [ ] Campaign goals reflect qualified outcomes.
- [ ] Budget allocation reflects marginal opportunity.
- [ ] Competitor activity is interpreted cautiously.

</details>

<details>
<summary><strong>Structure and query audit</strong></summary>

- [ ] Campaigns reflect meaningful control boundaries.
- [ ] Naming is consistent and readable.
- [ ] Match types are used intentionally.
- [ ] Negative keywords are reviewed for overblocking.
- [ ] Location and language settings match service coverage.
- [ ] Search-term reporting limitations are understood.
- [ ] Query themes are connected to landing pages.

</details>

<details>
<summary><strong>Creative and landing-page audit</strong></summary>

- [ ] Ad promises match the destination.
- [ ] RSA assets are meaningfully different.
- [ ] Claims are accurate and substantiated.
- [ ] Pages answer the query and clarify the next step.
- [ ] Mobile experience and forms are tested.
- [ ] Product and pricing information is current.
- [ ] Competitor comparison pages are fair and factual.

</details>

<details>
<summary><strong>Measurement and operations audit</strong></summary>

- [ ] Primary and secondary conversions are defined.
- [ ] Events are validated and deduplicated.
- [ ] Values represent business value where possible.
- [ ] CRM or commerce outcomes are reconciled.
- [ ] Attribution is not presented as causal proof.
- [ ] Access is role-based and multi-factor authentication is used.
- [ ] Significant changes are logged with a hypothesis.
- [ ] Incident and rollback processes exist.

</details>

## Prioritisation model

Use a simple score to triage issues:

`Priority score = (Expected impact × Confidence) / Effort`

Score each input consistently, for example from 1 to 5. It is a decision aid, not an objective truth. A tracking defect, policy issue, or broken destination may require immediate action even if a numerical score looks modest.

| | Low effort | High effort |
|---|---|---|
| High impact | Fix tracking, broken URLs, major irrelevant query patterns | Rebuild landing page, feed, or conversion architecture |
| Low impact | Batch naming cleanup and minor copy fixes | Defer low-value redesigns and tiny bid changes |

## Experiment design

A useful experiment answers one decision question. Examples: does a product-specific page improve qualified lead rate? Does broader matching add incremental qualified volume? Does a new offer improve contribution per click? Does Microsoft Advertising add incremental reach? Define the primary metric and guardrails before launch.

```mermaid
flowchart TD
 A["Decision question"] --> B["Hypothesis"]
 B --> C["Primary outcome"]
 C --> D["Guardrails"]
 D --> E["Test method and sample"]
 E --> F["Run without uncontrolled changes"]
 F --> G["Check data quality"]
 G --> H["Analyse uncertainty"]
 H --> I{"Decision supported?"}
 I -->|Yes| J["Implement and monitor"]
 I -->|No| K["Reject, revise, or learn more"]
 classDef design fill:#DCEBFF,stroke:#3973B9,color:#16324F
 classDef test fill:#E8E1FF,stroke:#7052B8,color:#30205A
 classDef result fill:#DDF4E4,stroke:#398454,color:#163D27
 class A,B,C,D,E design
 class F,G,H test
 class I,J,K result
```

| Experiment field | Example |
|---|---|
| Question | Does a product-specific landing page improve qualified lead rate? |
| Hypothesis | Better query-to-page relevance increases qualified leads per click |
| Control | Existing category page |
| Variant | Product-specific page |
| Primary metric | Qualified leads per click |
| Guardrails | Spend, raw lead volume, sales acceptance, page speed |
| Decision rule | Set before launch; account for conversion delay and sample size |
| Owner | Campaign and landing-page owners |

## Operating cadence

| Cadence | Work | Output |
|---|---|---|
| Daily | Spend anomalies, disapprovals, broken URLs, tracking alerts | Incident log and urgent fixes |
| Weekly | Search terms, pacing, conversion quality, experiment checks | Optimisation backlog |
| Monthly | Budget allocation, economics, CRM reconciliation | Investment review |
| Quarterly | Strategy, structure, incrementality, market opportunity | Strategic account plan |
| After major change | Tracking, feed, page, policy and URL validation | Change verification |

Every significant change should record the owner, date, what changed, why, expected result, primary metric, guardrail, review date, actual result, and decision. Avoid changing bids, budgets, conversion actions, and landing pages simultaneously unless an urgent correction requires it. Keep a rollback path for major changes.

# Practical toolkit

## Campaign launch checklist

- [ ] Business objective and unit economics documented.
- [ ] Ideal customer, market, language, and geography confirmed.
- [ ] Campaign structure and naming reviewed.
- [ ] Keywords and match types checked.
- [ ] Negative lists reviewed for accidental overblocking.
- [ ] Ads and assets checked for relevance and policy compliance.
- [ ] Landing pages tested on desktop and mobile.
- [ ] Conversion actions validated and deduplicated.
- [ ] Consent and privacy requirements reviewed.
- [ ] Budget and bidding strategy approved.
- [ ] Tracking parameters and URLs checked.
- [ ] CRM or commerce reconciliation plan defined.
- [ ] Experiment log and owners assigned.

## Search-term review template

```text
Review date:
Account:
Campaign:
Date range:

1. Highest-spend irrelevant queries:
2. Queries producing qualified conversions:
3. New commercial-intent themes:
4. Competitor and comparison searches:
5. Research-stage queries:
6. Potential negative keywords:
7. New keyword or ad-group opportunities:
8. Landing-page opportunities:
9. Product or positioning insights:
10. Actions, owners, and review dates:
```

## Weekly report template

| Metric | This period | Previous period | Change | Interpretation |
|---|---:|---:|---:|---|
| Spend | — | — | — | Pacing and investment |
| Impressions | — | — | — | Eligible demand captured |
| Clicks | — | — | — | Traffic volume |
| CTR | — | — | — | Relevance signal |
| Average CPC | — | — | — | Auction cost |
| Platform conversions | — | — | — | Platform-defined events |
| Qualified conversions | — | — | — | Business quality |
| Cost per qualified lead | — | — | — | Acquisition efficiency |
| Revenue / conversion value | — | — | — | Reported value |
| Gross profit | — | — | — | Economic outcome |
| Impression share | — | — | — | Captured eligible opportunity |

Keep platform-reported and CRM-verified values in separate columns. Do not fill missing data with estimates without labelling them.

## Core formulas

```text
CTR = Clicks / Impressions
Average CPC = Ad spend / Clicks
Conversion rate = Conversions / Clicks
CPA = Ad spend / Conversions
Cost per qualified lead = Ad spend / Qualified leads
ROAS = Conversion value / Ad spend
Search impression share = Impressions received / Estimated eligible impressions
Lead qualification rate = Qualified leads / Total leads
Lead-to-customer rate = Customers / Leads
Contribution after media = Gross profit from acquired customers − Ad spend
```

Label the denominator. Conversion rate can mean conversions divided by clicks, sessions, or users depending on the reporting system.

## Knowledge check

<details>
<summary><strong>Questions 1–10: foundations and architecture</strong></summary>

1. What is the difference between a keyword and a search term?
2. Why should brand and non-brand results be reported separately?
3. What business differences justify separate campaigns?
4. Why is “bid more to get position one” incomplete?
5. What does Quality Score diagnose, and what does it not represent?
6. Why can broad match be useful and risky?
7. What is the purpose of negative keywords?
8. How can excessive segmentation damage an account?
9. What should an ad communicate beyond a product name?
10. Why should RSA assets be meaningfully different?

</details>

<details>
<summary><strong>Questions 11–20: bidding and campaign types</strong></summary>

11. Why is reliable conversion tracking a prerequisite for automated bidding?
12. How does value-based bidding differ from conversion-volume bidding?
13. Why is target CPA not a guaranteed CPA?
14. When are Shopping ads appropriate?
15. Why can Performance Max be harder to diagnose?
16. Why should Display and YouTube have different expectations from high-intent Search?
17. What risks come from remarketing without frequency and audience controls?
18. What does lost impression share due to budget indicate?
19. Why is 100% impression share not always a sensible goal?
20. What can search-term analysis reveal beyond exclusions?

</details>

<details>
<summary><strong>Questions 21–25: measurement and intelligence</strong></summary>

21. Why can a low cost per lead be misleading?
22. What is the difference between attribution and incrementality?
23. Why reconcile platform conversions with CRM or commerce data?
24. What makes a forecast different from a target?
25. Which assumptions should be stress-tested in a search forecast?

</details>

### Answer key

1. A keyword is the advertiser's targeting input; a search term is the user's query.
2. Brand demand often reflects existing awareness and can inflate blended acquisition performance.
3. Different objectives, budgets, geographies, margins, conversion values, or landing-page needs.
4. Ad Rank also considers quality, thresholds, competition, context, and asset impact.
5. It diagnoses expected CTR, ad relevance, and landing-page experience; it is not the complete auction formula or a business KPI.
6. It can discover related demand but may reach commercially irrelevant searches.
7. To prevent ads showing for unwanted searches.
8. It fragments data and increases maintenance without necessarily adding useful control.
9. Relevance, value, proof, differentiation, and a suitable action.
10. Meaningful variety gives the system alternatives to combine and test.
11. Automation optimises toward the signal it receives, whether or not that signal represents business value.
12. Conversion bidding seeks volume; value bidding seeks conversion value.
13. It is an average target for an automated system, not a fixed price for every conversion.
14. When product attributes, image, price, availability, and catalogue data are central to buying.
15. Delivery spans more inventory with greater automation and less direct query-level control.
16. Audience context and intent differ; awareness and attention can precede a later conversion.
17. Repetition, wasted spend, poor experience, and privacy or policy risk.
18. The campaign may have been eligible for more impressions but was constrained by budget.
19. Remaining impressions may be too expensive or low quality.
20. Customer language, use cases, alternatives, product gaps, and content opportunities.
21. Cheap leads may be unqualified and never become customers.
22. Attribution allocates credit across observed touchpoints; incrementality estimates additional outcomes caused by advertising.
23. Events may be duplicated, misconfigured, delayed, or disconnected from business quality.
24. A forecast estimates outcomes under assumptions; a target is an intended outcome.
25. CPC, impression share, CTR, conversion rate, qualification, close rate, value, and conversion delay.

# Capstone: build a search acquisition system

A fictional B2B software company sells workforce and payroll management software to businesses in India. It has a monthly paid-search budget of ₹3,00,000. It receives demo requests and pricing enquiries, but sales reports that many leads are students, job seekers, and very small businesses outside the ideal customer profile.

Create a practical acquisition system that captures valuable demand while protecting the budget.

### Deliverables

1. Business and demand brief: ideal customer, buying triggers, geography, sales process, and unit economics.
2. Campaign architecture: brand, non-brand, competitor, and segment campaigns only where independent control is justified.
3. Keyword map: intent, ad group, message, and landing page.
4. Negative keyword strategy: starter exclusions and scope rationale.
5. Ad portfolio: RSA assets with distinct benefits, proof, and CTAs.
6. Bidding and budget plan: strategy, conversion requirements, allocation, and guardrails.
7. Measurement plan: primary and secondary conversions, CRM stages, deduplication, and value feedback.
8. Conservative, base, and upside forecast with explicit assumptions.
9. Two experiments with decision rules.
10. Operating dashboard covering spend, qualified outcomes, contribution, impression share, and search-term insights.
11. Intelligence memo explaining product, positioning, and content opportunities.
12. A 90-day implementation plan.

### Evaluation rubric

| Dimension | Weight | Evidence of strong work |
|---|---:|---|
| Business economics | 15% | Investment connected to customer value and margin |
| Architecture | 10% | Structure reflects real control boundaries |
| Query strategy | 15% | Intent understood; irrelevant demand controlled |
| Ads and pages | 10% | Promise, proof, and destination aligned |
| Bidding and budget | 10% | Strategy fits data maturity and economics |
| Measurement | 15% | Quality and revenue can be validated |
| Forecast and tests | 10% | Assumptions explicit; experiments decision-oriented |
| Intelligence and operations | 15% | Search data informs business decisions |

## 90-day programme

```mermaid
flowchart LR
 A["Days 1–15<br/>Economics and measurement"] --> B["Days 16–30<br/>Architecture and launch"]
 B --> C["Days 31–45<br/>Query quality control"]
 C --> D["Days 46–60<br/>Page and bidding tests"]
 D --> E["Days 61–75<br/>CRM and value optimisation"]
 E --> F["Days 76–90<br/>Incrementality and scale decision"]
 classDef phase1 fill:#DCEBFF,stroke:#3973B9,color:#16324F
 classDef phase2 fill:#E8E1FF,stroke:#7052B8,color:#30205A
 classDef phase3 fill:#DDF4E4,stroke:#398454,color:#163D27
 class A,B phase1
 class C,D phase2
 class E,F phase3
```

| Period | Work | Exit criteria |
|---|---|---|
| Days 1–15 | Unit economics, audience, conversion design, analytics and CRM | Tracking tested; target economics documented |
| Days 16–30 | Architecture, keyword map, ads, landing pages, controlled launch | Campaigns approved and monitored |
| Days 31–45 | Search-term review, exclusions, intent analysis | Major irrelevant traffic patterns addressed |
| Days 46–60 | Landing-page, creative, and bidding experiments | Evidence on largest conversion constraint |
| Days 61–75 | Qualified-lead feedback, values, sales reconciliation | Signals better reflect business quality |
| Days 76–90 | Incrementality, expansion, budget decision | Scale, maintain, redesign, or stop decision |

# Further reading and official documentation

Platform interfaces, policies, and feature availability change. Use official documentation for current settings and eligibility.

- [Google Ads Help](https://support.google.com/google-ads/)
- [About the Google Ads auction](https://support.google.com/google-ads/answer/142918)
- [Keyword matching options](https://support.google.com/google-ads/answer/7478529)
- [Negative keywords](https://support.google.com/google-ads/answer/2453972)
- [Responsive search ads](https://support.google.com/google-ads/answer/7684791)
- [Quality Score](https://support.google.com/google-ads/answer/6167118)
- [Smart Bidding](https://support.google.com/google-ads/answer/7065882)
- [Performance Max](https://support.google.com/google-ads/answer/10724817)
- [Shopping ads](https://support.google.com/google-ads/answer/2454022)
- [Conversion measurement](https://support.google.com/google-ads/answer/1722022)
- [Google Ads attribution](https://support.google.com/google-ads/answer/6259715)
- [Microsoft Advertising Help](https://help.ads.microsoft.com/)

---

## Final operating principle

Search advertising is not a contest to buy the most clicks, occupy the most positions, or make a dashboard look efficient. It is a system for finding valuable demand, making a relevant promise, converting attention into a business outcome, and learning from every interaction.

The strongest search operators understand the auction, but do not stop at the auction. They understand the customer, offer, sales process, economics, and data quality behind the reported result. They know when to automate, when to add control, when to scale, and when the evidence says to stop.

**Buy demand only when you can explain what it is worth, how you will measure it, and why the next dollar belongs in the system.**
