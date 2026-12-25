# 24. Paid Advertising Platforms

Paid advertising is the business of buying access to attention, intent, inventory and distribution. Platforms are the interfaces through which that buying happens. Understanding them means knowing more than where the campaign button sits. It means understanding the demand a platform can reach, the inventory it controls, the signals its auction uses, what it can measure, what it cannot see, and what happens to business economics when its automation makes a decision.

A marketer who can launch an ad in ten platforms is not necessarily a good media buyer. A marketer who understands why a platform is the right place to spend, what it is optimising for, how its delivery system learns, and how to judge the quality of the resulting customers is much closer.

This discipline maps the major advertising platforms and the infrastructure underneath them. It is platform-aware but not platform-dependent. Interfaces, campaign names, placements, minimum budgets and policies change. The operating principles—intent, inventory, auction mechanics, measurement, creative-market fit and unit economics—are more durable.

## How to use this discipline

Work through the material in sequence. First understand platform selection and the differences between platform families. Then study the major ecosystems, their commercial role and failure modes. Finally, connect them through measurement, economics and governance.

Features and policies are not static. Treat campaign types and formats as a map, not a promise that every feature is available in every country, account, category or date. Verify current availability in the platform's own documentation before launching.

<details>
<summary><strong>Learning outcomes</strong></summary>

By the end, you should be able to explain the difference between an advertising platform, an ad account, a campaign manager, an exchange, a DSP, an SSP and a retail media network; select platforms based on customer behaviour and economics; understand automated campaign types; evaluate platform-reported results without confusing attribution with incrementality; and build cross-platform measurement and governance.
</details>

# Part I — The operating model behind advertising platforms

## 1. The platform is not the strategy

An advertising platform is a distribution and transaction system. It gives an advertiser access to some combination of audience, intent, content, placements, data, measurement and automated optimisation. It does not create a strong offer, fix a weak product, make a confusing landing page persuasive, or turn an unqualified lead into revenue.

A platform can be excellent at finding people likely to click and still be poor at finding people who will become profitable customers. It can report a low cost per lead while sending sales a pile of people who never answer the phone. It can report high ROAS while claiming credit for customers who would have purchased anyway.

That is why platform evaluation starts with the business problem, not the feature list.

Consider three situations. Someone searching for an emergency plumber has an immediate problem and is likely to compare providers. Search can intercept existing intent. Someone scrolling short-form video may not be shopping for skincare; a creator-style demonstration can make the product and use case salient. Social video can create demand. Someone searching a marketplace for a specific headphone model is already close to transaction. Marketplace placements can influence which product gets considered.

These are different demand situations. Putting the same campaign structure, creative and success metric across all three is a category error.

### The demand-state model

| Demand state | Customer situation | Potential platform environments | Primary job |
|---|---|---|---|
| Problem unaware | Has not recognised a need | Social video, creator content, CTV, broad display | Create attention and recognition |
| Problem aware | Recognises a problem, exploring solutions | Social, YouTube, Reddit, Pinterest, native | Educate and shape consideration |
| Solution aware | Knows solution categories | Search, comparison content, review communities | Build preference |
| Product aware | Comparing brands or products | Search, Shopping, marketplaces, retargeting | Capture and convert intent |
| Purchase ready | Close to transaction | Search, marketplace sponsored placements | Remove friction and close |
| Existing customer | Already purchased or subscribed | CRM audiences, retail media, social, app ads | Retain, cross-sell, reactivate |

This is a thinking tool, not a rigid funnel. People move backwards, skip stages, research on one device and purchase on another. A B2B buyer may see a LinkedIn ad, search the company, read a Reddit thread, ask a colleague and return through direct traffic. The final click is only the last observable step in a longer journey.

```mermaid
flowchart TD
 A["Business objective"]:::navy --> B["Customer and demand state"]:::blue
 B --> C["Platform environment"]:::purple
 C --> D["Inventory and audience access"]:::teal
 D --> E["Creative, offer and landing experience"]:::orange
 E --> F["Conversion signal and measurement"]:::green
 F --> G["Business outcome: revenue, margin, retention"]:::navy
 G --> H["Incrementality and learning"]:::blue
 H --> B
 classDef navy fill:#183153,color:#fff,stroke:#183153
 classDef blue fill:#dbeafe,color:#172554,stroke:#2563eb
 classDef purple fill:#ede9fe,color:#3b0764,stroke:#7c3aed
 classDef teal fill:#ccfbf1,color:#134e4a,stroke:#0f766e
 classDef orange fill:#ffedd5,color:#7c2d12,stroke:#ea580c
 classDef green fill:#dcfce7,color:#14532d,stroke:#16a34a
```

The sequence matters. If the objective is unclear, platform selection becomes guesswork. If the conversion signal is wrong, automation learns the wrong behaviour. If the landing experience is poor, increasing traffic buys more expensive evidence that the page does not work.

## 2. Five platform families

Most paid media environments can be understood through five broad families. Real platforms overlap: Google is a search engine and video publisher; Meta is a social network and advertising network; Amazon is a marketplace and advertising business.

**Search and intent platforms** respond to an expressed query. The advantage is context: a search for “accounting software for a 20-person business” reveals more about the user's problem than a generic demographic profile. The limitation is finite search volume. Search captures demand; it does not always create a new category of demand.

**Social and discovery platforms** organise content, communities, creators and recommendations. Ads enter feeds, stories, short-form video, messaging surfaces and discovery experiences. The user may not be shopping, so the advertiser has to earn attention. Creative quality, cultural fit and repeated testing become central.

**Marketplace and retail media platforms** own or influence the shopping environment. Sponsored placements can appear close to product discovery and purchase. Their advantage is proximity to transaction data; the trade-off is dependence on retailer rules, reporting and fees.

**Professional and specialist community platforms** provide access to audiences organised around work, expertise, identity, topics or shared interests. LinkedIn and Reddit are different examples. A high CPC can be rational if the audience is qualified and contract value is large; it is not rational merely because the platform looks premium.

**Programmatic and open-web infrastructure** automates buying and selling digital inventory. DSPs help buyers access inventory; SSPs help publishers offer it; exchanges facilitate transactions. Programmatic can reach websites, apps, video and CTV. Its risks include opaque supply paths, invalid traffic, unsuitable placements, duplicated reach and measurement gaps.

## 3. The platform selection decision

A platform should earn budget by fitting a specific job. Before opening an ad account:

1. Define the business outcome: profitable sales, qualified pipeline, app activation, store visits, awareness or retention.
2. Describe buyer behaviour: where people search, browse, compare, watch, ask for advice or transact.
3. Identify demand state: capture existing intent or create new demand.
4. Check audience and inventory fit.
5. Check creative fit and the team's ability to produce assets consistently.
6. Check measurement feasibility.
7. Model economics after margin, fulfilment, sales effort, refunds and retention.
8. Run a controlled test with a clear learning question.

```mermaid
flowchart TD
 A["What outcome must change?"]:::navy --> B{"Is demand already expressed?"}:::gold
 B -->|Yes| C["Search or marketplace intent"]:::blue
 B -->|No / partly| D["Social, video, community, CTV"]:::purple
 C --> E{"Where does the customer transact?"}:::gold
 E -->|Marketplace| F["Retail media / marketplace ads"]:::teal
 E -->|Own site or app| G["Search, shopping, app or retargeting"]:::teal
 D --> H{"What context earns attention?"}:::gold
 H -->|Professional| I["LinkedIn / B2B inventory"]:::orange
 H -->|Creator / entertainment| J["TikTok / Instagram / YouTube"]:::orange
 H -->|Research / community| K["Reddit / Pinterest / native"]:::orange
 F --> L["Validate economics and measurement"]:::green
 G --> L
 I --> L
 J --> L
 K --> L
 L --> M["Test, measure, decide"]:::navy
 classDef navy fill:#183153,color:#fff,stroke:#183153
 classDef blue fill:#dbeafe,color:#172554,stroke:#2563eb
 classDef purple fill:#ede9fe,color:#3b0764,stroke:#7c3aed
 classDef teal fill:#ccfbf1,color:#134e4a,stroke:#0f766e
 classDef orange fill:#ffedd5,color:#7c2d12,stroke:#ea580c
 classDef green fill:#dcfce7,color:#14532d,stroke:#16a34a
 classDef gold fill:#fef3c7,color:#78350f,stroke:#d97706
```

Competitor presence is a clue, not proof of fit. A competitor may have different margins, stronger brand demand, better creative supply, more conversion history or a different customer lifetime value.

## 4. Auctions, optimisation and the black box

Many platforms allocate impressions through auctions. The advertiser chooses an objective, audience or targeting method, budget, bid strategy and creative. The platform predicts which ad is eligible and valuable for a particular opportunity. The exact auction design differs. Do not assume every platform simply awards an impression to the highest bidder; ad quality, predicted action rate, relevance, user experience and marketplace rules can matter.

Automation changes the marketer's job. Instead of manually selecting every audience and placement, the buyer increasingly supplies a clear conversion objective, reliable first-party and event data, differentiated creative, realistic budget constraints, business rules and measurement that distinguishes platform activity from business value.

Automation optimises against the objective and signals it receives. If you optimise for low-quality leads, it may become very efficient at finding low-quality leads. If conversion events are duplicated, it learns from fictional conversions. If conversion volume is low, learning may be unstable.

| Area | Advertiser's role | Platform's role |
|---|---|---|
| Objective | Define business outcome | Provide selectable optimisation goals |
| Budget | Set limits and allocation | Pace and distribute spend |
| Audience | Provide lists, signals and exclusions | Expand or prioritise delivery where permitted |
| Creative | Supply concepts, assets and claims | Assemble, rank or personalise assets |
| Placement | Choose exclusions and options | Select inventory in automated types |
| Bidding | Set strategy and constraints | Predict outcomes and adjust bids |
| Measurement | Define events and business outcomes | Report attributed conversions by its methodology |

The important question is not “How much control do I have?” It is “Which decisions am I delegating, what evidence does the system use, and how will I know whether the outcome is good?”

# Part II — Social and discovery advertising platforms

## 5. Meta Ads

Meta Ads is the advertising ecosystem spanning eligible Meta properties and placements. Facebook and Instagram are the most familiar surfaces; campaigns may also reach Messenger, Threads or the Audience Network depending on objective, account, market and placement eligibility.

Meta is relevant when a business needs consumer discovery, storytelling, creator-style creative, visual demonstration, lead generation or ecommerce. It is not restricted to impulse purchases. Complex products can work when creative explains the problem, creates trust and gives the user a credible next step. The journey may continue through a website, messaging conversation, webinar, call or CRM sequence.

Meta is often a demand-creation and demand-shaping environment. Users are usually consuming content rather than searching for the advertiser's product. The ad has to interrupt without feeling irrelevant. A strong opening, recognisable problem, proof, clear offer and low-friction next step matter.

For ecommerce, catalogue and product-feed capabilities can support dynamic product advertising. For lead generation, native forms can reduce friction, but the business must verify quality and follow-up speed. For app businesses, app promotion objectives can seek users likely to install or complete selected events, subject to available signals.

**What to manage:** business asset ownership and permissions; campaign objective; creative concepts; audience signals and exclusions; placement-specific creative; Pixel and, where appropriate, Conversions API implementation; event deduplication; consent-aware tracking; and CRM quality.

A common failure pattern is launching one campaign with one ad set and three near-identical creatives, then changing audience, budget, landing page and offer simultaneously when results weaken. The team cannot identify what caused the change. Test distinct creative concepts while keeping other variables stable, then investigate the landing page and offer separately.

## 6. Facebook Ads Manager

Meta Ads Manager is the operational interface used to build, manage and analyse campaigns. It is not a separate media channel from Meta Ads. Its familiar hierarchy is:

- **Campaign:** objective and, where applicable, campaign-level budget or buying settings.
- **Ad set:** audience, placements, schedule, optimisation and delivery settings.
- **Ad:** creative, copy, identity, destination and tracking.

Campaign types and automation features can change which controls appear at each level. Understand the logic rather than memorising screenshots from an old tutorial.

A sound workflow includes naming conventions, permissions, billing checks, event testing, draft review, pre-launch QA, daily anomaly checks, scheduled reporting and documented change history. Never make a personal login the only owner of a critical business ad account.

## 7. Facebook advertising

Facebook remains a distinct placement environment inside Meta. Its feed, video, Marketplace and other surfaces can serve different behaviours from Instagram. It can be useful for local services, community-oriented offers, consumer segments, events, lead generation and products where social proof or detailed explanation matters.

Do not assume that every broad audience is qualified. Review placement-level delivery and customer quality. A square image that works in a Facebook feed may be awkward in a full-screen vertical placement. A long explanatory caption may fit one context better than another.

## 8. Instagram advertising

Instagram advertising is delivered through Meta's advertising system and can appear across feed, Stories, Reels, Explore and other eligible surfaces. Its visual and creator culture makes asset quality unusually visible. It can fit products whose value can be shown: fashion, beauty, food, travel, fitness, home, consumer technology and education.

The answer is not to make every ad polished. A brand film can work in one category; a creator demonstration or rough but credible walkthrough may work better in another.

Design for the placement rather than resizing one asset blindly. Make the first frame understandable without sound. Use captions when the message depends on speech. Show the product or outcome early. Use creator content only with clear rights. Keep the ad promise consistent with the landing page. Measure downstream action rather than treating likes or profile visits as revenue.

| Question | Facebook context | Instagram context |
|---|---|---|
| Creative expectation | Feed, community and utility contexts can support explanation | Visual-first, creator-native and vertical contexts are prominent |
| Potential role | Local discovery, community, broad reach, leads | Product demonstration, visual discovery, creator storytelling |
| Risk | Lead quality and weak relevance | Engagement mistaken for demand |

Both should be judged by incremental contribution and customer quality, not isolated engagement.

## 9. TikTok Ads

TikTok is a discovery and entertainment environment where creative has to earn attention inside a fast-moving feed. Ads that understand native storytelling can work; ads that look like traditional television commercials squeezed into a vertical rectangle often struggle.

TikTok Ads Manager supports objectives and optimisation goals that can include views, clicks, leads, installs and purchases, depending on market and product availability. Check current documentation before launch.

Creative is the operating system. A team needs a repeatable process for producing hooks, demonstrations, creator perspectives, objections, comparisons, stories and offers. The goal is not random variations. It is to test distinct explanations of why someone should care.

A useful brief answers: who is the viewer; what tension will stop them; what is the central claim; what proof makes it credible; what action should follow; and what must not be implied?

Spark Ads can promote eligible organic TikTok posts with authorisation. This can preserve social context, but usage rights must be obtained. A public post is not automatically available for paid use.

Track early-view behaviour, watch time, click-through, landing engagement, conversion, customer quality and retention. A video with strong views but weak conversion may entertain without communicating a relevant offer.

## 10. Snapchat Ads

Snapchat offers advertising formats built around mobile communication, camera behaviour, vertical video and augmented reality. It can fit visual products, app installs, entertainment, events and location-aware campaigns, depending on market and audience.

Potential formats include vertical video, Story placements, collection experiences and AR lenses or filters. Availability and naming change. The creative should respect the full-screen mobile context.

Do not select Snapchat merely because a brand says it wants “Gen Z.” Identify the actual segment, geographic reach, creative behaviour and conversion path. For app campaigns, validate install quality and downstream events. Cheap installs can be misleading if users never register, activate or return.

## 11. Pinterest Ads

Pinterest behaves differently from a conventional social feed. People use it to collect ideas, plan future purchases and explore visual solutions. That creates a discovery environment with a planning mindset.

It can be relevant for home improvement, interiors, fashion, beauty, recipes, weddings, travel, crafts and other visually searchable categories. It can also support product discovery through shopping formats and catalogue integrations where available.

A user saving a kitchen design may not renovate for months. A user saving a wedding outfit may purchase later. Last-click reporting can understate early discovery; view-through attribution can overstate causal impact. Use a measurement design that recognises the longer path.

Creative should be useful and searchable. Show the product in context, communicate the idea clearly, use accurate product information and connect to a destination that fulfils the promise.

## 12. Reddit Ads

Reddit is organised around communities and conversations. Its advertising value comes from context: users may be reading a discussion about a hobby, problem, profession, product category or life event.

It can be useful when customers seek peer experience, compare alternatives, discuss technical questions or share detailed opinions. Community trust is not the same as a generic interest segment. A brand that barges into a community with an exaggerated claim can damage credibility.

Research customer language in relevant communities. Understand community rules. Use specific, honest creative. Address objections. Do not pretend an ad is an independent recommendation. Monitor comments and have an escalation process. Measure qualified visits and conversions, not comment volume alone.

## 13. X Ads

X operates in a real-time conversation environment where news, public commentary, creators, professional discourse and cultural events influence attention. It can be relevant for launches, events, technology, media, finance and entertainment.

Its value is audience-dependent. Impressions do not prove commercial relevance. Brand suitability matters because adjacency to controversial content can create reputational risk. Before investing, examine audience quality, placement controls, brand-safety tools, conversion measurement and the cost of qualified outcomes. Use pause and escalation protocols during volatile news cycles.

## 14. LinkedIn Ads

LinkedIn is a professional advertising environment. Targeting can use professional attributes such as job function, seniority, company, industry, skills and other available profile or account signals. This can be valuable for B2B demand generation, enterprise software, recruiting, professional education and high-value services.

Clicks and leads can be expensive. That is not automatically a problem. If the campaign reaches a narrow group of decision-makers and creates qualified pipeline, a higher CPL may be rational.

| Format family | Typical role | What to assess |
|---|---|---|
| Sponsored Content | Feed-based reach and consideration | Relevance, engagement quality, downstream conversion |
| Video | Explain complex products | Completion, qualified traffic, assisted pipeline |
| Document ads | Distribute reports and frameworks | Audience fit, completion, lead quality |
| Lead Gen Forms | Capture interest natively | Form friction, qualification, sales follow-up |
| Message formats | Direct professional communication | Relevance, frequency and user experience |
| Thought Leader Ads | Promote eligible member content | Credibility, rights and authorisation |

The biggest measurement trap is treating form fills as pipeline. Track lead acceptance, meetings, opportunities, closed-won revenue and retention. Connect campaign identifiers to CRM. For B2B, the unit of analysis may be the account or buying group, not one individual click.

## 15. Social platform comparison

| Platform | Discovery context | Potential use cases | Main risk |
|---|---|---|---|
| Facebook | Feed, community, broad discovery | Local services, leads, ecommerce, events | Lead quality and fatigue |
| Instagram | Visual feed, Reels, Stories | Consumer products, creator-led campaigns | Engagement mistaken for demand |
| TikTok | Entertainment and short-form discovery | Demonstration, creator content, apps | Creative demand; views without intent |
| Snapchat | Mobile and camera-led experiences | Youth-oriented campaigns, AR, apps | Audience fit and downstream quality |
| Pinterest | Visual search and planning | Lifestyle, home, fashion, product discovery | Long conversion lag |
| Reddit | Topic and community conversations | Research-led and niche products | Community mismatch |
| X | Real-time public conversation | Launches, events, topical reach | Volatile context |
| LinkedIn | Professional identity and work context | B2B, enterprise, recruiting | High lead cost, weak form fills |

The correct platform is not the one with the largest audience. It is the one where the right people can be reached in the right context at a sustainable cost.

# Part III — Search, shopping and Google's ecosystem

## 16. Google Search Ads

Google Search Ads place paid listings in response to relevant queries. This is a clear example of demand capture: a person expresses an information need or purchase intent, and advertisers compete to be visible.

A query gives context but not a complete customer profile. “CRM software” could come from a student, consultant, buyer, competitor or business owner. Campaigns need intent analysis, ad relevance, landing-page alignment and conversion qualification.

A practical account structure groups campaigns around meaningful business distinctions: brand versus non-brand, product line, geography, language, customer type or objective. Ad groups organise related themes. Avoid hundreds of tiny groups just to make an account look sophisticated.

Keyword match behaviour, search terms, negative keywords and automated matching options evolve. Inspect actual query reports and current platform definitions rather than relying on outdated assumptions.

The search-term report is customer research. It reveals how people describe problems, what alternatives they consider and which phrases signal commercial intent. A campaign for a professional course may attract queries about free tutorials, jobs, salaries, certification, curriculum and career transition. These are not equivalent intents. Some should be excluded; others may deserve their own ad group, landing page or nurture path.

```mermaid
flowchart TD
 A["Customer language research"]:::blue --> B["Keyword and query themes"]:::purple
 B --> C["Campaign and ad group structure"]:::navy
 C --> D["Ad assets and landing-page match"]:::orange
 D --> E["Auction and delivery"]:::teal
 E --> F["Search-term and conversion analysis"]:::green
 F --> G["Negatives, bids, budgets and page improvements"]:::blue
 G --> B
 classDef navy fill:#183153,color:#fff,stroke:#183153
 classDef blue fill:#dbeafe,color:#172554,stroke:#2563eb
 classDef purple fill:#ede9fe,color:#3b0764,stroke:#7c3aed
 classDef teal fill:#ccfbf1,color:#134e4a,stroke:#0f766e
 classDef orange fill:#ffedd5,color:#7c2d12,stroke:#ea580c
 classDef green fill:#dcfce7,color:#14532d,stroke:#16a34a
```

Audit whether brand and non-brand are separated, search terms are relevant, negatives block valuable demand, claims are accurate, landing pages answer the query, conversions are deduplicated, calls and forms are qualified, and geography and language are correct.

## 17. Google Display Ads

Google Display advertising provides access to visual placements across eligible websites, apps and other inventory in the Display Network. It can support awareness, reach, remarketing and consideration.

Display is often judged unfairly by last-click conversion. An impression may contribute to later brand search or a return visit. It is also judged too generously when view-through attribution is treated as proof of incremental sales.

Display can re-engage visitors, reach contextual or audience segments, support launches and reinforce a message. But inventory is not automatically high quality. Check placement reports, viewability, invalid traffic, frequency, geography, app inventory and brand suitability. A low CPM can simply mean the campaign is buying cheap inventory no one meaningfully sees.

## 18. Google Shopping Ads

Shopping ads show product information—image, title, price and merchant details—using product data supplied through a feed. They are especially relevant to ecommerce because the ad communicates what is being sold before the click.

The product feed is a performance asset. Inaccurate titles, missing attributes, poor images, inconsistent prices, stock errors and weak categorisation can reduce eligibility and relevance. Media buyers should work with ecommerce and merchandising teams.

Feed QA should cover product titles, images, price, availability, landing-page consistency, identifiers, categories, variants, shipping, tax, returns and disapprovals. Product prioritisation should consider margin and stock, not just revenue volume.

## 19. Performance Max

Performance Max (PMax) is a goal-based Google Ads campaign type that can distribute eligible assets across Google's advertising inventory. Automation makes delivery decisions using the campaign objective, assets, signals and conversion data.

PMax can simplify access to multiple Google environments, but it changes the nature of control. The advertiser supplies assets, conversion goals, budget, feed information where relevant, audience signals and business constraints. Google's system makes many delivery decisions.

PMax is not a guaranteed growth machine, not a replacement for measurement, and not proof every placement contributes equally. It is more promising when conversion tracking is reliable, assets are varied, feeds are accurate, the campaign has sufficient conversion opportunity and business outcomes can be evaluated beyond platform attribution.

It can be difficult when conversion volume is very low, events are weak proxies, tracking is unreliable, brand and non-brand demand require careful separation, or strict placement/query control is essential.

Operating discipline: verify conversion actions and values; separate genuinely different economics; provide useful assets; use audience signals where supported; apply appropriate exclusions and controls; inspect diagnostics and available insights; compare results carefully; test incrementality when spend is material.

Google's PMax guidance identifies four broad policy areas: prohibited content, prohibited practices, restricted content and editorial or technical standards. Review the [Google Ads policy centre](https://support.google.com/adspolicy/answer/6008942) and [PMax policy guidance](https://support.google.com/google-ads/answer/17008375).

## 20. YouTube Ads

YouTube advertising is video advertising inside a large content and creator ecosystem. It can support awareness, consideration, product explanation, remarketing and direct response. It is managed through Google's advertising ecosystem, but the viewing context differs from search and display.

Video formats have included skippable and non-skippable in-stream, bumper, in-feed video and Shorts placements. Current buying options and naming should be checked in Google Ads.

A YouTube ad must earn attention when the viewer may be waiting for another video, browsing recommendations or watching short-form content. Establish relevance quickly. Make one central point, show proof and provide a sensible next action.

A sequence can outperform an overloaded single ad: a short video introduces the problem; a longer video explains the solution; retargeting serves proof and objections; search captures people who become interested.

Measure reach, frequency, view rate, watch time, engaged visits, branded search movement, qualified conversions and incremental outcomes. A completed view is a media event, not a sale.

## 21. Microsoft Ads

Microsoft Advertising provides paid search and audience advertising across Microsoft's properties and eligible partner inventory. It can provide additional search demand, depending on market and audience.

Do not assume it is simply a smaller copy of Google Ads. Query patterns, competition, device mix, audience characteristics, partner traffic and performance can differ. Import tools speed migration but do not replace an audit.

Check conversion goals, tracking, keyword and match behaviour, negatives, geography, language, copy, URLs, partner-network settings and qualified outcomes. Microsoft can be an incremental channel; it should not be maintained merely because importing an account was easy.

# Part IV — Marketplace, retail media and commerce advertising

## 22. Amazon Ads

Amazon Ads provides access to placements connected to Amazon's shopping and media ecosystem. Its commercial advantage is proximity to shoppers already browsing products or researching purchases.

Common product families have included Sponsored Products, Sponsored Brands, Sponsored Display and video or streaming-TV offerings. Names, eligibility and availability vary by country.

Marketplace economics extend beyond media cost: cost of goods, referral and fulfilment fees, storage, logistics, coupons, promotions, returns, refunds and advertising. A product can show strong ad ROAS and still lose money after fees and discounts.

Sponsored Products promote individual products in shopping contexts. Sponsored Brands support brand and product-line visibility. Display products can re-engage or reach audiences in eligible contexts. Video and streaming offerings explain products in video environments, subject to current availability.

Separate branded and generic demand where possible. Prioritise products with adequate margin and stock. Review search terms, placement performance, detail-page quality, ratings, reviews, price and availability. A weak product page is a conversion problem, not a bidding problem.

## 23. Flipkart advertising

Flipkart's advertising ecosystem is relevant to sellers and brands operating in the Indian marketplace. It provides sponsored visibility and campaign opportunities within the shopping journey. Product names, targeting controls, seller eligibility and reporting can change; verify current capabilities through the seller or advertising interface.

The commercial logic resembles other marketplace environments: the advertiser competes for visibility near product discovery and purchase. Availability, price, ratings, reviews, delivery promise, listing quality and category competition influence results.

Select products with adequate margin and reliable stock. Improve listing content before increasing spend. Check titles, attributes, images and variations. Separate hero SKUs from long-tail inventory. Review category and search-term performance. Track orders, cancellations, returns and net revenue. Monitor organic rank and total sales, not just attributed ad sales.

Do not copy an Amazon structure directly into Flipkart. Auction mechanics, shopper behaviour, reporting and seller tools may differ.

## 24. Marketplace advertising

Marketplace advertising includes paid placements within third-party commerce environments. Amazon and Flipkart are examples, but the category extends to other marketplaces and retail platforms.

The defining feature is that the retailer controls the shopping environment and owns a meaningful portion of transaction data. The advertiser buys visibility inside a destination where shoppers can compare, review and purchase.

```mermaid
flowchart TD
 A["Product quality, price, availability"]:::navy --> B["Listing conversion rate"]:::blue
 B --> C["Sales velocity and customer feedback"]:::teal
 C --> D["Marketplace visibility signals"]:::purple
 D --> E["More qualified product discovery"]:::orange
 E --> F["Paid placements amplify selected demand"]:::green
 F --> B
 classDef navy fill:#183153,color:#fff,stroke:#183153
 classDef blue fill:#dbeafe,color:#172554,stroke:#2563eb
 classDef purple fill:#ede9fe,color:#3b0764,stroke:#7c3aed
 classDef teal fill:#ccfbf1,color:#134e4a,stroke:#0f766e
 classDef orange fill:#ffedd5,color:#7c2d12,stroke:#ea580c
 classDef green fill:#dcfce7,color:#14532d,stroke:#16a34a
```

Advertising can amplify a strong product and listing. It cannot permanently compensate for a poor product, uncompetitive price, weak reviews or stockouts.

## 25. Retail media networks

A retail media network (RMN) is an advertising business built around a retailer's audience, inventory and first-party commerce data. Retailers sell sponsored placements on their own properties and may activate audience segments off-site.

A retailer may know what a shopper browsed, bought, replenished or placed in a basket. This can be commercially valuable to consumer brands.

| Environment | Example | Main value | Measurement question |
|---|---|---|---|
| On-site | Sponsored product, retailer-site display | Reach shoppers close to purchase | Did placement create incremental sales or displace organic sales? |
| Off-site | Retailer audience on external sites/apps | Extend retailer data | Is matching accurate and privacy-compliant? |
| In-store | Digital screens, kiosks, shelf media | Influence physical shopping | Can exposure be connected credibly to store sales? |

Retailer reports can combine exposure, clicks and sales in ways that look precise but do not prove incrementality. Use holdouts, matched-market tests or other defensible methods where possible. Reconcile retailer results with total sales, margin and customer data. Do not add multiple RMN reports as if every attributed sale were unique and incremental.

# Part V — Programmatic and the advertising supply chain

## 26. Programmatic advertising

Programmatic advertising automates buying and selling digital inventory using software, data and auction mechanisms. It can include display, video, audio, mobile app and CTV inventory.

Programmatic is often described as real-time bidding, but the terms are not identical. Real-time bidding is one transaction method within the broader ecosystem. Other arrangements include private marketplaces, preferred deals and programmatic guaranteed.

A publisher has an opportunity to show an ad. Its technology makes the impression available through a supply path. Buyers evaluate the opportunity and bid according to campaign rules. The winning ad is returned for display, subject to timing, eligibility and technical constraints.

```mermaid
sequenceDiagram
 participant U as User
 participant P as Publisher / App
 participant S as SSP
 participant X as Ad Exchange
 participant D as DSP
 participant A as Advertiser
 U->>P: Opens page or app
 P->>S: Makes impression available
 S->>X: Sends bid request
 X->>D: Routes eligible opportunity
 D->>A: Applies campaign and bid rules
 A-->>D: Budget, bid and creative rules
 D-->>X: Bid response
 X-->>S: Auction outcome
 S-->>P: Winning creative
 P-->>U: Ad is rendered
```

This simplifies a complex system. Real supply paths may include intermediaries, identity services, verification providers, consent frameworks and different auction logic.

Programmatic enables scale, frequency management, bidding automation and reporting. Risks include supply-path opacity, invalid traffic, poor viewability, unsuitable content, frequency waste, identity gaps, attribution inflation and opaque fees.

Specify inventory quality, supply-path controls, verification, frequency, geography, viewability, fraud thresholds, brand suitability, measurement and optimisation responsibilities before launch.

## 27. Demand-side platforms (DSPs)

A DSP is technology used by advertisers or agencies to buy digital inventory from multiple sources. It centralises campaign setup, audience strategy, bidding, budget management, creative delivery and reporting.

A DSP may help buyers set objectives and budgets, define audiences and exclusions, access exchange and private marketplace inventory, apply bidding strategies, manage creative and connect measurement partners.

Evaluate inventory access, transparency, reporting, brand-safety integrations, fraud controls, data governance, identity capabilities, service model, fees and support. Ask where media spend goes. “Premium inventory” is not a sufficient explanation.

A small advertiser may not need a standalone DSP. A larger advertiser with meaningful multi-publisher spend and specialist requirements may benefit. DSP selection is a procurement and operating decision, not a badge of sophistication.

## 28. Supply-side platforms (SSPs)

An SSP is technology used by publishers and app developers to manage and sell advertising inventory. It helps publishers make inventory available, manage demand sources, set rules and optimise yield.

Where a DSP represents the buyer's side, an SSP represents the publisher's side. They may connect through an exchange or other transaction infrastructure.

Publishers care about revenue, fill rate, user experience, demand quality, latency, data control and audience value. For advertisers, SSPs matter because the supply path affects inventory quality, fees, transparency and publisher relationships. Buying an impression is not the same as buying a meaningful audience experience.

## 29. Ad exchanges

An ad exchange is a marketplace facilitating the buying and selling of digital ad impressions, often through automated auctions. It connects buyer demand and publisher supply, commonly through DSPs and SSPs.

| Component | Primary user | Core job | Key question |
|---|---|---|---|
| DSP | Advertiser or agency | Decide which impressions to buy and at what price | Is the audience and inventory right? |
| SSP | Publisher or app developer | Make inventory available and optimise sale | Am I monetising inventory while protecting value? |
| Ad exchange | Buyers and sellers | Facilitate transactions | Is the auction and supply path transparent? |

A buyer should understand the difference between direct publisher deals, private marketplaces and open-exchange inventory. The cheapest CPM is not automatically the best deal.

## 30. Native advertising

Native advertising is paid content designed to fit the form and function of its environment. Examples include sponsored articles, promoted recommendations, in-feed sponsored posts and content discovery placements.

Native does not mean undisclosed. Paid content must be clearly identified as advertising or sponsored content under applicable law, platform policies and industry standards. Blurring editorial and advertising can mislead users and damage trust.

Native can work when a product needs explanation, the audience is researching, or a content asset provides genuine value before asking for a conversion. A detailed guide or comparison may fit better than a hard-sell banner.

Check disclosure, content quality, publisher credibility, traffic quality, landing-page consistency, substantiated claims and downstream behaviour. A sponsored article can be a content success and a commercial failure; define the intended outcome before launch.

# Part VI — Connected TV, out-of-home and mobile

## 31. Connected TV advertising

Connected TV (CTV) reaches viewers through internet-connected television devices and streaming environments. It combines television characteristics—large-screen video, shared household viewing and lean-back consumption—with digital buying and measurement.

CTV is not identical to all online video. Viewing device, content environment, ad load, household context and measurement options differ. Inventory may be sold directly by streaming publishers, through programmatic deals or other arrangements.

CTV can support reach, awareness, brand storytelling and incremental audience extension. Measurement must be cautious: household exposure does not identify the individual who later converts. Device graphs and identity matching are often probabilistic or constrained. Measure reach, frequency, completed views, audience quality, brand lift and incremental outcomes. Do not present a matched household conversion as definitive person-level causality.

## 32. Digital out-of-home advertising

Digital out-of-home (DOOH) uses digital screens in public environments such as transit locations, shopping centres, office districts, gyms, retail stores and roadside networks. Programmatic DOOH can make some inventory available through automated buying.

DOOH is contextual and location-based in a broad sense. A screen near a commuter station creates a different opportunity from a mobile feed. It can build local visibility, reinforce a launch, support retail activity or create a memorable public presence.

Plan geography and audience movement. Select screen environments that fit the customer. Review reach methodology. Design for distance, dwell time and orientation. Use concise copy and strong visual hierarchy. Check play-out verification. Coordinate timing with events and retail promotions. Do not claim individual-level targeting when the medium only supports aggregate location estimates.

DOOH is generally a reach and context medium, not a direct substitute for search or conversion advertising.

## 33. App install campaigns

App install campaigns acquire users who install an application. Ecosystems include Google App campaigns, Meta app promotion, TikTok app campaigns, Apple Ads and specialist mobile advertising platforms.

An install is only the beginning. Define valuable post-install behaviour: onboarding, registration, activation, subscription, purchase, referral or repeat use.

```mermaid
flowchart TD
 A["Impression"]:::blue --> B["Ad engagement"]:::purple
 B --> C["Store product page"]:::teal
 C --> D["Install"]:::orange
 D --> E["First open"]:::blue
 E --> F["Registration / onboarding"]:::purple
 F --> G["Activation event"]:::teal
 G --> H["Retention and monetisation"]:::green
 classDef blue fill:#dbeafe,color:#172554,stroke:#2563eb
 classDef purple fill:#ede9fe,color:#3b0764,stroke:#7c3aed
 classDef teal fill:#ccfbf1,color:#134e4a,stroke:#0f766e
 classDef orange fill:#ffedd5,color:#7c2d12,stroke:#ea580c
 classDef green fill:#dcfce7,color:#14532d,stroke:#16a34a
```

A low CPI can be commercially weak if users uninstall, never activate or never pay. Track cohort retention, activation, revenue, refunds, cancellations and lifetime value where data and privacy rules permit. Validate SDK events, attribution windows, deep links, deferred deep links and consent. Ensure the store listing matches the ad promise.

## 34. Mobile advertising

Mobile advertising is broader than app installs. It includes mobile websites, in-app ads, mobile search, social feeds, video and location-aware environments.

Small screens make hierarchy and readability critical. Network conditions and device performance affect landing-page experience. App-to-web journeys complicate attribution. Permissions and privacy settings constrain tracking. Deep links can reduce friction by taking users to a relevant app screen.

Test the complete journey on real devices: page load, form usability, tap targets, keyboard behaviour, payment, app store routing, deep links, consent prompts and error states. Strong CTR with poor conversion may indicate a slow or unusable mobile experience, not a targeting problem.

# Part VII — Policy, privacy, measurement and cross-platform control

## 35. Advertising policies and compliance

Compliance is part of campaign design, not a final checkbox. Platform policies, consumer-protection rules, privacy law, intellectual-property rights and category-specific regulations affect whether an ad can run and what it may claim.

An ad can be rejected even when the advertiser believes the product is legitimate. The issue may be the claim, creative, landing page, targeting, data use, disclosure, destination experience or account history.

| Layer | What it governs | Questions |
|---|---|---|
| Platform policy | What the platform permits | Is the category restricted? Are claims allowed? |
| Advertising and consumer law | Truthful and fair communication | Can the claim be substantiated? Are terms clear? |
| Privacy and data protection | Collection and use of personal data | Is consent or another lawful basis appropriate? |
| Intellectual property | Content, brands, people and music | Do we have rights to the assets and endorsements? |

High-risk areas include health, medical, financial, credit, housing, employment and other regulated categories; political and election advertising; sensitive targeting; misleading income or performance claims; fake scarcity; recurring charges; testimonials without substantiation; customer-list use without permission; copyrighted assets without rights; and discriminatory targeting.

For campaigns targeting India, assess applicable consumer-protection, advertising, privacy, sectoral and platform requirements. Relevant frameworks may include the Consumer Protection Act and rules, CCPA guidelines on misleading advertisements and endorsements, the Digital Personal Data Protection framework as applicable, ASCI codes and sector-specific rules. Applicability depends on the advertiser, data, product and campaign. This is an operational learning resource, not legal advice.

For endorsements, disclosures must be clear. For education and career claims, do not promise guaranteed jobs, salaries, admissions or outcomes unless supportable and all material conditions are disclosed. “Placement assistance” and “guaranteed placement” are not interchangeable.

Pre-launch gate: identify category restrictions; review every claim in ad and landing page; verify evidence; check price, taxes, fees, refunds and eligibility; confirm creative rights; validate privacy and tracking; check age and geography; test destination; save approval evidence; assign an incident owner. Do not evade review by hiding claims or repeatedly submitting near-identical ads. Fix the issue and use the appeal process when appropriate.

## 36. Cross-platform campaign management

Cross-platform management coordinates spend, creative, audiences, tracking, reporting and decisions across advertising environments. The goal is not to make platforms identical. Each has its own inventory, auction, audience context and measurement. The goal is to make the overall system coherent.

```mermaid
flowchart TD
 A["Business goals and unit economics"]:::navy --> B["Audience, journey and demand map"]:::blue
 B --> C["Channel roles and budget plan"]:::purple
 C --> D["Creative system and landing experiences"]:::orange
 D --> E["Platform execution"]:::teal
 E --> F["Shared tracking and CRM"]:::green
 F --> G["Unified reporting and quality analysis"]:::blue
 G --> H["Incrementality, experiments and reallocation"]:::navy
 H --> C
 classDef navy fill:#183153,color:#fff,stroke:#183153
 classDef blue fill:#dbeafe,color:#172554,stroke:#2563eb
 classDef purple fill:#ede9fe,color:#3b0764,stroke:#7c3aed
 classDef orange fill:#ffedd5,color:#7c2d12,stroke:#ea580c
 classDef teal fill:#ccfbf1,color:#134e4a,stroke:#0f766e
 classDef green fill:#dcfce7,color:#14532d,stroke:#16a34a
```

Give every channel a job:

| Channel | Assigned role | Primary KPI | Quality check |
|---|---|---|---|
| Google Search | Capture explicit demand | Qualified conversion cost | Query relevance and close rate |
| Meta | Create and shape demand | Incremental purchases or qualified leads | Customer quality and creative fatigue |
| YouTube | Build reach and consideration | Incremental reach / qualified visits | Frequency and brand lift |
| LinkedIn | Reach professional audiences | Qualified pipeline | Opportunity and revenue progression |
| Marketplace | Convert shopping intent | Contribution after fees and media | Organic displacement, returns, stock |
| Programmatic | Extend reach and manage frequency | Incremental reach or verified outcomes | Viewability, fraud and supply quality |

These are examples. Assign roles based on actual customer behaviour and economics.

Budget allocation is a portfolio decision. Do not allocate only on last month's platform ROAS. That rewards channels harvesting existing demand and can punish channels creating it. Protect profitable demand capture; fund demand creation with a credible measurement plan; reserve test budget; include creative and measurement costs; account for margin, capacity, seasonality and stock; reassess when marginal returns deteriorate.

### Naming and taxonomy

A useful convention includes business unit, market, objective, audience or intent, offer, platform, format and launch period.

```text
IN | AIPM | LEAD | CAREER-TRANSITION | WEBINAR | META | REELS | 2026Q4
```

Do not overload names with every detail. Store structured metadata in a campaign sheet or warehouse. Keep the convention documented.

### Tracking and attribution

Use a consistent UTM framework:

```text
utm_source=meta
utm_medium=paid_social
utm_campaign=IN_AIPM_Q4_CAREER_TRANSITION
utm_content=creator_problem_hook_v2
utm_term=prospecting
```

UTMs are labels, not a measurement system. They need consistent governance, redirect handling, CRM persistence and reporting logic.

Platform attribution windows differ. A platform may count a conversion after a click or view within its own window. Another platform may claim the same conversion. Analytics tools may use another model. Therefore, do not add platform-attributed conversions and call the result total conversions. Reconcile platform reporting with analytics, CRM, billing and finance. Document attribution windows. Separate platform reporting from business reporting. Use incrementality tests for important decisions. Preserve privacy and consent.

| Reporting layer | Question | Metrics |
|---|---|---|
| Delivery | Did it run as planned? | Spend, impressions, reach, frequency, CPM |
| Engagement | Did people respond? | Views, clicks, CTR, video engagement |
| Conversion | Did the intended action happen? | Leads, installs, purchases, CPA |
| Quality | Were outcomes useful? | Qualified rate, activation, close rate, returns |
| Economics | Did activity create value? | CAC, contribution, ROAS, payback |
| Incrementality | Did ads cause additional outcomes? | Lift, incremental conversions, incremental profit |

A dashboard should not bury commercial quality under platform metrics. Put business outcomes first and delivery diagnostics underneath.

## 37. Cross-platform optimisation

Optimisation is a sequence of decisions, not a ritual of changing bids every morning. When performance deteriorates, locate the failure:

- Delivery: campaign is not spending or reaching the audience.
- Auction: costs rose or competition changed.
- Creative: the audience stopped responding.
- Offer: the value proposition is weak or uncompetitive.
- Landing page: users arrive but do not progress.
- Tracking: reported outcomes no longer match reality.
- Sales: leads are not contacted, qualified or closed.
- Economics: sales happen but contribution is insufficient.

| Signal | Causes to investigate | First diagnostic action |
|---|---|---|
| Impressions collapse | Budget, bid, eligibility, policy, audience | Check delivery and disapproval status |
| CPM rises | Competition, audience, seasonality, placement | Compare reach and frequency |
| CTR falls | Fatigue, weak hook, relevance | Review creative by placement |
| Clicks rise but sessions do not | Slow page, accidental clicks, redirect | Test destination on devices |
| Sessions rise but conversions fall | Offer, page, form, price, checkout | Inspect funnel by device and source |
| Leads rise but qualified rate falls | Weak optimisation event, poor qualification | Analyse CRM outcomes |
| Purchases rise but profit falls | Discounts, fees, returns, product mix | Reconcile contribution by SKU |
| Platform and CRM diverge | Windows, duplication, consent, identity | Audit event flow and definitions |

Change one major variable at a time when possible. Document what changed, why and what outcome would count as evidence. Simultaneously changing budget, audience, creative and page makes diagnosis difficult unless an urgent business or compliance issue requires it.

## 38. Advertising economics

Platform cost metrics are only one component of acquisition economics.

### Worked example: lead generation

A business spends ₹1,00,000 and receives 500 leads.

```text
CPL = ₹1,00,000 / 500 = ₹200
Qualified leads = 500 × 20% = 100
Cost per qualified lead = ₹1,00,000 / 100 = ₹1,000
Customers = 100 × 10% = 10
CAC = ₹1,00,000 / 10 = ₹10,000
```

The ₹200 CPL looked attractive. The actual CAC is ₹10,000. Whether that is good depends on contribution margin, retention, sales cost, refunds and payback.

### Worked example: ecommerce

A campaign spends ₹2,00,000 and reports ₹8,00,000 attributed revenue.

```text
Platform-reported ROAS = ₹8,00,000 / ₹2,00,000 = 4.0x
```

Suppose discounts, product costs, marketplace fees, fulfilment, returns and other variable costs leave ₹2,40,000 contribution before advertising.

```text
Contribution after advertising = ₹2,40,000 - ₹2,00,000 = ₹40,000
```

This is positive before fixed overhead in the simplified example, but the business still needs to test incrementality. If much of the revenue would have happened anyway, true incremental contribution is lower.

ROAS does not automatically include cost of goods, marketplace fees, shipping, discounts, returns, commissions, support, creative production, agency costs or incrementality. Use it as a media efficiency metric, not a complete profitability measure.

## 39. Cross-platform governance

A mature operation needs rules for access, ownership, budgets, naming, approvals, tracking, policy, finance and incident response.

Minimum controls include business-owned ad accounts; multi-factor authentication and least-privilege access; an account and pixel/dataset inventory; approved billing and spend limits; naming and UTM standards; conversion definitions and QA; rights and claim records; policy escalation; material-change logs; budget approvals; finance reconciliation; offboarding procedures; and emergency pause authority.

| Cadence | Review | Decision |
|---|---|---|
| Daily | Spend anomalies, disapprovals, tracking alerts | Pause or escalate urgent issues |
| Twice weekly | Creative, search terms, lead quality, placements | Focused tactical changes |
| Weekly | Channel economics, funnel quality, pacing, tests | Reallocate within approved limits |
| Monthly | Incrementality, contribution, cohorts, platform mix | Reassess investment |
| Quarterly | Access, policies, vendors, data governance | Reset governance and assumptions |

A review exists to make decisions. If the data is too poor to decide, fix measurement rather than creating dashboard theatre.

# Part VIII — Practical operating tools

## 40. Platform evaluation scorecard

Score each candidate from 1 (weak) to 5 (strong), using evidence. Suggested weights are illustrative.

| Criterion | Weight | High score means |
|---|---:|---|
| Audience fit | 20% | Platform reaches the intended customer |
| Demand/context fit | 15% | Environment matches intent or discovery behaviour |
| Commercial potential | 20% | Outcomes can meet unit economics |
| Measurement quality | 15% | Outcomes can be reconciled credibly |
| Creative fit | 10% | Team can produce suitable assets |
| Scale potential | 10% | Reach and spend can grow |
| Operational feasibility | 10% | Team, tools and compliance are manageable |

```text
Platform score = Σ (criterion score × criterion weight)
```

The score does not replace judgement. It forces the team to explain why a platform deserves a test.

## 41. Campaign launch checklist

<details>
<summary><strong>Strategy and economics</strong></summary>

- [ ] Business outcome is defined.
- [ ] Target customer and demand state are documented.
- [ ] Platform role is clear.
- [ ] Offer and landing-page promise align.
- [ ] Contribution margin and maximum acceptable CAC are understood.
- [ ] Budget and test duration are approved.
- [ ] Success and stop criteria are documented.
</details>

<details>
<summary><strong>Account and campaign setup</strong></summary>

- [ ] Correct business account and billing profile.
- [ ] User permissions are appropriate.
- [ ] Campaign objective matches intended outcome.
- [ ] Geography, language, schedule and exclusions are checked.
- [ ] Audience or keyword logic is reviewed.
- [ ] Placements and inventory controls are understood.
- [ ] Budget and bid settings are checked.
- [ ] Naming and metadata are applied.
</details>

<details>
<summary><strong>Creative and destination</strong></summary>

- [ ] Creative matches platform and placement.
- [ ] Claims are substantiated.
- [ ] Rights and permissions are documented.
- [ ] Mobile experience is tested.
- [ ] Landing page loads and works.
- [ ] Form, checkout, app store or lead destination is tested.
- [ ] Ad and landing page communicate the same offer.
- [ ] Accessibility and legibility are checked.
</details>

<details>
<summary><strong>Measurement and compliance</strong></summary>

- [ ] Conversion events are tested and deduplicated.
- [ ] UTMs and CRM persistence are validated.
- [ ] Consent and privacy controls are checked.
- [ ] Platform policies and category restrictions are reviewed.
- [ ] Reporting definitions and attribution windows are documented.
- [ ] Alerts and escalation owners are assigned.
- [ ] Launch evidence is saved.
</details>

## 42. Cross-platform campaign brief

| Field | Required information |
|---|---|
| Business objective | Business result the campaign must influence |
| Customer | Segment, needs, buying context and exclusions |
| Demand state | Awareness, consideration, intent, purchase or retention |
| Offer | Product, service, price, terms and proof |
| Platform role | What this platform is expected to do |
| Creative hypothesis | Why message and format should work |
| Destination | Landing page, lead form, product page or app |
| Conversion event | Event used for optimisation |
| Quality event | Downstream event proving value |
| Budget | Test budget, pacing and approval owner |
| Economics | Target CPA/CAC, margin and payback |
| Measurement | Tracking, attribution, CRM and incrementality |
| Risks | Policy, privacy, inventory and brand-safety risks |
| Decision rule | What leads to scale, iterate or stop |

## 43. Troubleshooting case study

A training business launches campaigns on Meta, Google Search and LinkedIn. Meta produces many leads at a low CPL. Search produces fewer leads at a higher CPL. LinkedIn produces the fewest leads at the highest CPL.

Sales reports that Meta leads rarely answer calls, Google leads ask about fees and curriculum, and LinkedIn leads include senior professionals but take longer to convert. A simplistic dashboard declares Meta the winner because its CPL is lowest. That is not defensible.

The business wants enrolled learners who pay and remain active. A lead is an intermediate event. Connect campaign data to CRM: contactability, qualification, counselling attendance, application, payment, refund and completion.

Illustrative data—not an industry benchmark:

| Metric | Meta | Google Search | LinkedIn |
|---|---:|---:|---:|
| Spend | ₹1,20,000 | ₹1,00,000 | ₹80,000 |
| Leads | 600 | 200 | 80 |
| CPL | ₹200 | ₹500 | ₹1,000 |
| Qualified leads | 60 | 70 | 40 |
| Qualified rate | 10% | 35% | 50% |
| Enrolments | 6 | 14 | 8 |
| CAC | ₹20,000 | ₹7,143 | ₹10,000 |

Meta is the cheapest lead source but most expensive customer source in this scenario. Search has the lowest CAC. LinkedIn costs more than Search but may reach a strategically valuable professional segment. The next decision depends on contribution, cohort quality, time to close and incremental scale.

Meta may need stronger qualification, different creative, a better landing page or a different optimisation event. Search may deserve more budget until marginal returns deteriorate. LinkedIn may need account-based nurture and a longer measurement window. The answer is not automatically to turn Meta off; it is to stop rewarding campaigns for the wrong kind of lead.

## 44. Experiment design for platform tests

A platform test should answer a decision-relevant question. “Let's try TikTok” is not a hypothesis.

Example:

> Among first-time buyers in the target market, creator-led vertical video on TikTok will generate more qualified product-page visits than static product ads on Meta because the product requires demonstration before purchase.

Specify the primary outcome, guardrails, audience, geography, creative concepts, budget, duration, conversion and quality events, comparison method, confounders, decision thresholds and next action.

Do not compare two platforms using raw ROAS alone if their audiences, attribution windows, conversion paths and roles differ. A test may be about reach, creative response, lead quality, incremental sales or economics. State which one.

# Part IX — Knowledge checks and capstone

## 45. Knowledge check

<details>
<summary><strong>Questions</strong></summary>

1. Why is platform selection a business decision rather than a feature comparison?
2. What is the difference between demand capture and demand creation?
3. Why can low CPL produce high CAC?
4. What is the difference between Meta Ads and Ads Manager?
5. Why analyse Facebook and Instagram placements separately?
6. Why is TikTok creative testing more than resizing a conventional video?
7. Why might Pinterest have a longer conversion path than search?
8. Why can LinkedIn's high CPL be commercially acceptable?
9. What is the purpose of a Shopping product feed?
10. What decisions are delegated in Performance Max?
11. Why assess Display viewability and placement quality?
12. What is the difference between DSP and SSP?
13. What role does an ad exchange play?
14. Why is programmatic not synonymous with real-time bidding?
15. What is a retail media network?
16. Why can retailer ROAS overstate incremental impact?
17. What distinguishes CTV from mobile in-app video?
18. Why is an app install insufficient as a success metric?
19. What broad policy areas are covered in Google's advertising policy guidance?
20. Why should platform-attributed conversions not be added together?
21. What is the difference between platform and business reporting?
22. Why does marketplace advertising need SKU-level margin data?
23. What does a cross-platform naming convention enable?
24. What is a campaign stop criterion for?
25. Why diagnose the funnel before changing targeting?
</details>

<details>
<summary><strong>Answer key</strong></summary>

1. The platform must fit customer behaviour, demand state, commercial outcome, creative capability and measurement.
2. Demand capture reaches people expressing intent; demand creation makes a need, solution or brand salient before explicit purchase intent.
3. Only some leads qualify, progress through sales and become customers. CAC divides spend by actual customers.
4. Meta Ads is the advertising ecosystem; Ads Manager is the interface to configure and analyse campaigns.
5. They have different viewing contexts, creative expectations and behaviour.
6. TikTok requires native concepts and repeatable creative production; resizing does not create relevance.
7. Users may save ideas and plan purchases well before buying.
8. A qualified professional lead may have higher contract value, close probability or lifetime value.
9. It supplies product information used for eligibility and construction of Shopping ads.
10. Depending on type, audience expansion, placements, asset combinations and bidding/delivery decisions.
11. Cheap impressions may be unseen, invalid, irrelevant or in poor-quality environments.
12. DSP serves buyers; SSP serves publishers.
13. It facilitates transactions between demand and supply, often through auctions.
14. Programmatic includes multiple transaction types; RTB is one method.
15. A retailer's ad business using its audience, inventory and commerce data for on-site, off-site or in-store media.
16. It may credit sales that would have occurred anyway or use different attribution windows.
17. CTV is delivered in connected television environments and may be household-oriented; mobile in-app video is delivered inside apps and has different device and identity constraints.
18. Users may fail to activate, retain or monetise after installing.
19. Prohibited content, prohibited practices, restricted content, editorial and technical standards.
20. Multiple platforms may claim the same conversion under different rules.
21. Platform reporting describes activity attributed under platform methodology; business reporting reconciles CRM, billing, finance and economics.
22. Media efficiency does not reveal contribution after product costs, fees, fulfilment, discounts and returns.
23. Consistent reporting, joining and governance.
24. It defines when a campaign should stop or change.
25. Weak conversion may be caused by tracking, offer, page, sales or economics rather than targeting.
</details>

## 46. Capstone: build a cross-platform acquisition plan

You are the paid media lead for a company launching a product in India. The business has a limited test budget and wants growth without confusing attributed revenue with incremental profit.

Build a 30-day plan containing:

1. Business objective and customer definition.
2. Demand-state map showing discovery, research and purchase.
3. A shortlist of no more than three initial channels.
4. A clear job for each channel.
5. A creative hypothesis and three distinct concepts per channel.
6. Landing-page or product-page plan.
7. Conversion, quality and financial events.
8. Budget allocation with rationale.
9. Measurement reconciling platform, analytics, CRM and finance.
10. Compliance and account-governance checklist.
11. Weekly scale, iterate or stop rules.
12. Post-test report separating observations, interpretations and decisions.

| Evaluation dimension | Weight | Strong work demonstrates |
|---|---:|---|
| Customer and demand | 15% | Real behaviour, not generic demographic assumptions |
| Platform selection | 15% | Fit between channel role and buying context |
| Creative strategy | 15% | Distinct hypotheses and native execution |
| Measurement | 20% | Reliable events, CRM quality and attribution discipline |
| Unit economics | 15% | Margin-aware acquisition limits and payback |
| Governance and compliance | 10% | Rights, privacy, policy and account controls |
| Learning plan | 10% | Decision rules and useful experiments |

# Part X — Further reading and official documentation

Platform interfaces and policies change frequently. Official documentation is the operational source of truth for current features, eligibility, setup and enforcement. Third-party guides can explain concepts, but verify implementation details with the platform.

## Platform documentation

- [Meta Business Help Centre](https://www.facebook.com/business/help)
- [Meta Advertising Standards](https://transparency.meta.com/policies/ad-standards/)
- [Meta Ads Manager](https://www.facebook.com/adsmanager/)
- [Google Ads Help](https://support.google.com/google-ads/)
- [Google Ads Policies](https://support.google.com/adspolicy/answer/6008942)
- [Performance Max policy guidance](https://support.google.com/google-ads/answer/17008375)
- [Google Merchant Center Help](https://support.google.com/merchants/)
- [YouTube Ads](https://www.youtube.com/ads/)
- [Microsoft Advertising](https://about.ads.microsoft.com/)
- [LinkedIn Marketing Solutions](https://business.linkedin.com/marketing-solutions)
- [LinkedIn Advertising Policies](https://www.linkedin.com/legal/ads-policy)
- [TikTok for Business](https://www.tiktok.com/business/)
- [TikTok Ads Help](https://ads.tiktok.com/help/)
- [Snapchat for Business](https://forbusiness.snapchat.com/)
- [Pinterest Business](https://business.pinterest.com/)
- [Reddit for Business](https://www.redditforbusiness.com/)
- [X Business](https://business.x.com/)
- [Amazon Ads](https://advertising.amazon.com/)
- [Flipkart Seller Hub](https://seller.flipkart.com/)

## Programmatic and industry infrastructure

- [IAB Tech Lab](https://iabtechlab.com/) — technical standards and specifications.
- [Interactive Advertising Bureau](https://www.iab.com/) — research, standards and industry resources.
- [Media Rating Council](https://mediaratingcouncil.org/) — measurement standards and accreditation.
- [Trustworthy Accountability Group](https://www.tagtoday.net/) — initiatives addressing fraud, brand safety and transparency.
- [World Federation of Advertisers](https://wfanet.org/) — advertiser perspectives and industry guidance.

## Market context

- [Shopify: Best advertising platforms for ecommerce](https://www.shopify.com/blog/best-advertising-platforms)
- [Shopify: Paid advertising](https://www.shopify.com/blog/paid-advertising)

## Currentness note

This document explains durable operating principles and representative capabilities. It does not guarantee that every named format, objective, placement, targeting option or measurement feature is available to every advertiser. Availability depends on country, account, category, objective, device, campaign type and platform rollout. Check the current platform interface, official documentation, applicable law and contractual terms before launch.

---

## The central principle

Paid advertising platforms are not the strategy. They are infrastructure through which a strategy buys distribution.

Understand the customer, select the right environment, make a credible offer, create work that earns attention, send people into an experience that converts, measure the business outcome and learn whether the media created value that would not otherwise have existed.

A good media buyer knows how to operate the platforms. A strong growth operator knows when to use them, what to ask of them, what not to believe in their reports and when to move the money.
