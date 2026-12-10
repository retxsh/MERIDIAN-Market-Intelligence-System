# MARKETING FUNDAMENTALS
## A practical field guide to how marketing actually works

**Marketing OS · The Open-Source Intelligence Infrastructure for Modern Marketing**

> Marketing is not the art of making people buy things they do not need. It is the discipline of understanding a market, creating something people have a reason to choose, making that choice easier, and building a business that can keep delivering value.

---

## Read this first

This is the **single master document** for Marketing Fundamentals. All 20 topics live in this file. It is meant to read like a proper course book, not a directory of links or a list of assignments.

The writing is deliberately direct. Marketing has enough jargon, inflated claims and people selling recycled frameworks. We will use the useful concepts, explain where they came from, show how they work, and call out where they break.

This document uses:
- Detailed explanations rather than one-line definitions.
- Tables when comparing concepts is genuinely easier in a table.
- Mermaid diagrams to make systems and relationships visible.
- Worked examples with the arithmetic shown.
- Collapsible sections for deeper explanations and quick checks.
- Source links beside important claims and a full reference list at the end.

**A note about examples:** Any fictional company or numerical scenario is labelled illustrative. It is there to explain the mechanics, not to pretend that a real company achieved those results.

## Contents

This document uses colour as a visual aid in compatible Markdown renderers: blue for context and inputs, teal for customer-facing activity, purple for strategy and analysis, orange/rose for friction or risk, and green for outcomes or improvement. Heatmap colours are explained beside the relevant table; they are not universal benchmarks.

<details open>
<summary><strong>Part I — Understand the discipline</strong></summary>

1. [Definition, purpose and evolution of marketing](#1-definition-purpose-and-evolution-of-marketing)
2. [History of marketing and advertising](#2-history-of-marketing-and-advertising)
3. [Marketing 1.0 through 6.0 and emerging approaches](#3-marketing-10-through-60-and-emerging-approaches)

</details>

<details>
<summary><strong>Part II — Understand the marketing landscape</strong></summary>

4. [Traditional vs digital marketing](#4-traditional-vs-digital-marketing)
5. [Marketing vs sales vs advertising vs branding](#5-marketing-vs-sales-vs-advertising-vs-branding)
6. [Inbound and outbound marketing](#6-inbound-and-outbound-marketing)
7. [Performance and growth marketing](#7-performance-and-growth-marketing)
8. [Product and content marketing](#8-product-and-content-marketing)

</details>

<details>
<summary><strong>Part III — Understand markets and business models</strong></summary>

9. [B2B, B2C, B2B2C and D2C](#9-b2b-b2c-b2b2c-and-d2c)
10. [Integrated marketing communications](#10-integrated-marketing-communications)

</details>

<details>
<summary><strong>Part IV — Understand the strategic frameworks</strong></summary>

11. [Marketing mix: 4Ps and 7Ps](#11-marketing-mix-4ps-and-7ps)
12. [STP: segmentation, targeting and positioning](#12-stp-segmentation-targeting-and-positioning)
13. [AIDA, AISAS and other funnel models](#13-aida-aisas-and-other-funnel-models)
14. [Marketing funnel and customer journey](#14-marketing-funnel-and-customer-journey)

</details>

<details>
<summary><strong>Part V — Understand growth and commercial outcomes</strong></summary>

15. [Acquisition, activation, retention and referral](#15-acquisition-activation-retention-and-referral)
16. [Demand generation vs demand capture](#16-demand-generation-vs-demand-capture)
17. [Marketing objectives and business alignment](#17-marketing-objectives-and-business-alignment)

</details>

<details>
<summary><strong>Part VI — Understand the profession and its responsibilities</strong></summary>

18. [Marketing terminology and glossary](#18-marketing-terminology-and-glossary)
19. [Marketing departments and career paths](#19-marketing-departments-and-career-paths)
20. [Marketing ethics and responsible persuasion](#20-marketing-ethics-and-responsible-persuasion)

</details>

[References and further reading](#references-and-further-reading) · [Formula sheet](#formula-sheet) · [Interactive knowledge check](#interactive-knowledge-check)

---

# PART I — UNDERSTAND THE DISCIPLINE

## 1. Definition, purpose and evolution of marketing

### 1.1 What marketing actually is

The [American Marketing Association (AMA)](https://www.ama.org/the-definition-of-marketing-what-is-marketing/) defines marketing as the activity, institutions and processes involved in creating, communicating, delivering and exchanging offerings that have value for customers, clients, partners and society.

That is the formal definition. It is accurate, but let's translate it into normal language:

**Marketing is how a business understands who it should serve, figures out what those people value, builds and presents an offer they have a reason to choose, gets that offer in front of them, and learns from what happens next.**

There are five jobs inside that sentence:

| Job | What it means in practice | Typical questions |
|---|---|---|
| Understand the market | Research people, needs, alternatives, behaviour and demand. | Who has the problem? How do they solve it today? What are they willing to pay? |
| Create value | Shape the product, service, offer and experience around a real need. | Does this solve something important? Is it better than the alternatives? |
| Communicate value | Make the offer understandable, credible and relevant. | Why should someone care? What proof supports the claim? |
| Deliver value | Make the offer available through suitable channels and experiences. | Can people find it, buy it, receive it and use it without unnecessary friction? |
| Capture and learn from value | Earn revenue or another sustainable return, then improve the system. | Are customers satisfied? Does the business make money? Do people return? |

Marketing is therefore not the same thing as promotion. Promotion is one way to communicate and stimulate demand. It cannot rescue a product nobody wants, a price nobody accepts, a broken buying experience or a business that loses money on every sale.

Think about a restaurant. Its marketing includes the cuisine, location, menu, pricing, service, ambience, delivery availability, reviews, reputation, promotions and the reason people come back. An Instagram campaign may bring the first visit. The food and experience decide whether the customer returns.

### 1.2 The purpose of marketing

Marketing has to serve two sides at the same time.

First, it has to create value for customers. The customer should get something useful: a problem solved, time saved, risk reduced, pleasure, status, convenience, knowledge or a better outcome.

Second, it has to help the organization capture enough value to survive and grow. That may mean revenue, margin, market share, subscriptions, adoption, donations, membership or another outcome appropriate to the organization.

If a business creates customer value but cannot capture any of it, it may not be economically sustainable. If it captures value by misleading or exploiting customers, it may damage trust, invite regulatory action and destroy long-term value.

A useful mental model is:

```mermaid
flowchart LR
    A["Customer need or desired outcome"] --> B["Offer that creates value"]
    B --> C["Communication and distribution"]
    C --> D["Customer experience"]
    D --> E["Value captured by the business"]
    D --> F["Feedback, trust and relationship"]
    E --> G["Investment and improvement"]
    F --> G
    G --> B


    %% Colour system: distinct stages, consistent visual hierarchy.
    classDef blue fill:#DBEAFE,stroke:#1D4ED8,color:#1E3A8A,stroke-width:2px;
    classDef teal fill:#CCFBF1,stroke:#0F766E,color:#134E4A,stroke-width:2px;
    classDef purple fill:#EDE9FE,stroke:#6D28D9,color:#4C1D95,stroke-width:2px;
    classDef orange fill:#FFEDD5,stroke:#C2410C,color:#7C2D12,stroke-width:2px;
    classDef green fill:#DCFCE7,stroke:#15803D,color:#14532D,stroke-width:2px;
    classDef rose fill:#FFE4E6,stroke:#BE123C,color:#881337,stroke-width:2px;
    classDef slate fill:#E2E8F0,stroke:#475569,color:#1E293B,stroke-width:2px;
    class A blue;
    class B teal;
    class C purple;
    class D orange;
    class E green;
    class F rose;
    class G slate;
```

Marketing sits across this system. It cannot be reduced to the box labelled communication.

### 1.3 Needs, wants, demand and value

These words are often thrown around as if they mean the same thing. They do not.

- A **need** is a problem or felt requirement. Someone needs to travel from one place to another.
- A **want** is the particular solution they prefer. They may want a car, a bus, a bicycle or a flight.
- **Demand** is a want backed by willingness and ability to pay in a market context. Someone may want a luxury car but not be able or willing to buy one.
- **Value** is the customer's assessment of the benefits received relative to the money, time, effort, risk and other sacrifices involved.

The same product can have different value to different customers. A premium airline seat may be worth the price to someone who needs to work during a long flight. It may be a waste of money to someone whose only concern is getting from A to B.

A practical way to think about perceived value is:

\[
\text{Perceived Value} = \text{Perceived Benefits} - \text{Perceived Costs}
\]

This is a thinking model, not a precise universal equation. Benefits may be functional, emotional, social or financial. Costs may include price, time, effort, uncertainty, switching costs and risk.

### 1.4 Marketing creates expectations; the business has to deliver

A campaign can promise fast delivery. Operations has to deliver fast delivery. A brand can promise expert support. The support team has to know what it is doing. A product page can promise an easy experience. The product cannot then make customers fight through a confusing onboarding process.

This is why marketing is cross-functional. Product, sales, operations, finance, customer support, technology and leadership all affect the promise the market experiences.

**A useful rule:** Every promise made by marketing creates an operational obligation somewhere else in the business.

### 1.5 How the definition of marketing changed

The AMA's definition has changed over time. Earlier definitions placed more emphasis on planning and executing product, price, promotion and distribution. Later definitions emphasized the wider processes and institutions that create, communicate, deliver and exchange value. The current definition explicitly includes customers, clients, partners and society. See the [AMA definition](https://www.ama.org/the-definition-of-marketing-what-is-marketing/) and the academic review [What Is Marketing? A Précis of Marketing Definitions](https://journals.sagepub.com/doi/full/10.1177/02734753241294025).

That shift matters. It reflects a broader understanding that marketing is not just a department pushing products. It is a market-facing business capability.

<details>
<summary><strong>Deeper explanation: the difference between customer value and business value</strong></summary>

Imagine a subscription service charging ₹999 per month. Customers love the product, but the company spends ₹1,400 every month to serve each subscriber. The service creates value for customers, but the economics are broken.

Now imagine a company makes excellent margins by hiding cancellation terms and charging customers after they try to leave. It may capture short-term value, but it is destroying trust and potentially breaking consumer-protection rules.

Healthy marketing tries to align:
- A real customer problem.
- An offer that solves it.
- A price customers can understand and accept.
- A delivery model that works.
- Economics that support the business.
- An experience that gives customers a reason to stay.

That alignment is harder than writing a clever headline. It is also the actual job.
</details>

### 1.6 What marketing is not

| Marketing is not… | Because… |
|---|---|
| Just advertising | Advertising is one communication tool. |
| Just social media | Social media is one possible channel. |
| Just lead generation | Leads are an intermediate outcome, not necessarily revenue or customer value. |
| Just branding | Brand is one important asset within the broader marketing system. |
| Just sales | Sales is a related commercial function with different responsibilities. |
| Just creativity | Creativity matters, but it must connect to a customer, objective and execution. |
| Just analytics | Data helps make decisions; it does not decide what matters by itself. |
| Just AI tools | Tools do not replace market understanding, strategy or accountability. |

**The blunt version:** If someone says marketing means posting daily, running Meta ads or making reels, they are describing a few activities—not the discipline.

---

## 2. History of marketing and advertising

Marketing did not begin when somebody opened a Facebook Ads account. People have been trying to make offers visible, distinguish products, build reputation and persuade buyers for thousands of years.

The history is not simply a sequence of media inventions. Each major shift changed who could reach customers, who controlled distribution, what information buyers had and how results could be measured.

### 2.1 Before modern advertising: trade, reputation and signs

Long before mass media, merchants used signs, symbols, product marks, public announcements, market stalls, demonstrations and word of mouth. Buyers often relied on reputation because they had limited ways to verify quality before purchasing.

The underlying marketing problem was already present: how does a seller get noticed, communicate what is being sold and convince a buyer that the exchange is worth making?

### 2.2 Printing and mass communication

The spread of printing made it possible to reproduce messages at scale. Newspapers, pamphlets, catalogues and posters expanded the reach of commercial communication.

Industrialization then changed the supply side. More goods could be produced, distributed and sold to larger populations. Businesses needed stronger distribution systems, product differentiation, recognizable brands and ways to create demand beyond local markets.

### 2.3 The broadcast era

Radio and television created mass audiences. A brand could communicate a message to millions of people through a relatively small number of media channels.

This made mass advertising powerful, but it also created limitations:
- Media buying could be expensive.
- Audience targeting was broad.
- Feedback was slower.
- It was difficult to know exactly which exposure caused a purchase.
- Campaigns often relied on reach, frequency, surveys and sales trends rather than person-level tracking.

Advertising also became a cultural force. It did not merely describe products; it helped shape ideas about status, lifestyle, identity and consumption. The [history of advertising overview from Johns Hopkins University Press](https://muse.jhu.edu/article/193868) traces the movement from face-to-face selling and print to radio, television, direct mail and internet communication.

### 2.4 Direct response and database marketing

Direct mail, catalogues, telephone selling, loyalty programs and customer databases made communication more targeted. A business could send different offers to different customer groups and compare response.

This helped formalize practices such as:
- List segmentation.
- Offer testing.
- Response tracking.
- Customer records.
- Repeat-purchase campaigns.
- Direct-response copywriting.

The central idea was simple: do not just broadcast a message—measure what people do after receiving it.

### 2.5 The internet changes discovery

The internet gave customers new ways to search, compare, review and buy. Websites became storefronts. Search engines became discovery systems. Email became a direct communication channel. Ecommerce reduced some geographic barriers. Online reviews gave customers a public voice.

Social networks then made communication more participatory. Customers could publish reviews, create content, criticize brands, recommend products and build communities without needing permission from the company.

### 2.6 Mobile, platforms and creator distribution

Smartphones made discovery and communication constant. Apps, mobile payments, location services and social platforms changed how people interact with brands.

Creators became important distribution partners because audiences often follow people whose expertise, taste or personality they trust. But creator reach is not automatically business impact. A creator campaign still needs audience fit, credible disclosure, a relevant offer and measurement.

### 2.7 Data, automation and AI

Modern marketing can connect ad platforms, websites, apps, CRM systems, customer support, data warehouses, automation tools and AI models.

This makes it possible to coordinate experiences and analyze behaviour in more detail. It also creates new problems:
- Tracking can be incomplete or inaccurate.
- Attribution models can assign credit differently.
- Data can be collected without meaningful understanding or consent.
- Automated systems can reproduce bias.
- Teams can optimize the metrics that are easiest to measure rather than the outcomes that matter.
- Platform changes can disrupt an entire acquisition strategy.

### 2.8 Marketing history as a series of power shifts

| Period | Main communication environment | What changed for marketers | What changed for customers |
|---|---|---|---|
| Local trade | Personal selling, signs, reputation | Local reach and personal relationships mattered. | Limited choice and information. |
| Print expansion | Newspapers, catalogues, posters | Messages could be reproduced and distributed. | More product awareness beyond local markets. |
| Industrial mass markets | Retail networks, print and national brands | Scale, distribution and brand differentiation became critical. | More standardized products and broader choice. |
| Broadcast | Radio and television | Mass reach and creative campaigns became central. | Shared media experiences and repeated brand exposure. |
| Direct/database | Mail, telephone, customer lists | Segmentation and response measurement improved. | More targeted offers, but also more direct solicitation. |
| Internet | Websites, search, email, ecommerce | Search visibility, digital conversion and analytics expanded. | Easier comparison, reviews and online purchase. |
| Social/mobile | Social networks, apps, creators | Distribution became platform-driven and participatory. | Customers could publish, review and influence at scale. |
| AI and connected systems | Automation, predictive models, assistants | Production and personalization can be accelerated. | More convenience, but new questions about privacy, authenticity and control. |

### 2.9 A visual timeline

```mermaid
timeline
    title How marketing's operating environment changed
    Ancient trade : Signs, reputation and personal selling
    Print expansion : Newspapers, posters and catalogues
    Industrial era : Mass production, retail distribution and brands
    Broadcast era : Radio, television and mass advertising
    Direct era : Mail, telephone and customer databases
    Internet era : Websites, search, email and ecommerce
    Social and mobile : Platforms, apps, creators and reviews
    AI-connected era : Automation, predictive systems and AI-assisted experiences

```

The dates overlap. New channels rarely erase old ones. Television still matters. Retail still matters. Human sales still matters. The point is that the available choices and the balance of power keep changing.

<details>
<summary><strong>Deeper explanation: why old channels do not simply disappear</strong></summary>

A common mistake is to assume that every new technology makes the previous one obsolete. That is not how media works.

Radio did not eliminate print. Television did not eliminate radio. The internet did not eliminate physical stores. Ecommerce did not eliminate the need for logistics, customer service or human trust.

New channels change the mix. They also create new customer habits and new competition. A channel survives when it still performs a job better than the alternatives for a particular audience or situation.

The useful question is not “Is traditional marketing dead?” It is “What job does this channel do, for which audience, at what cost, and how does it connect to the rest of the system?”
</details>

---

## 3. Marketing 1.0 through 6.0 and emerging approaches

The Marketing 1.0–6.0 framework is associated with Philip Kotler, Hermawan Kartajaya and Iwan Setiawan. It is useful for discussing how marketing orientation changes as customers, society and technology change. It is not a universally accepted scientific law or a precise chronology.

The authors' own descriptions are available through the publishers: [Marketing 3.0](https://onlinelibrary.wiley.com/doi/10.1002/9781118257883.ch1), [Marketing 5.0](https://www.wiley.com/en-us/Marketing+5.0%3A+Technology+for+Humanity-p-9781119668510) and [Marketing 6.0](https://www.wiley.com/en-in/Marketing%2B6.0%3A%2BThe%2BFuture%2BIs%2BImmersive-p-9781119835370).

### 3.1 The progression

| Framework | Main orientation | What it emphasizes | The question it asks |
|---|---|---|---|
| Marketing 1.0 | Product-centric | Product quality, features, availability and scale. | Can we make and sell the product? |
| Marketing 2.0 | Customer-centric | Customer needs, satisfaction, segmentation and relationships. | What does this customer want and value? |
| Marketing 3.0 | Values- and human-centric | Purpose, values, participation and the whole person. | What does the brand stand for beyond the transaction? |
| Marketing 4.0 | Traditional and digital connection | Connected customer behaviour and the movement between offline and online. | How does the customer discover, evaluate and interact across channels? |
| Marketing 5.0 | Technology for humanity | Using data, automation and advanced technology to improve marketing. | How can technology help us serve people better? |
| Marketing 6.0 | Immersive experiences | Physical-digital convergence and immersive experiences. | How might connected environments make experiences more interactive? |

### 3.2 What changed between the models?

**Marketing 1.0:** The business starts with the product. The assumption is that availability, quality and distribution are central. This orientation can still be useful in commodity markets, supply-constrained categories or situations where a product has a clear functional advantage.

**Marketing 2.0:** The customer becomes more central. Research, segmentation, satisfaction and relationship management matter. The company asks what different customers need rather than assuming everyone wants the same thing.

**Marketing 3.0:** The customer is treated as a human being with values and social concerns, not just a buyer. Purpose and values can become part of the brand relationship. But purpose claims must be credible. A brand cannot manufacture trust by putting a social mission in its advertising.

**Marketing 4.0:** Customers move between offline and digital touchpoints. A person may discover a product in a store, search online, read reviews, ask friends and buy through an app. Marketing needs to coordinate that connected journey.

**Marketing 5.0:** Technology can help marketers analyze data, automate tasks, personalize experiences and improve decisions. The important phrase is *for humanity*. Technology should improve customer and business outcomes, not be used just because it is fashionable.

**Marketing 6.0:** The emphasis is on immersive experiences and the convergence of physical and digital environments. This can include augmented reality, virtual environments, connected retail and interactive experiences. It is a direction and strategic lens, not a requirement that every company build a metaverse.

### 3.3 Do not treat the models as a maturity ladder

A small business may be highly customer-centric without using advanced AI. A large company may use machine learning while still having a product-centric culture. A company can have an excellent immersive experience and a terrible customer support operation.

These frameworks describe different orientations and capabilities. They do not prove that a business is more advanced simply because it uses a higher number.

### 3.4 Emerging approaches

| Approach | What it means | Where it can help | What can go wrong |
|---|---|---|---|
| Community-led marketing | Customers and practitioners gather around a shared problem, interest or identity. | Trust, learning, advocacy and feedback. | A community becomes a disguised sales channel with no real value. |
| Creator-led marketing | Creators distribute ideas and recommendations to audiences they have built. | Cultural relevance, niche reach and credible demonstration. | Poor audience fit, undisclosed sponsorship or fake engagement. |
| Privacy-first marketing | Design marketing and measurement around responsible data use and consent. | Trust and long-term data practices. | Treating consent banners as a substitute for responsible design. |
| First-party data strategy | Build direct relationships and collect data from customers with appropriate transparency and permissions. | Lifecycle communication, service and personalization. | Collecting more data than needed or assuming first-party data is automatically ethical. |
| Product-led growth | Product experience itself helps acquire, activate, retain or expand customers. | Software and products where value can be experienced directly. | Expecting the product to sell itself without onboarding, positioning or support. |
| Experience-led marketing | Treat the full customer experience as part of the brand promise. | Services, retail, hospitality and subscription products. | Spending on spectacle while the basic experience remains broken. |
| AI-assisted marketing | Use AI to support research, creation, analysis and operations. | Speed, synthesis, scale and workflow assistance. | Confident errors, generic output, privacy issues and weak human review. |
| Agentic workflows | AI systems perform multi-step tasks using tools and defined permissions. | Repetitive workflows with clear inputs, outputs and safeguards. | Giving systems too much authority without testing, monitoring or approval. |

**The useful lesson:** New technology changes what is possible. It does not remove the need to understand the customer, the market or the economics.

---

# PART II — UNDERSTAND THE MARKETING LANDSCAPE

## 4. Traditional vs digital marketing

Traditional and digital marketing are usually described as two channel groups. The distinction is useful, but it can become misleading when people treat one as old and the other as automatically better.

A billboard can be the right channel for a local launch. Search advertising can be the right channel for someone actively looking for a solution. A webinar can help explain a complicated B2B product. A retail demonstration can help someone understand a product that is difficult to evaluate online.

The channel should follow the customer and the job—not the other way around.

### 4.1 Traditional channels

Traditional channels commonly include television, radio, newspapers, magazines, outdoor media, direct mail, events, sponsorships, retail displays and print collateral.

Their strengths are not imaginary. They can create broad awareness, physical visibility, local frequency, shared cultural moments and tangible experiences. Some audiences are easier to reach through these channels than through digital targeting.

Their limitations are also real. Buying media may require substantial budgets. Audience targeting may be broad. Measurement can depend on surveys, panels, circulation estimates, geographic comparisons or sales trends. Feedback may arrive more slowly.

### 4.2 Digital channels

Digital channels include search, websites, ecommerce, email, social media, online video, podcasts, mobile apps, marketplaces, digital communities, paid media and messaging.

Digital channels can provide faster feedback, flexible targeting, interactive experiences and detailed event data. They can also be crowded, platform-dependent and difficult to measure correctly. A dashboard full of numbers does not guarantee that the numbers represent business impact.

### 4.3 Comparison

| Dimension | Traditional channels | Digital channels |
|---|---|---|
| Reach | Can reach large or geographically defined audiences. | Can reach broad or highly specific audiences, depending on platform and data. |
| Interaction | Often one-to-many, though events and retail can be interactive. | Often interactive, with clicks, comments, searches, forms and transactions. |
| Targeting | Often based on geography, publication, program or audience estimates. | Can use contextual, behavioural, demographic and platform-defined targeting. |
| Feedback speed | May be slower or based on research and sales patterns. | Often faster through event and platform reporting. |
| Measurement | May use reach estimates, surveys, tests and market-level outcomes. | May use impressions, clicks, events, conversions and modeled attribution. |
| Experience | Physical presence and shared media can be powerful. | Personalization, convenience and direct interaction can be powerful. |
| Risks | Waste from broad reach and difficult attribution. | Fraud, privacy, platform dependence, tracking gaps and attention saturation. |

### 4.4 Paid, owned, earned and shared media

A second way to classify channels is by the organization's relationship to distribution.

| Media | Meaning | Examples |
|---|---|---|
| Paid | The organization pays for distribution or placement. | Search ads, paid social, TV spots, sponsorships. |
| Owned | The organization controls the channel or asset. | Website, app, email list, product documentation. |
| Earned | Other people or organizations give attention voluntarily. | Independent press coverage, reviews, organic mentions. |
| Shared | People distribute or discuss content through social networks and communities. | Shares, community posts, conversations and user-generated content. |

These categories can overlap. A paid creator partnership may generate shared discussion and earned press. A brand's own social account is owned media, while the paid boost behind a post is paid media.

### 4.5 Choosing a channel

A channel decision should answer six questions:

1. **Audience:** Does the target customer actually use this channel?
2. **Intent:** Are they discovering a problem, researching options or ready to buy?
3. **Complexity:** Does the offer need explanation, demonstration or a human conversation?
4. **Economics:** What does it cost to reach and convert the right customer?
5. **Capability:** Can the business create the content, creative and experience the channel requires?
6. **Measurement:** Can the team observe meaningful outcomes, not just activity?

### 4.6 Example: selling a high-consideration product

Imagine a company selling expensive industrial equipment. A short social ad might create awareness, but a buyer may still need technical specifications, a demonstration, a business case, procurement approval and a service agreement.

A more realistic channel system could be:
- Industry event for discovery and credibility.
- Technical content for education.
- Search visibility for active research.
- Sales outreach for account-specific conversations.
- Product demonstration for evaluation.
- Case studies for risk reduction.
- Customer success for adoption and retention.

The channels have different jobs. The strategy is the system connecting them.

```mermaid
flowchart TD
    A["Audience and buying context"] --> B["Awareness channels"]
    B --> C["Education and evaluation"]
    C --> D["Sales or self-serve conversion"]
    D --> E["Delivery and customer experience"]
    E --> F["Retention and advocacy"]
    G["Measurement and customer feedback"] -.-> B
    G -.-> C
    G -.-> D
    G -.-> E
    G -.-> F


    %% Colour system: distinct stages, consistent visual hierarchy.
    classDef blue fill:#DBEAFE,stroke:#1D4ED8,color:#1E3A8A,stroke-width:2px;
    classDef teal fill:#CCFBF1,stroke:#0F766E,color:#134E4A,stroke-width:2px;
    classDef purple fill:#EDE9FE,stroke:#6D28D9,color:#4C1D95,stroke-width:2px;
    classDef orange fill:#FFEDD5,stroke:#C2410C,color:#7C2D12,stroke-width:2px;
    classDef green fill:#DCFCE7,stroke:#15803D,color:#14532D,stroke-width:2px;
    classDef rose fill:#FFE4E6,stroke:#BE123C,color:#881337,stroke-width:2px;
    classDef slate fill:#E2E8F0,stroke:#475569,color:#1E293B,stroke-width:2px;
    class A teal;
    class B green;
    class C blue;
    class D purple;
    class E orange;
    class F rose;
    class G slate;
```

---

## 5. Marketing vs sales vs advertising vs branding

These words get mixed together constantly. That creates bad job descriptions, broken teams and arguments about who owns a lead.

They are connected functions, but they do different work.

### 5.1 Marketing

Marketing understands the market, chooses the customers the business should serve, helps shape the offer, establishes positioning, creates demand, supports conversion and builds customer relationships.

Marketing asks: **Which customers should we serve, what value should we offer them, and how do we build a repeatable way to reach and retain them?**

### 5.2 Sales

Sales works directly with potential buyers and customers to understand needs, qualify opportunities, explain solutions, handle objections, negotiate and close commercial relationships.

Sales asks: **Is this a good fit, what does the buyer need to decide, and how do we help them move forward?**

### 5.3 Advertising

Advertising is paid communication intended to inform, persuade or remind an audience. It can build awareness, influence perception, generate leads or drive purchases.

Advertising asks: **What message should we pay to distribute, to whom, and what response do we want?**

### 5.4 Branding

A brand is more than its name, logo or colour palette. It is the set of associations, expectations and meanings people connect with an organization or offer. Branding is the deliberate work of shaping those associations through identity, positioning, communication and experience.

Branding asks: **What should people recognize, remember, expect and believe about us?**

### 5.5 The comparison

| Function | Main responsibility | Typical outputs | What it does not own alone |
|---|---|---|---|
| Marketing | Market understanding, strategy, demand and lifecycle. | Research, positioning, campaigns, channel strategy, customer programs. | Every sales conversation or every operational experience. |
| Sales | Opportunity development and commercial conversion. | Pipeline, discovery, proposals, negotiation, closed deals. | The entire market strategy or brand system. |
| Advertising | Paid communication and distribution. | Media plans, ads, creative tests, paid reach and response. | Product-market fit or the full customer relationship. |
| Branding | Identity, meaning, reputation and consistency. | Brand strategy, identity system, narrative and brand experience. | A logo alone cannot deliver the product promise. |

### 5.6 How the functions should connect

Consider a B2B company generating demo requests.

Marketing defines the target account and customer profile, creates content and campaigns, and captures interest. Sales follows up, qualifies the opportunity and learns what the buyer needs. Product marketing improves positioning based on objections and competitive feedback. Brand makes sure the company's promise is recognizable and credible. Customer success then helps the customer realize value.

If marketing is rewarded only for lead volume, it may send sales a pile of names that will never buy. If sales never reports what happened to those leads, marketing cannot improve. If the CRM is incomplete, leadership is arguing from partial data.

The fix is operational, not motivational:
- Agree on lifecycle definitions.
- Define what qualifies a lead or opportunity.
- Assign ownership at every stage.
- Set follow-up expectations.
- Record outcomes in the CRM.
- Review conversion and quality together.
- Feed customer and sales insight back into messaging and targeting.

<details>
<summary><strong>Example: a broken marketing-to-sales handoff</strong></summary>

A campaign generates 1,000 form submissions. Marketing celebrates the lead count. Sales says most leads are irrelevant. Both teams may be telling the truth.

The missing questions are:
- How many submissions came from the target market?
- How many had a genuine problem the product solves?
- How many could afford the product?
- How many were duplicates or fake?
- How many did sales contact?
- How many became qualified opportunities?
- How many bought, and why did the others not buy?

A lead is not a customer. A form submission is not even necessarily a good lead. The system needs definitions and feedback before anyone declares victory.
</details>

---

## 6. Inbound and outbound marketing

Inbound and outbound describe the direction in which communication begins.

In inbound, the customer is drawn toward the business through something useful, relevant or discoverable. In outbound, the business initiates contact or puts a message in front of the audience.

The [AMA's marketing dictionary](https://www.ama.org/the-definition-of-marketing-what-is-marketing/) describes inbound as customers initiating contact in response to methods used to gain their attention, and outbound as the marketer initiating contact through channels such as television, radio and digital display.

### 6.1 Inbound marketing

Inbound tries to earn attention by helping people solve a problem or answer a question.

Examples include:
- Search-friendly educational content.
- Detailed guides and research.
- Webinars and events people choose to attend.
- Communities and newsletters.
- Useful tools, templates and calculators.
- Product education and documentation.

Inbound can compound. A genuinely useful article may keep attracting people long after publication. A strong community can become a source of feedback, referrals and trust.

But inbound is not free. It requires research, production, distribution, maintenance and time. Publishing a hundred generic articles does not create authority. It creates a hundred URLs.

### 6.2 Outbound marketing

Outbound takes the message to the audience.

Examples include:
- Cold email and calls.
- Direct mail.
- Paid advertising.
- Sponsorships.
- Targeted account outreach.
- Event invitations.
- Sales development.

Outbound can create conversations faster, especially when the target audience is known. It can also become intrusive and wasteful when the message is irrelevant, the list is poor or the offer does not fit.

### 6.3 Comparison

| Dimension | Inbound | Outbound |
|---|---|---|
| Who initiates? | Customer is drawn in or initiates contact. | Business initiates contact or exposure. |
| Typical assets | Content, search visibility, community, events and tools. | Outreach lists, ads, scripts, direct mail and sponsorships. |
| Time horizon | Often slower to build, can compound. | Can create faster reach, usually needs continued activity. |
| Main risk | Creating content that attracts attention but not the right audience. | Interrupting people with irrelevant messages. |
| Strong fit | Categories where people research, learn and compare. | Defined audiences, time-sensitive offers or markets requiring proactive reach. |

### 6.4 The best approach is often a combination

A B2B software company can publish an excellent guide to a business problem, rank in search, host a webinar and then have sales contact organizations that match its target profile. The content makes the conversation more informed; outbound creates a direct path to the account.

The point is not to pick a team. The point is to use the approach that fits the customer and the buying situation.

---

## 7. Performance and growth marketing

Performance marketing and growth marketing overlap, but they are not synonyms.

### 7.1 Performance marketing

Performance marketing focuses on measurable responses from marketing activity. It is commonly associated with paid channels and outcomes such as clicks, leads, purchases, installs or qualified pipeline.

A performance marketer may manage:
- Search advertising.
- Paid social.
- Display and video.
- Affiliate campaigns.
- Lead-generation campaigns.
- Conversion-focused landing pages.
- Budget pacing and bid optimization.

The operating loop is usually:

```mermaid
flowchart LR
    A["Objective and audience"] --> B["Campaign and creative"]
    B --> C["Distribution"]
    C --> D["Tracked response"]
    D --> E["Analysis"]
    E --> F["Budget and creative decisions"]
    F --> B


    %% Colour system: distinct stages, consistent visual hierarchy.
    classDef blue fill:#DBEAFE,stroke:#1D4ED8,color:#1E3A8A,stroke-width:2px;
    classDef teal fill:#CCFBF1,stroke:#0F766E,color:#134E4A,stroke-width:2px;
    classDef purple fill:#EDE9FE,stroke:#6D28D9,color:#4C1D95,stroke-width:2px;
    classDef orange fill:#FFEDD5,stroke:#C2410C,color:#7C2D12,stroke-width:2px;
    classDef green fill:#DCFCE7,stroke:#15803D,color:#14532D,stroke-width:2px;
    classDef rose fill:#FFE4E6,stroke:#BE123C,color:#881337,stroke-width:2px;
    classDef slate fill:#E2E8F0,stroke:#475569,color:#1E293B,stroke-width:2px;
    class A orange;
    class B rose;
    class C purple;
    class D blue;
    class E teal;
    class F green;
```

Performance marketing is useful because it creates a measurable feedback loop. But it can also produce a dangerous illusion: the platform reports a conversion, therefore the business grew.

Not necessarily.

A platform may claim credit for a conversion that would have happened anyway. A lead may never become a customer. A purchase may be refunded. Revenue may be high while contribution margin is negative. A campaign can look excellent under one attribution model and much weaker under another.

### 7.2 Growth marketing

Growth marketing looks across the whole customer lifecycle and uses research, experimentation and cross-functional work to improve outcomes.

It may involve:
- Acquisition channels.
- Product onboarding.
- Pricing and packaging.
- Activation.
- Retention and lifecycle messaging.
- Referral systems.
- Website and checkout conversion.
- Sales processes.
- Customer experience.
- Expansion and monetization.

Growth is not a synonym for running experiments on button colours. It is the systematic search for constraints that prevent the business from acquiring, serving and retaining customers efficiently.

### 7.3 Performance vs growth

| Performance marketing | Growth marketing |
|---|---|
| Often focused on channels and campaigns. | Focuses on the customer and business system. |
| Frequently optimizes paid distribution. | Can change product, pricing, onboarding, sales and service. |
| Common measures include CPC, CPA and ROAS. | Common measures include activation, retention, revenue, payback and lifecycle conversion. |
| Can run as a specialist function. | Usually needs cross-functional access and shared data. |

### 7.4 Worked example: why cheap leads can be expensive

The following numbers are illustrative.

Two campaigns each spend ₹1,00,000.

| Metric | Campaign A | Campaign B |
|---|---:|---:|
| Spend | ₹1,00,000 | ₹1,00,000 |
| Leads | 1,000 | 400 |
| Cost per lead | ₹100 | ₹250 |
| Qualified leads | 50 | 120 |
| Customers | 5 | 24 |
| Cost per customer | ₹20,000 | ₹4,167 |

Campaign A has the cheaper lead. Campaign B produces almost five times as many customers for the same spend.

The lesson is not that expensive leads are better. The lesson is that **cost per lead is an intermediate metric**. If the business cares about customers, measure customers. If it cares about profitable customers, measure the economics after revenue and costs.

### 7.5 The metric trap

| Metric | What it tells you | What it does not tell you by itself |
|---|---|---|
| Impressions | Recorded ad displays. | Whether people noticed or remembered the ad. |
| Clicks | Recorded clicks. | Whether the visitor was qualified or interested. |
| CTR | Clicks relative to impressions. | Whether clicks become customers. |
| CPL | Spend per lead. | Lead quality or eventual customer value. |
| CPA | Spend per defined acquisition/action. | Profitability unless the action and costs are properly defined. |
| ROAS | Attributed revenue relative to ad spend. | Incremental revenue, margin or total profitability. |
| CAC | Acquisition cost per new customer under a stated cost definition. | Whether customers stay long enough to repay the acquisition cost. |

**Do not optimize the number that is easiest to make look good. Optimize the business outcome.**

---

## 8. Product and content marketing

Product marketing and content marketing are different disciplines. They work closely because both help customers understand why an offer matters.

### 8.1 Product marketing

Product marketing connects the product to the market. It translates customer insight, competitive context and product capability into positioning, messaging, launches and commercial enablement.

A product marketer needs to understand:
- Who the product is for.
- What problem it solves.
- What customers use instead.
- Why the product is meaningfully different.
- What proof supports the claims.
- How the product should be introduced.
- What sales and customer-facing teams need to explain.

Product marketing is not just writing launch copy. It is a strategic bridge between product, marketing, sales and the customer.

### 8.2 Content marketing

Content marketing creates and distributes useful information or experiences for a defined audience. Its purpose is to attract attention, educate, build trust, support decisions and maintain relationships.

Formats include articles, videos, podcasts, research reports, newsletters, webinars, case studies, templates, tools and community resources.

Content is not valuable just because it exists. It needs:
- A defined audience.
- A real question or problem.
- A useful point of view.
- Accurate information.
- A distribution plan.
- A reason to connect to the business.
- Maintenance when the facts change.

### 8.3 How the two disciplines connect

Imagine a company selling cybersecurity software to mid-sized banks.

Product marketing researches the buyers, identifies the risks they care about, maps competitors, defines the product's positioning and prepares sales enablement.

Content marketing turns those insights into a practical security guide, a webinar with technical experts, a comparison resource and a customer case study.

The content makes the product's relevance easier to understand. Product marketing makes sure the content does not drift into generic advice or unsupported product claims.

### 8.4 Comparison

| Product marketing | Content marketing |
|---|---|
| Owns product-to-market clarity. | Owns useful content strategy and execution. |
| Focuses on audience, positioning, differentiation, launches and enablement. | Focuses on audience needs, editorial planning, production and distribution. |
| Often works closely with product and sales. | Often works closely with brand, SEO, social, design and demand teams. |
| Core question: why this product for this customer? | Core question: what useful information or experience should we create for this audience? |

---

# PART III — UNDERSTAND MARKETS AND BUSINESS MODELS

## 9. B2B, B2C, B2B2C and D2C

The business model determines who pays, who uses, who influences the decision and how the offer reaches the customer. That changes the entire marketing system.

### 9.1 B2B — Business to Business

A business sells to another business or organization.

A B2B purchase may involve a user, technical evaluator, department head, procurement team, finance approver and executive sponsor. These people may have different priorities. The user wants something that works. IT wants security and integration. Finance wants a defensible cost. Procurement wants acceptable terms. The executive wants business impact.

B2B marketing therefore needs to support multiple stakeholders and a buying process that may take weeks or months.

Common activities include:
- Account and market research.
- Thought leadership and technical education.
- Industry events.
- Account-based marketing.
- Lead and opportunity development.
- Product demonstrations.
- Business cases and customer references.
- Sales enablement.

B2B is not automatically rational and B2C is not automatically emotional. Business buyers are people too. Risk, reputation, career consequences, trust and internal politics all influence decisions.

### 9.2 B2C — Business to Consumer

A business sells to an individual consumer or household.

B2C covers a huge range: snacks, apparel, financial services, cars, education, travel and healthcare. Some purchases are low-involvement and frequent. Others are expensive, risky and heavily researched.

Marketing may need to build brand preference, create desire, make comparison easy, reduce purchase friction and support repeat behaviour.

### 9.3 B2B2C — Business to Business to Consumer

A business reaches the end consumer through another business.

For example, a software provider may power a bank's customer-facing service. A payment provider may enable a merchant's checkout. A travel platform may connect hotels with travellers.

There are at least two relationships to manage:
1. The relationship with the business partner.
2. The experience and perceived value for the end customer.

The end customer may not even know which company provides the underlying technology. That creates questions about brand visibility, data ownership, service responsibility and channel conflict.

### 9.4 D2C — Direct to Consumer

A brand sells directly to the end customer, usually through its own ecommerce site, app or store.

D2C can give a brand more direct control over customer experience, pricing, merchandising and customer relationships. It can also give the brand more direct customer data when collected and used appropriately.

But D2C is not free money. The brand may now own customer acquisition, fulfilment, returns, payments, support, inventory, fraud prevention and technology costs that a retailer or distributor previously handled.

A brand removing the middleman does not automatically remove the middleman's costs. It may simply inherit them.

### 9.5 Comparison

| Model | Seller | Buyer/payer | End user | Main marketing challenge |
|---|---|---|---|---|
| B2B | Business | Organization | Organization or its employees | Align stakeholders and justify business value. |
| B2C | Business | Individual or household | Individual or household | Build preference and make the purchase experience work. |
| B2B2C | Business through a partner | Partner, consumer or both depending on model | End consumer | Create value for the partner and the end customer. |
| D2C | Brand/manufacturer directly | Individual consumer | Individual consumer | Acquire, serve and retain customers while owning more of the operating system. |

### 9.6 A business model changes the buying journey

```mermaid
flowchart TD
    subgraph B2B["B2B buying system"]
        A1["Problem owner"] --> A2["User and technical evaluation"]
        A2 --> A3["Business case and budget"]
        A3 --> A4["Procurement and approval"]
        A4 --> A5["Purchase and implementation"]
    end
    subgraph B2C["B2C buying system"]
        B1["Need or desire"] --> B2["Discovery and comparison"]
        B2 --> B3["Purchase"]
        B3 --> B4["Use and experience"]
    end
    subgraph B2B2C["B2B2C system"]
        C1["Provider sells to partner"] --> C2["Partner distributes or embeds offer"]
        C2 --> C3["Consumer discovers and uses"]
        C3 --> C4["Provider and partner support experience"]
    end


    %% Colour system: distinct stages, consistent visual hierarchy.
    classDef blue fill:#DBEAFE,stroke:#1D4ED8,color:#1E3A8A,stroke-width:2px;
    classDef teal fill:#CCFBF1,stroke:#0F766E,color:#134E4A,stroke-width:2px;
    classDef purple fill:#EDE9FE,stroke:#6D28D9,color:#4C1D95,stroke-width:2px;
    classDef orange fill:#FFEDD5,stroke:#C2410C,color:#7C2D12,stroke-width:2px;
    classDef green fill:#DCFCE7,stroke:#15803D,color:#14532D,stroke-width:2px;
    classDef rose fill:#FFE4E6,stroke:#BE123C,color:#881337,stroke-width:2px;
    classDef slate fill:#E2E8F0,stroke:#475569,color:#1E293B,stroke-width:2px;
    class B2B,B1,C3 blue;
    class A1,B2,C4 teal;
    class A2,B3 purple;
    class A3,B4 orange;
    class A4,B2B2C green;
    class A5,C1 rose;
    class B2C,C2 slate;
```

These are simplified models. Real journeys can be much messier, but the diagram shows why a single marketing playbook cannot fit every business model.

### 9.7 A note on D2C and B2C

D2C is generally a route-to-market model within consumer commerce. B2C describes the business-to-consumer transaction. A brand can sell B2C through retailers and also sell D2C through its own channel. The terms answer slightly different questions.

For an accessible overview of ecommerce business models, see [Shopify's business model guide](https://www.shopify.com/blog/business-model). Treat commercial explainers as practical references, not as academic definitions.

---

## 10. Integrated marketing communications

Integrated marketing communications (IMC) means coordinating the organization's communication so that customers encounter a coherent message and experience across channels.

The idea became important because companies often operated advertising, public relations, sales promotion, direct marketing and personal selling as separate activities. Customers do not experience the org chart. They experience the brand.

The [Oxford Research Encyclopedia overview](https://academic.oup.com/reference/62979/reference-article-abstract/565172403) describes IMC as a coordinated business process for developing communication programs that engage stakeholders and achieve marketing objectives.

### 10.1 What integration actually means

Integration does not mean copying the same sentence into every channel. Different channels have different jobs.

A search ad may answer an immediate need. A video may demonstrate the product. A customer story may provide proof. A sales conversation may handle a specific objection. An onboarding email may help the customer get started.

The message should be consistent, but the format and depth should suit the moment.

### 10.2 Build an integrated communication system

| Step | Decision | Example |
|---|---|---|
| Objective | What business or communication outcome matters? | Increase qualified product demos. |
| Audience | Who needs to understand or act? | Operations leaders at mid-sized manufacturers. |
| Insight | What problem or tension matters to them? | Reporting is fragmented across systems. |
| Positioning | Why should they consider this offer? | One view of operational performance without replacing core systems. |
| Message | What should they understand and believe? | Connect existing data and reduce manual reporting. |
| Proof | Why should they believe it? | Demonstration, customer evidence, security documentation. |
| Channel role | What does each channel contribute? | Search captures intent; webinars explain; sales validates fit. |
| Measurement | How will the result be assessed? | Qualified demos, opportunities, conversion and revenue. |

### 10.3 Example: a product launch

A software business launches a new analytics feature.

- Product marketing clarifies the audience, use case and differentiation.
- The website explains the feature and its limits.
- A short video demonstrates the workflow.
- A technical guide explains setup.
- Paid search reaches people looking for a solution.
- Email informs existing customers.
- Sales receives a clear explanation and objection-handling material.
- Customer success helps users adopt the feature.
- Analytics tracks usage and business outcomes.

That is integrated communication. It is not just a campaign calendar.

### 10.4 Common IMC failures

- Different teams make contradictory claims.
- Advertising promises features the product does not have.
- Sales decks use outdated positioning.
- Customer support has no information about the campaign.
- The same message is repeated without adapting it to channel context.
- The team measures channel activity but not the overall objective.

**The customer should not have to reconcile the company's internal confusion.**

---

# PART IV — UNDERSTAND THE STRATEGIC FRAMEWORKS

## 11. Marketing mix: 4Ps and 7Ps

The marketing mix is a framework for examining the decisions a business controls when taking an offer to market.

The classic 4Ps are associated with E. Jerome McCarthy's *Basic Marketing: A Managerial Approach* (1960). The [Google Books record](https://books.google.com/books/about/Basic_Marketing.html?id=KoQKAQAAIAAJ) identifies the book and publication details. The 7Ps extension is associated with services marketing work by Booms and Bitner; see the [academic record for their services marketing work](https://journals.sagepub.com/doi/10.1177/001088048202300107).

### 11.1 The 4Ps

#### Product

Product means the complete offer, not just the physical object or software feature.

It includes the core job being done, functionality, quality, design, packaging, service, warranty, onboarding, support and the experience surrounding use.

A customer buying a laptop is not buying only a processor and a screen. They are also buying reliability, battery life, service support, software compatibility, portability and confidence that the device will do the job.

A feature matters when it creates a benefit the target customer values. A long feature list is not a value proposition.

#### Price

Price is what the customer gives up to obtain the offer. It is also a signal about positioning, quality, risk and market category.

Pricing decisions include:
- List price.
- Discounts and promotions.
- Subscription tiers.
- Usage-based pricing.
- Bundles.
- Payment terms.
- Freemium and trial models.
- Contract length.
- Refund and cancellation terms.

Price affects demand, revenue, margin and customer expectations. A discount can increase conversion while reducing contribution margin. A low price can attract customers but also make a premium service look less credible. A high price can signal value, but only if the offer supports the expectation.

#### Place

Place is how the customer gets access to the offer. It includes channels, distribution, availability, geographic coverage, logistics, marketplaces, stores, ecommerce and sales routes.

A great product that customers cannot find or receive reliably has a distribution problem. A premium product sold in a channel that makes it look generic may have a positioning problem.

#### Promotion

Promotion is the communication and activity used to inform, persuade and remind the market. It includes advertising, PR, sales promotion, content, social media, events, personal selling and direct communication.

Promotion should communicate a real offer to a defined audience. It cannot permanently compensate for a weak product or poor customer experience.

### 11.2 The 7Ps

Services marketing often expands the mix with People, Process and Physical Evidence.

#### People

The people delivering or supporting the service shape the experience. This includes sales teams, support staff, technicians, instructors, account managers, partners and frontline employees.

A hotel can have a beautiful website and an excellent location, but rude staff can destroy the experience. In services, people are part of the product as customers experience it.

#### Process

Process is how the service is delivered. It includes booking, payment, onboarding, fulfilment, support, escalation, returns and cancellation.

A process can create confidence or friction. If a customer needs to call three departments to solve a basic issue, the process is part of the marketing problem.

#### Physical Evidence

Services are often intangible before purchase. Customers look for evidence that helps them judge quality and reduce risk: premises, interface, documents, packaging, uniforms, reviews, certifications, demonstrations and visible proof.

For a digital product, the interface, documentation, security information and onboarding can all act as physical evidence in the broader sense of tangible cues.

### 11.3 4Ps and 7Ps side by side

| P | Core question | Example: online learning service |
|---|---|---|
| Product | What is the customer buying? | Curriculum, instruction, projects, feedback and support. |
| Price | What does it cost and how is payment structured? | One-time fee, instalments or subscription. |
| Place | Where and how is it accessed? | Website, app, live sessions and learning platform. |
| Promotion | How does the market hear about it? | Search, content, webinars, referrals and paid campaigns. |
| People | Who shapes the service experience? | Instructors, mentors, counsellors and support staff. |
| Process | How does delivery work? | Enrollment, onboarding, teaching, assessment and issue resolution. |
| Physical Evidence | What signals quality and credibility? | Sample lessons, instructor profiles, platform experience, transparent outcomes and student work. |

### 11.4 The mix is a system, not seven independent boxes

A company cannot make a premium positioning credible through promotion alone if the product, service and distribution feel low quality. A low-cost offer cannot sustain an expensive service process without sufficient margin. A product designed for self-service should not require a complex sales process for every customer.

The Ps must fit together.

```mermaid
flowchart TD
    A["Target customer and positioning"] --> B["Product"]
    A --> C["Price"]
    A --> D["Place"]
    A --> E["Promotion"]
    B --> F["Customer experience"]
    C --> F
    D --> F
    E --> F
    G["People"] --> F
    H["Process"] --> F
    I["Physical evidence"] --> F
    F --> J["Perceived value and business outcome"]


    %% Colour system: distinct stages, consistent visual hierarchy.
    classDef blue fill:#DBEAFE,stroke:#1D4ED8,color:#1E3A8A,stroke-width:2px;
    classDef teal fill:#CCFBF1,stroke:#0F766E,color:#134E4A,stroke-width:2px;
    classDef purple fill:#EDE9FE,stroke:#6D28D9,color:#4C1D95,stroke-width:2px;
    classDef orange fill:#FFEDD5,stroke:#C2410C,color:#7C2D12,stroke-width:2px;
    classDef green fill:#DCFCE7,stroke:#15803D,color:#14532D,stroke-width:2px;
    classDef rose fill:#FFE4E6,stroke:#BE123C,color:#881337,stroke-width:2px;
    classDef slate fill:#E2E8F0,stroke:#475569,color:#1E293B,stroke-width:2px;
    class A,H purple;
    class B,I blue;
    class C,J teal;
    class D green;
    class E orange;
    class F rose;
    class G slate;
```

### 11.5 Worked example: a premium coffee brand

A premium coffee brand wants to sell direct and through selected cafés.

- **Product:** Distinct roast profiles, clear origin information and consistent quality.
- **Price:** Higher than mass-market coffee, supported by quality, sourcing and experience.
- **Place:** Direct website, selected cafés and specialty retail.
- **Promotion:** Brewing education, tasting events, creator partnerships and product storytelling.
- **People:** Baristas and support staff who can explain the product.
- **Process:** Reliable roasting, fulfilment, subscription management and returns.
- **Physical Evidence:** Packaging, tasting notes, store experience and transparent sourcing information.

If the coffee arrives stale or the subscription is hard to cancel, the brand promise falls apart. The customer does not care that the marketing team had a beautiful brand deck.

---

## 12. STP: segmentation, targeting and positioning

STP stands for Segmentation, Targeting and Positioning. It is the strategic process of deciding which groups of customers matter, which groups the business will prioritize and what place the offer should occupy in their minds.

The classic academic foundation for market segmentation includes Wendell R. Smith's 1956 article, [Product Differentiation and Market Segmentation as Alternative Marketing Strategies](https://doi.org/10.1177/002224295602100102), published in the *Journal of Marketing*.

### 12.1 Segmentation: divide the market meaningfully

A market is rarely one uniform group of people. Customers may differ in their needs, budgets, buying triggers, usage patterns, risk tolerance and preferred channels.

Segmentation identifies groups whose differences matter to the business.

Common segmentation bases:

| Basis | What it examines | Example |
|---|---|---|
| Demographic | Age, income, occupation, household characteristics. | First-time home buyers. |
| Geographic | Country, region, city, climate or service area. | Businesses in a specific industrial corridor. |
| Psychographic | Values, attitudes, interests and lifestyle. | Consumers who prioritize sustainability. |
| Behavioural | Usage, frequency, loyalty, readiness and benefits sought. | Heavy users versus occasional users. |
| Firmographic | Company size, industry, revenue, location and technology. | SaaS firms with 50–500 employees. |
| Needs-based | Problems, desired outcomes and constraints. | Teams that need to automate manual reporting. |

A useful segment is not just a demographic label. “People aged 25–34” may be too broad to guide a product or campaign. “First-time managers at growing technology companies who need to learn how to manage distributed teams” is more actionable because it describes a situation and a need.

### 12.2 Targeting: choose where to compete

Once segments are identified, the business evaluates which ones are attractive and reachable.

Useful questions:
- Is the problem important?
- Is the segment large enough or valuable enough?
- Can the business reach it?
- Can the product serve it well?
- Are customers willing and able to pay?
- How strong are the alternatives?
- What is the cost to acquire and serve this segment?
- Does serving this segment fit the company's strategy?

A large segment is not automatically attractive. A small segment with a painful problem, strong willingness to pay and low competition may be a better starting point.

Common targeting approaches include:

- **Undifferentiated:** One broad offer for a broad market.
- **Differentiated:** Different offers or messages for several segments.
- **Concentrated/niche:** Focus on one or a small number of segments.
- **Micromarketing/personalized:** Adapt offers or communication for local or individual needs where appropriate and lawful.

### 12.3 Positioning: decide what you want to be known for

Positioning is the intended place an offer occupies in the mind of a target customer relative to alternatives.

It is not simply a slogan. It is the strategic answer to:
- What category are we in?
- Who are we for?
- What problem do we solve?
- What benefit matters most?
- What makes us meaningfully different?
- Why should anyone believe us?

A useful internal positioning template:

> For **[target customer]** who **[important need or situation]**, **[offering]** is a **[category or frame of reference]** that **[primary benefit]**. Unlike **[main alternative]**, it **[meaningful difference]**, supported by **[proof or reason to believe]**.

This is a thinking structure. Do not publish it mechanically as customer-facing copy.

### 12.4 Example: positioning a project management tool

A weak positioning statement:

> The best project management platform for everyone.

This says almost nothing. “Best” is an unsupported claim, “everyone” is not a useful target and “project management platform” does not explain why someone should care.

A more specific illustrative statement:

> For operations teams in growing service businesses that coordinate work across multiple client accounts, the platform provides a shared view of tasks, deadlines and ownership without forcing teams to manage work across disconnected spreadsheets.

This is more useful because it names the audience, situation, benefit and contrast. The company would still need evidence to support the claim.

### 12.5 STP as a connected process

```mermaid
flowchart LR
    A["Broad market"] --> B["Segmentation"]
    B --> C["Evaluate segments"]
    C --> D["Choose target"]
    D --> E["Positioning"]
    E --> F["Product, price, channels and message"]
    F --> G["Customer response and market feedback"]
    G --> B


    %% Colour system: distinct stages, consistent visual hierarchy.
    classDef blue fill:#DBEAFE,stroke:#1D4ED8,color:#1E3A8A,stroke-width:2px;
    classDef teal fill:#CCFBF1,stroke:#0F766E,color:#134E4A,stroke-width:2px;
    classDef purple fill:#EDE9FE,stroke:#6D28D9,color:#4C1D95,stroke-width:2px;
    classDef orange fill:#FFEDD5,stroke:#C2410C,color:#7C2D12,stroke-width:2px;
    classDef green fill:#DCFCE7,stroke:#15803D,color:#14532D,stroke-width:2px;
    classDef rose fill:#FFE4E6,stroke:#BE123C,color:#881337,stroke-width:2px;
    classDef slate fill:#E2E8F0,stroke:#475569,color:#1E293B,stroke-width:2px;
    class A teal;
    class B green;
    class C blue;
    class D purple;
    class E orange;
    class F rose;
    class G slate;
```

### 12.6 Common STP mistakes

- Segmenting by easy-to-find demographics instead of meaningful needs.
- Targeting a market because it is large, not because the business can win there.
- Claiming a difference that customers do not care about.
- Choosing a position the product cannot deliver.
- Treating the ideal customer profile as a fantasy list rather than a pattern supported by actual customer evidence.
- Failing to update positioning when the market or alternatives change.

---

## 13. AIDA, AISAS and other funnel models

Funnel models help marketers think about how people may move from first exposure to action. They are useful planning tools, but they are not literal descriptions of every human decision.

People do not always move neatly from awareness to interest to desire to purchase. They skip steps, revisit decisions, ask friends, compare products, wait for salary day, forget about the product and return six months later.

Use the model to organize thinking. Do not mistake the diagram for reality.

### 13.1 AIDA

AIDA is commonly described as Attention, Interest, Desire and Action. The model is historically associated with early sales and advertising thought; scholarly reviews trace the buying-journey concept to the late nineteenth century. See the research discussion in [Avoiding digital marketing analytics myopia](https://link.springer.com/article/10.1057/s41270-020-00098-0).

| Stage | What happens | Communication job | Example |
|---|---|---|---|
| Attention | The person notices the message. | Make the message relevant and noticeable. | A headline identifies a costly reporting problem. |
| Interest | The person wants to know more. | Explain the issue and why it matters. | A short explanation shows how manual reporting wastes time. |
| Desire | The person sees a reason to want the offer. | Connect benefits to the person's situation and provide proof. | A demonstration shows a simpler reporting workflow. |
| Action | The person takes the next step. | Make the next step clear and reduce unnecessary friction. | Book a demo or start a trial. |

AIDA is useful for structuring an ad, landing page, sales presentation or short campaign. It is less useful as a complete customer lifecycle model because it says little about onboarding, retention, referrals or repeated evaluation.

### 13.2 AISAS

AISAS stands for Attention, Interest, Search, Action and Share. It is associated with Dentsu's description of connected consumer behaviour.

The important addition is Search. After noticing something, people may investigate it online, compare alternatives and look for other people's experiences. The Share stage recognizes that customers can publish opinions after purchase and influence other buyers.

The Japanese Ministry of Land, Infrastructure, Transport and Tourism has reproduced a Dentsu AISAS explanation in a [public document](https://www.mlit.go.jp/common/001037538.pdf).

| Stage | Customer behaviour | Marketing implication |
|---|---|---|
| Attention | Notices a product, brand or problem. | Earn relevant awareness. |
| Interest | Wants to know more. | Give a reason to explore. |
| Search | Looks for reviews, comparisons and details. | Make credible information easy to find. |
| Action | Buys, signs up or takes another intended step. | Reduce friction and clarify the offer. |
| Share | Talks about or publishes the experience. | Deliver an experience worth discussing; respond to feedback. |

### 13.3 Other models

| Model | Main idea | Useful for |
|---|---|---|
| Awareness → Consideration → Conversion | Simple progression from discovery to action. | Campaign planning and reporting. |
| See → Think → Do → Care | Different audience mindsets need different communication. | Content and channel planning. |
| Awareness → Evaluation → Purchase → Experience → Loyalty | Includes what happens after the transaction. | Customer lifecycle planning. |
| AARRR | Acquisition, Activation, Retention, Referral, Revenue. | Product and growth analysis. |
| Consumer decision journey | Customers actively add and remove brands while evaluating, then continue judging after purchase. | Understanding non-linear buying behaviour. |

McKinsey's research on the [consumer decision journey](https://www.mckinsey.com/capabilities/growth-marketing-and-sales/our-insights/the-new-consumer-decision-journey) explains why a simple linear funnel is incomplete: customers can actively evaluate brands, change their consideration set and continue assessing the product after purchase.

### 13.4 Which model should you use?

Use AIDA when you are structuring a message. Use AISAS when search and sharing behaviour are important. Use a lifecycle model when you need to understand acquisition through retention. Use a customer journey map when the actual experience and touchpoints matter.

Do not force every marketing problem into one framework. Frameworks are tools, not religions.

---

## 14. Marketing funnel and customer journey

The funnel and the customer journey are related, but they answer different questions.

- The **funnel** helps quantify progression: how many people move from one defined stage to another?
- The **journey** helps explain experience: what is the person trying to do, what do they encounter, what do they think and where does friction appear?

### 14.1 A practical customer lifecycle

A common lifecycle might include:

1. Awareness.
2. Interest.
3. Consideration.
4. Intent.
5. Conversion.
6. Onboarding.
7. Value realization.
8. Retention.
9. Expansion or repeat purchase.
10. Advocacy or referral.

Not every business needs ten stages. Define stages around observable behaviour and the actual buying process.

### 14.2 Funnel example with worked numbers

The following is a fictional, illustrative funnel. It is not a benchmark.

| Stage | People | Conversion from previous stage |
|---|---:|---:|
| Website visits | 10,000 | — |
| Leads | 1,000 | 10.0% |
| Qualified leads | 300 | 30.0% |
| Sales opportunities | 120 | 40.0% |
| Customers | 30 | 25.0% |

Overall visitor-to-customer conversion:

\[
30 \div 10{,}000 \times 100 = 0.3\%
\]

Lead-to-customer conversion:

\[
30 \div 1{,}000 \times 100 = 3.0\%
\]

The stage conversion rates tell us where people drop out, but they do not tell us why. A low qualification rate may mean poor targeting, a weak offer, a misleading ad, an overly strict qualification rule or incomplete CRM data. The number points to a question; it does not answer it.

### 14.3 Visualizing the illustrative funnel

```mermaid
flowchart TD
    A["10,000 website visits"] --> B["1,000 leads · 10%"]
    B --> C["300 qualified leads · 30%"]
    C --> D["120 opportunities · 40%"]
    D --> E["30 customers · 25%"]


    %% Colour system: distinct stages, consistent visual hierarchy.
    classDef blue fill:#DBEAFE,stroke:#1D4ED8,color:#1E3A8A,stroke-width:2px;
    classDef teal fill:#CCFBF1,stroke:#0F766E,color:#134E4A,stroke-width:2px;
    classDef purple fill:#EDE9FE,stroke:#6D28D9,color:#4C1D95,stroke-width:2px;
    classDef orange fill:#FFEDD5,stroke:#C2410C,color:#7C2D12,stroke-width:2px;
    classDef green fill:#DCFCE7,stroke:#15803D,color:#14532D,stroke-width:2px;
    classDef rose fill:#FFE4E6,stroke:#BE123C,color:#881337,stroke-width:2px;
    classDef slate fill:#E2E8F0,stroke:#475569,color:#1E293B,stroke-width:2px;
    class A orange;
    class B rose;
    class C purple;
    class D blue;
    class E teal;
```

The same data is easier to compare as a volume chart. The values below are illustrative, not an industry benchmark.

#### Funnel conversion heatmap

This heatmap colours the conversion rates in this example so the weakest transitions are easy to spot. The bands are **visual scanning aids only**, not universal performance benchmarks. A healthy conversion rate depends on the business model, channel, price, audience and stage definition.

| Transition | Conversion | Visual signal | What to investigate |
|---|---:|---|---|
| Visit → lead | 10% | 🟥 Low in this example | Audience intent, offer clarity, landing-page friction and form design. |
| Lead → qualified lead | 30% | 🟨 Mid-range in this example | Targeting, lead criteria, message match and lead-source quality. |
| Qualified lead → opportunity | 40% | 🟨 Mid-range in this example | Sales follow-up, discovery quality, urgency and buying readiness. |
| Opportunity → customer | 25% | 🟧 Lower in this example | Competitive alternatives, pricing, proof, objections and sales process. |

**How to read it:** The colour does not diagnose the cause. It tells you where to investigate first. A low rate may be a real problem, a deliberate qualification filter or simply a measurement-definition issue.

```mermaid
xychart-beta
    title "Illustrative funnel volume"
    x-axis ["Visits", "Leads", "Qualified", "Opportunities", "Customers"]
    y-axis "People" 0 --> 10000
    bar [10000, 1000, 300, 120, 30]

```

### 14.4 Customer journey map

A useful journey map includes more than boxes labelled awareness and purchase.

| Journey element | What it captures |
|---|---|
| Customer goal | What the person is trying to achieve. |
| Context | What triggered the need and what constraints exist. |
| Stage | Where the person is in the decision or usage process. |
| Touchpoint | Where the interaction happens. |
| Question | What the person needs to understand. |
| Emotion/friction | What creates confidence, confusion or hesitation. |
| Action | What the person actually does. |
| Evidence | Research, analytics, observation or feedback supporting the map. |
| Opportunity | What the business could improve. |

### 14.5 Example: buying a laptop

A customer may:
- Realize their current laptop is too slow.
- Ask colleagues for recommendations.
- Search for models within a budget.
- Watch reviews.
- Compare specifications.
- Visit a store to test the keyboard.
- Check online pricing.
- Buy from an ecommerce site.
- Contact support during setup.
- Recommend or criticize the device later.

A funnel might count visits, product views, add-to-carts and purchases. A journey map explains why the customer moved between online reviews, a physical store and an ecommerce checkout.

### 14.6 Why the funnel can mislead

A funnel can hide:
- Repeat visits.
- Multiple devices.
- Offline influence.
- Word of mouth.
- Long consideration periods.
- People who buy without visiting the website.
- People who return after abandoning the process.
- The role of product experience after conversion.

Do not assume the first click or last click explains the entire decision. Google's documentation explains that attribution models distribute conversion credit in different ways; see [About attribution models in Google Ads](https://support.google.com/google-ads/answer/6259715/about-attribution-models).

---

# PART V — UNDERSTAND GROWTH AND COMMERCIAL OUTCOMES

## 15. Acquisition, activation, retention and referral

Acquisition, Activation, Retention, Referral and Revenue are often grouped under the AARRR or “pirate metrics” framework, popularized by Dave McClure. The original idea is commonly traced to his 2007 presentation; a practical explanation is available in [PostHog's AARRR guide](https://github.com/PostHog/posthog.com/blob/master/contents/product-engineers/aarrr-pirate-funnel.md).

The framework is useful because it forces teams to look beyond the first conversion.

### 15.1 Acquisition: do the right people arrive?

Acquisition is the process of bringing potential customers or users into the system.

Channels may include search, advertising, content, sales outreach, referrals, partnerships, app stores, events and marketplaces.

The important phrase is **the right people**. Getting 50,000 visitors who will never need or buy the product is not necessarily better than getting 500 people with a strong problem fit.

Useful acquisition measures include qualified traffic, leads, new accounts, new customers, customer acquisition cost and channel mix.

### 15.2 Activation: do they experience value?

Activation is the point at which a new user reaches a meaningful first experience of value.

For a collaboration tool, activation might mean inviting a teammate and completing a first shared task. For a banking app, it might mean successfully completing a first transaction. For an education platform, it might mean completing a useful lesson or submitting a first piece of work.

An account creation is often too shallow to count as activation. A person can sign up, look around for 30 seconds and never return.

The business needs to identify the behaviour that signals the customer has begun to receive value.

### 15.3 Retention: do they come back?

Retention measures whether customers continue using, buying or subscribing over time.

Retention is influenced by:
- Product quality.
- Habit and frequency of need.
- Customer support.
- Price and perceived value.
- Switching costs.
- Onboarding.
- Reliability.
- Competitive alternatives.
- Changes in the customer's situation.

If customers leave because the product does not solve the problem, more acquisition will not fix the root cause. It will just keep filling a leaking bucket.

### 15.4 Referral: do they bring others?

Referral happens when customers recommend, invite or introduce others to the product or service.

Referral can be driven by:
- A product that creates a genuinely good experience.
- Social identity or community.
- Network effects.
- Incentives.
- Professional reputation.
- Convenience for inviting others.

Referral programs can help, but incentives do not turn a poor product into a loved product.

### 15.5 Revenue: does the business capture value?

Revenue includes the money generated through subscriptions, transactions, usage, services, licensing, advertising, commissions or other models.

A business should connect revenue to customer behaviour and cost. A customer who pays once and immediately churns may be less valuable than a customer who pays less initially but stays for years.

### 15.6 AARRR system

```mermaid
flowchart LR
    A["Acquisition"] --> B["Activation"]
    B --> C["Retention"]
    C --> D["Revenue"]
    C --> E["Referral"]
    E --> A
    D --> F["Resources to improve product and experience"]
    F --> B
    F --> C


    %% Colour system: distinct stages, consistent visual hierarchy.
    classDef blue fill:#DBEAFE,stroke:#1D4ED8,color:#1E3A8A,stroke-width:2px;
    classDef teal fill:#CCFBF1,stroke:#0F766E,color:#134E4A,stroke-width:2px;
    classDef purple fill:#EDE9FE,stroke:#6D28D9,color:#4C1D95,stroke-width:2px;
    classDef orange fill:#FFEDD5,stroke:#C2410C,color:#7C2D12,stroke-width:2px;
    classDef green fill:#DCFCE7,stroke:#15803D,color:#14532D,stroke-width:2px;
    classDef rose fill:#FFE4E6,stroke:#BE123C,color:#881337,stroke-width:2px;
    classDef slate fill:#E2E8F0,stroke:#475569,color:#1E293B,stroke-width:2px;
    class A purple;
    class B blue;
    class C teal;
    class D green;
    class E orange;
    class F rose;
```

Different versions order Revenue and Referral differently. The key is to measure the behaviours that matter for the specific business rather than worship the acronym.

### 15.7 Worked example: subscription product

Illustrative example:

- 2,000 people start a free trial.
- 800 complete the activation event.
- 200 become paying customers.
- 150 of those customers remain after the first renewal period.

Calculations:

Activation rate:

\[
800 \div 2{,}000 \times 100 = 40\%
\]

Trial-to-paid conversion:

\[
200 \div 2{,}000 \times 100 = 10\%
\]

Early paid retention:

\[
150 \div 200 \times 100 = 75\%
\]

These figures are only useful if the team defines the trial, activation event, payment event and retention period consistently. A dashboard that changes the definition every month is not measurement. It is decoration.

---

## 16. Demand generation vs demand capture

Demand generation and demand capture are two different jobs in the market.

### 16.1 Demand generation

Demand generation creates awareness, understanding and preference among people who may not be ready to buy today.

It may involve:
- Brand campaigns.
- Category education.
- Research reports.
- Thought leadership.
- Communities.
- Events.
- Creator partnerships.
- Product education.
- Useful content and tools.

The goal is to make the problem, category and brand more familiar and relevant. It can influence future consideration, even when a person does not click an ad or submit a form immediately.

### 16.2 Demand capture

Demand capture reaches people who are already expressing intent or actively evaluating solutions.

It may involve:
- Search advertising.
- High-intent SEO pages.
- Product comparison pages.
- Marketplace listings.
- Review platforms.
- Sales conversations.
- Demo requests.
- Trial and checkout flows.

The goal is to convert existing interest into a commercial action.

### 16.3 Comparison

| Dimension | Demand generation | Demand capture |
|---|---|---|
| Audience state | May not be actively shopping. | Already showing intent or evaluating options. |
| Main job | Build awareness, category understanding and preference. | Help an interested buyer take the next step. |
| Common channels | Brand media, content, community, research, events. | Search, comparison pages, sales, marketplaces, demos. |
| Feedback | Often slower and harder to attribute. | Often closer to observable conversion. |
| Failure mode | Attention without a path to action. | Competing for existing demand without building future preference. |

### 16.4 Why both matter

If a company only captures demand, it may compete for the same high-intent audience as every rival. It can become dependent on expensive search terms, marketplace rankings or sales outreach.

If it only generates demand, it may educate the market but fail to provide a clear route to purchase.

The mix depends on category maturity, brand awareness, buying cycle, market size, sales model and budget.

### 16.5 Example: a new category

Imagine a company selling a new kind of energy management software. Many potential buyers do not yet know the category or understand the savings opportunity.

Demand generation might include:
- A report explaining energy waste.
- A webinar showing how facilities teams measure consumption.
- A calculator estimating potential savings.
- Industry partnerships and events.

Demand capture might include:
- Search pages for energy management software.
- Comparison guides.
- Demo requests.
- Sales outreach to facilities leaders already evaluating solutions.

The first group helps create the market's understanding. The second helps convert people who are already looking.

---

## 17. Marketing objectives and business alignment

Marketing should not operate as a factory producing activity reports. The business needs to know what outcome the activity is meant to change.

“Get more leads” is not a business strategy. “Increase profitable revenue from a defined customer segment while maintaining a sustainable acquisition payback” is much closer to a useful objective.

### 17.1 Start with the business outcome

Common business goals include:
- Profitable revenue growth.
- Entering a new market.
- Increasing market share.
- Launching a new product.
- Improving adoption.
- Reducing churn.
- Increasing repeat purchase.
- Growing qualified sales pipeline.
- Improving customer lifetime value.
- Strengthening brand preference or awareness among a defined audience.

The business goal should be specific enough to guide decisions.

### 17.2 Translate business goals into marketing objectives

Example:

**Business goal:** Grow subscription revenue in a defined market.

**Marketing objective:** Acquire more qualified customers while improving trial activation and keeping acquisition payback within the business's approved threshold.

**Marketing work:** Improve positioning, capture high-intent demand, educate the audience, improve trial onboarding and support lifecycle communication.

**Measures:** Qualified trials, activation rate, trial-to-paid conversion, CAC, payback period, retention and expansion revenue.

The chain should be visible:

```mermaid
flowchart TD
    A["Business goal"] --> B["Marketing objective"]
    B --> C["Customer and market strategy"]
    C --> D["Programs and channel activity"]
    D --> E["Customer behaviour"]
    E --> F["Marketing and business metrics"]
    F --> G["Decision: scale, fix, stop or investigate"]
    G --> C


    %% Colour system: distinct stages, consistent visual hierarchy.
    classDef blue fill:#DBEAFE,stroke:#1D4ED8,color:#1E3A8A,stroke-width:2px;
    classDef teal fill:#CCFBF1,stroke:#0F766E,color:#134E4A,stroke-width:2px;
    classDef purple fill:#EDE9FE,stroke:#6D28D9,color:#4C1D95,stroke-width:2px;
    classDef orange fill:#FFEDD5,stroke:#C2410C,color:#7C2D12,stroke-width:2px;
    classDef green fill:#DCFCE7,stroke:#15803D,color:#14532D,stroke-width:2px;
    classDef rose fill:#FFE4E6,stroke:#BE123C,color:#881337,stroke-width:2px;
    classDef slate fill:#E2E8F0,stroke:#475569,color:#1E293B,stroke-width:2px;
    class A teal;
    class B green;
    class C blue;
    class D purple;
    class E orange;
    class F rose;
    class G slate;
```

### 17.3 SMART objectives

SMART is a useful test for objectives:

- **Specific:** Does it say what should change?
- **Measurable:** Can progress be assessed?
- **Achievable:** Is it plausible given resources and constraints?
- **Relevant:** Does it support a business priority?
- **Time-bound:** Is there a defined period?

SMART does not make a bad strategy good. It makes an objective easier to understand and evaluate.

### 17.4 Metrics hierarchy

| Level | Example | Why it matters |
|---|---|---|
| Business outcome | Profitable recurring revenue. | What the organization ultimately needs. |
| Marketing outcome | More qualified new customers at sustainable economics. | What marketing is expected to contribute. |
| Lifecycle outcome | Higher activation and retention. | Whether customers receive and continue to receive value. |
| Channel indicator | Search CTR, email click rate, ad CPC. | Whether a particular channel or message is behaving as expected. |
| Operational indicator | Lead response time, tracking completeness, campaign cycle time. | Whether the system can execute reliably. |

A channel metric is not automatically a business metric. A campaign can increase CTR and reduce sales. A campaign can reduce CPL and increase low-quality leads. Metrics need context.

### 17.5 Core formulas with explanations

| Metric | Formula | What it answers |
|---|---|---|
| CTR | Clicks ÷ impressions × 100 | What share of recorded impressions generated clicks? |
| CPC | Ad spend ÷ clicks | What did each recorded click cost? |
| CPM | Ad spend ÷ impressions × 1,000 | What did a thousand impressions cost? |
| CPL | Relevant marketing spend ÷ leads | What did each defined lead cost? |
| CPA | Relevant spend ÷ defined acquisitions/actions | What did each defined action cost? |
| Conversion rate | Conversions ÷ eligible visitors or users × 100 | What share completed the defined action? |
| ROAS | Attributed revenue ÷ ad spend | How much attributed revenue was reported per unit of ad spend? |
| CAC | Acquisition-related sales and marketing costs ÷ new customers | What did it cost to acquire a new customer under this cost definition? |
| Retention rate | Retained customers ÷ eligible starting customers × 100 | What share of the starting group remained? |
| Churn rate | Customers lost ÷ eligible starting customers × 100 | What share of the starting group was lost? |

### 17.6 Worked calculation: ROAS is not profit

Illustrative campaign:

- Advertising spend: ₹1,00,000.
- Revenue attributed by the ad platform: ₹4,00,000.
- Product and fulfilment costs: ₹2,20,000.
- Payment, returns and other variable costs: ₹40,000.

ROAS:

\[
₹4{,}00{,}000 \div ₹1{,}00{,}000 = 4.0
\]

So the campaign reports 4.0x ROAS.

But the simplified contribution after the listed costs is:

\[
₹4{,}00{,}000 - ₹2{,}20{,}000 - ₹40{,}000 - ₹1{,}00{,}000 = ₹40{,}000
\]

That ₹40,000 is not necessarily net profit. We have not included every fixed cost, salary, tax or overhead. The example simply shows why a 4x ROAS does not mean 4x profit.

### 17.7 Attribution: why the numbers disagree

A customer may see a video, search for the brand, read a review, click a retargeting ad and then purchase. Which channel gets credit?

Different attribution models answer differently:
- First-click gives credit to the first recorded touchpoint.
- Last-click gives credit to the last recorded touchpoint.
- Linear distributes credit across touchpoints.
- Position-based gives more weight to selected positions.
- Data-driven approaches use modeled evidence to distribute credit.

No model is a perfect record of causality. It is a way to allocate credit under a set of assumptions. Google's [attribution documentation](https://support.google.com/google-ads/answer/6259715/about-attribution-models) explains how model selection affects reported conversions and bidding.

A sensible measurement system combines:
- Platform reporting.
- Analytics events.
- CRM outcomes.
- Finance data.
- Customer research.
- Experiments or incrementality tests where feasible.

### 17.8 The rule for setting targets

Do not invent a 30% improvement because it looks ambitious in a presentation. Start with a baseline, understand the economics, identify the constraint and estimate what is realistically possible. If the baseline is unknown, the first objective may be to establish reliable measurement.

---

# PART VI — UNDERSTAND THE PROFESSION AND ITS RESPONSIBILITIES

## 18. Marketing terminology and glossary

Marketing uses a lot of shorthand. Some terms are useful. Some are abused until they stop meaning anything. This glossary gives a working definition and context.

| Term | Practical meaning |
|---|---|
| A/B test | A controlled comparison of variants to estimate the effect of a change. |
| AARRR | Acquisition, Activation, Retention, Referral and Revenue; a lifecycle measurement framework. |
| Account-based marketing (ABM) | Coordinated marketing and sales activity focused on selected accounts. |
| Activation | The point at which a user experiences a meaningful first value from a product or service. |
| Attribution | A method for assigning credit to marketing touchpoints or channels. |
| Audience | The people a message, offer or experience is intended to reach. |
| Awareness | The extent to which a person recognizes or knows about a brand, product or issue. |
| Brand | The associations, expectations and meanings connected to an organization or offer. |
| Brand equity | The value associated with brand knowledge and how it affects customer response. |
| Brand positioning | The intended relative place of a brand in the target audience's mind. |
| CAC | Customer acquisition cost, calculated using a stated set of acquisition costs and new customers. |
| Campaign | A coordinated set of activities designed to achieve a defined marketing objective. |
| Churn | The loss of customers, subscribers or revenue over a defined period. |
| Cohort | A group of people who share a defined starting event or characteristic, often analyzed over time. |
| Consideration | The stage or state in which a person evaluates possible solutions. |
| Conversion | Completion of a defined desired action. |
| Conversion rate | The proportion of eligible people who complete that action. |
| CRM | Customer relationship management: the practices and systems used to manage customer interactions and data. |
| CTA | Call to action: a prompt that tells the audience what to do next. |
| Customer journey | The sequence of experiences and decisions around a customer goal. |
| Customer lifetime value (LTV/CLV) | An estimate of the value generated by a customer relationship over time. |
| Demand capture | Activity that converts existing buying intent. |
| Demand generation | Activity that builds awareness, understanding and future demand. |
| Differentiation | A meaningful way an offer is distinct from alternatives. |
| Distribution | The route through which a product, service or message reaches an audience. |
| Engagement | A defined interaction with content, product or brand; always specify how it is measured. |
| Funnel | A simplified model of progression through defined stages. |
| Go-to-market (GTM) | The coordinated plan for bringing an offer to a market. |
| ICP | Ideal customer profile, commonly used in B2B to describe the type of organization best suited to an offer. |
| Impression | A recorded instance of an ad or content being displayed. |
| Inbound marketing | Attracting people through useful, relevant or discoverable resources and experiences. |
| Lead | A person or organization that has entered a defined interest or qualification process. |
| Lead qualification | Assessing whether a lead fits the target profile and has a relevant need or buying potential. |
| LTV:CAC | A comparison between estimated customer lifetime value and acquisition cost; meaningful only when both are defined consistently. |
| Market share | A company's sales or volume as a proportion of a defined market. |
| Marketing mix | A framework for examining offer, price, distribution and communication decisions. |
| Messaging | The language and claims used to communicate value. |
| NPS | Net Promoter Score, a survey-based measure derived from responses to a recommendation question; not a direct measure of revenue or loyalty by itself. |
| Outbound marketing | Marketing activity in which the organization initiates contact or exposure. |
| Positioning | The intended place an offer occupies relative to alternatives in a target customer's mind. |
| Qualified lead | A lead meeting the organization's stated qualification criteria. |
| Retention | The continuation of customer relationship, subscription or product use over time. |
| ROAS | Return on ad spend: attributed revenue divided by advertising spend. |
| Segmentation | Dividing a market into groups with meaningful differences. |
| Share of voice | A measure of a brand's presence relative to competitors in a defined channel or context. |
| Targeting | Selecting the segment or audience the business will prioritize. |
| Touchpoint | An interaction between a customer and an organization or its offer. |
| Value proposition | The reason a target customer should choose an offer. |

### Terms that are commonly confused

| Do not confuse | Difference |
|---|---|
| Reach vs impressions | Reach estimates unique people/accounts exposed; impressions count recorded exposures. |
| Leads vs customers | A lead is a potential buyer in a process; a customer has completed a defined commercial relationship. |
| Revenue vs profit | Revenue is income from sales; profit is what remains after relevant costs. |
| ROAS vs ROI | ROAS compares attributed revenue with ad spend; ROI compares return with investment using a defined cost and benefit basis. |
| Brand awareness vs brand preference | Knowing a brand exists is not the same as choosing it. |
| Traffic vs demand | Traffic is visits; demand is the market's desire and ability to buy. |
| Engagement vs business impact | An interaction may be interesting but may not contribute to the business outcome. |
| Correlation vs causation | Two things moving together does not prove one caused the other. |
| Attribution vs incrementality | Attribution allocates credit; incrementality estimates what happened because of the marketing activity. |

---

## 19. Marketing departments and career paths

Marketing teams are not built from one universal org chart. A five-person startup, a consumer brand, an enterprise software company and a global bank will organize marketing differently.

The structure should reflect the business model, customer, product complexity, channel mix and stage of growth.

### 19.1 Common marketing functions

| Function | What the team actually does | Typical work |
|---|---|---|
| Brand marketing | Builds meaning, familiarity, preference and reputation. | Brand strategy, campaigns, identity, research and brand tracking. |
| Product marketing | Connects product capability to market need and commercial value. | Positioning, messaging, launches, competitive insight and sales enablement. |
| Performance marketing | Runs measurable paid acquisition and campaign activity. | Media buying, budget management, tracking, creative tests and optimization. |
| Growth marketing | Finds and removes constraints across the customer lifecycle. | Experiments, funnel analysis, activation, retention and referral. |
| Content marketing | Creates useful content for a defined audience and business objective. | Editorial strategy, writing, video, research, distribution and maintenance. |
| SEO | Improves discoverability in organic search. | Technical SEO, content, information architecture and search analysis. |
| Social media | Manages social presence, publishing and platform relationships. | Editorial calendars, community engagement, platform strategy and reporting. |
| PR and communications | Manages public communication and reputation. | Media relations, announcements, issues response and executive communication. |
| Demand generation | Builds and converts demand, especially in B2B environments. | Campaigns, events, nurture programs and pipeline programs. |
| Lifecycle/CRM | Communicates with customers across their relationship with the business. | Onboarding, engagement, renewal, win-back and retention programs. |
| Marketing operations | Makes marketing systems, data and processes work reliably. | CRM, automation, governance, integrations, routing and reporting operations. |
| Marketing analytics | Turns data into decisions and measurement. | Dashboards, research, attribution, experimentation and business analysis. |
| Creative | Develops concepts and assets that express the strategy. | Copy, design, video, art direction and production. |
| Partnerships | Builds distribution and value through other organizations. | Co-marketing, affiliates, channel partners and ecosystem programs. |

### 19.2 Common career paths

**Specialist:** Develop deep capability in one discipline, such as paid media, SEO, lifecycle, content, product marketing, analytics or marketing operations.

**Generalist:** Work across multiple disciplines. This is common in startups and small teams, where the marketer must understand the whole system and execute across several channels.

**Manager:** Lead people, budgets, priorities, processes and delivery. Good management is not just assigning tasks; it means creating the conditions for the team to do good work.

**Director or head of function:** Own a larger capability, connect it to business strategy and coordinate multiple teams.

**CMO or senior marketing leader:** Own the organization's marketing direction, market understanding, brand and demand strategy, team capability, budget and commercial contribution.

**Independent practitioner:** Work as a consultant, freelancer, agency operator, creator or specialist partner.

### 19.3 Skills that travel across marketing roles

- Customer and market research.
- Clear writing and communication.
- Commercial and financial literacy.
- Analytical thinking and data literacy.
- Creative judgment.
- Experiment design.
- Project and stakeholder management.
- Technical fluency.
- Understanding of customer experience.
- Ethical decision-making.

### 19.4 What actually proves marketing capability?

A job title does not prove competence. A certificate does not prove that someone can make good decisions under real constraints.

Better evidence includes:
- A strategy with a clear rationale.
- Research with transparent methods.
- A campaign with a defined audience and objective.
- A working automation or measurement system.
- A portfolio that explains decisions and trade-offs.
- A case study with verifiable outcomes.
- Evidence of collaboration with product, sales, finance or operations.
- Honest documentation of what the person personally did.

A strong marketer can explain not only what they did, but why they did it, what they expected, what happened, what they learned and what they would change.

---

## 20. Marketing ethics and responsible persuasion

Marketing influences decisions. That creates responsibility. A tactic does not become good just because it increases conversions.

A marketer can use psychology to make information easier to understand, reduce uncertainty and help a customer choose. Or they can use it to create false urgency, hide fees, exploit insecurity and make cancellation difficult.

Those are not the same thing.

### 20.1 Truthful claims and evidence

Claims in advertising should be truthful, not misleading and supported by evidence. The [US Federal Trade Commission's advertising guidance](https://www.ftc.gov/business-guidance/advertising-marketing) explains these standards in the US context.

Examples of claims that need care:
- “Best in India.”
- “Guaranteed placement.”
- “Save 50%.”
- “Clinically proven.”
- “Trusted by 10,000 companies.”
- “Results in 30 days.”
- “Number one platform.”

A claim may be explicit or implied. A footnote does not necessarily fix a misleading headline. A testimonial does not prove that the result is typical. A graph can mislead through selective axes or missing context.

The correct process is to identify the exact claim, gather evidence that supports it, understand the limits of that evidence and present it clearly.

### 20.2 Testimonials, influencers and sponsored content

A customer testimonial is a person's experience, not automatic scientific proof. If an influencer receives money, free products, discounts or another material benefit, the relationship may need to be disclosed.

In India, the [Advertising Standards Council of India's code and guidelines](https://www.ascionline.in/the-asci-code-guidelines/) include disclosure expectations for influencer advertising. ASCI identifies labels such as Advertisement, Ad, Sponsored, Collaboration and Partnership, and explains that material connections can require disclosure even when compensation is not cash.

Rules differ by jurisdiction and may change. Marketers should check current local requirements rather than copying a disclosure practice from another country.

### 20.3 Privacy and data

Marketing systems often process personal data: email addresses, phone numbers, location, browsing behaviour, purchase history, preferences and sometimes sensitive information.

Responsible data practices include:
- Collecting only what is needed for a clear purpose.
- Explaining how data will be used.
- Respecting consent and applicable legal requirements.
- Protecting access and storage.
- Avoiding unnecessary sharing.
- Providing appropriate choices and opt-outs.
- Reviewing vendors and integrations.
- Deleting or retaining data according to defined policies.

For India, the [Digital Personal Data Protection Act, 2023](https://www.indiacode.nic.in/indiacode/handle/123456789/22037?view_type=browse) is an important primary legal reference. This document is educational, not legal advice; applicability, commencement notifications, rules and sector-specific obligations should be checked against current official sources.

### 20.4 Dark patterns

Dark patterns are interface or communication designs that steer, confuse, pressure or trap people into choices they might not otherwise make.

Examples include:
- Making cancellation much harder than signup.
- Hiding mandatory fees until the last step.
- Preselecting unwanted add-ons.
- Using fake countdown timers.
- Making privacy choices confusing.
- Disguising advertisements as independent editorial content.
- Making the “accept” option prominent while hiding a meaningful refusal option.

The [FTC's 2022 report, Bringing Dark Patterns to Light](https://www.ftc.gov/reports/bringing-dark-patterns-light), documents practices that can impair consumer choice, including hidden terms, deceptive subscription flows and designs that steer people into sharing data.

### 20.5 Targeting and vulnerability

Targeting can improve relevance, but it can also exploit people.

Marketers should be especially careful when communicating with:
- Children.
- People in financial distress.
- People dealing with health problems.
- People facing grief, insecurity or other vulnerable situations.
- Audiences who may not understand the risks or terms of an offer.

The question is not only whether a message can persuade. It is whether the persuasion respects the audience's ability to make an informed decision.

### 20.6 AI, synthetic media and authenticity

AI-generated text, images, voices and video can speed up production. They can also create fake testimonials, impersonation, fabricated evidence, misleading demonstrations and privacy risks.

Before using AI-generated material, consider:
- Is it accurate?
- Does it imply a real person said or did something they did not?
- Do we have rights to use the source material?
- Is the audience likely to be misled?
- Does it expose confidential or personal data?
- Is human review appropriate?
- Should the synthetic nature of the material be disclosed?

### 20.7 A practical ethics test

```mermaid
flowchart TD
    A["Is the claim accurate?"] --> B{"Can we substantiate it?"}
    B -- No --> X["Do not publish or rewrite the claim"]
    B -- Yes --> C{"Are material terms and costs clear?"}
    C -- No --> Y["Make the terms visible"]
    C -- Yes --> D{"Is data used responsibly?"}
    D -- No --> Z["Fix consent, purpose or data handling"]
    D -- Yes --> E{"Can the audience make a free, informed choice?"}
    E -- No --> W["Remove pressure or deceptive design"]
    E -- Yes --> F["Review, approve and monitor"]


    %% Colour system: distinct stages, consistent visual hierarchy.
    classDef blue fill:#DBEAFE,stroke:#1D4ED8,color:#1E3A8A,stroke-width:2px;
    classDef teal fill:#CCFBF1,stroke:#0F766E,color:#134E4A,stroke-width:2px;
    classDef purple fill:#EDE9FE,stroke:#6D28D9,color:#4C1D95,stroke-width:2px;
    classDef orange fill:#FFEDD5,stroke:#C2410C,color:#7C2D12,stroke-width:2px;
    classDef green fill:#DCFCE7,stroke:#15803D,color:#14532D,stroke-width:2px;
    classDef rose fill:#FFE4E6,stroke:#BE123C,color:#881337,stroke-width:2px;
    classDef slate fill:#E2E8F0,stroke:#475569,color:#1E293B,stroke-width:2px;
    class A,E orange;
    class B,W rose;
    class X,F purple;
    class C blue;
    class Y teal;
    class D green;
    class Z slate;
```

**The blunt test:** If the campaign only works because people misunderstand the offer, the campaign is bullshit. If customers need a lawyer to understand the checkout, fix the checkout.

---

# FORMULA SHEET

These formulas are useful only when the numerator, denominator, time period and data source are defined consistently.

| Metric | Formula | Example |
|---|---|---|
| CTR | Clicks ÷ impressions × 100 | 500 clicks ÷ 20,000 impressions = 2.5% |
| CPC | Ad spend ÷ clicks | ₹10,000 ÷ 500 = ₹20 |
| CPM | Ad spend ÷ impressions × 1,000 | ₹10,000 ÷ 20,000 × 1,000 = ₹500 |
| CPL | Relevant spend ÷ leads | ₹20,000 ÷ 200 = ₹100 |
| CPA | Relevant spend ÷ acquisitions | ₹50,000 ÷ 25 = ₹2,000 |
| Conversion rate | Conversions ÷ eligible audience × 100 | 50 purchases ÷ 1,000 visits = 5% |
| ROAS | Attributed revenue ÷ ad spend | ₹4,00,000 ÷ ₹1,00,000 = 4.0x |
| CAC | Acquisition-related sales and marketing cost ÷ new customers | ₹2,00,000 ÷ 40 = ₹5,000 |
| Retention rate | Retained starting customers ÷ starting customers × 100 | 80 ÷ 100 = 80% |
| Churn rate | Lost starting customers ÷ starting customers × 100 | 20 ÷ 100 = 20% |

<details>
<summary><strong>Worked example: read the metrics together</strong></summary>

A campaign spends ₹60,000 and produces:
- 30,000 impressions.
- 900 clicks.
- 180 leads.
- 36 qualified leads.
- 9 customers.
- ₹1,80,000 attributed revenue.

Calculations:

- CTR = 900 ÷ 30,000 × 100 = **3%**
- CPC = ₹60,000 ÷ 900 = **₹66.67**
- CPL = ₹60,000 ÷ 180 = **₹333.33**
- Qualified lead rate = 36 ÷ 180 × 100 = **20%**
- Lead-to-customer conversion = 9 ÷ 180 × 100 = **5%**
- Cost per customer from this campaign spend = ₹60,000 ÷ 9 = **₹6,666.67**
- ROAS = ₹1,80,000 ÷ ₹60,000 = **3.0x**

What does this tell us?

The campaign generated clicks and leads at measurable costs. Only 20% of leads qualified, and 9 customers were recorded. Whether the campaign was profitable still depends on gross margin, fulfilment, sales costs, refunds, retention and whether the revenue was genuinely incremental. The platform's attributed revenue is not the same thing as audited incremental profit.

</details>

---

# INTERACTIVE KNOWLEDGE CHECK

This section is designed for quick self-checking. Open each answer only after considering the question. It is not homework; it is a way to see whether the concepts are clear.

<details>
<summary><strong>1. Is marketing the same as advertising?</strong></summary>

No. Advertising is paid communication and distribution. Marketing includes market understanding, customer research, offer design, positioning, pricing, distribution, communication, customer experience and learning from outcomes.
</details>

<details>
<summary><strong>2. What is the difference between a need, a want and demand?</strong></summary>

A need is the problem or felt requirement. A want is the preferred way to satisfy it. Demand is a want backed by willingness and ability to pay in a market context.
</details>

<details>
<summary><strong>3. Why is digital marketing not automatically better than traditional marketing?</strong></summary>

Because channel effectiveness depends on the audience, buying situation, offer, cost, creative, reach and measurement. A physical event or outdoor placement may do a job that a digital ad cannot do as well.
</details>

<details>
<summary><strong>4. What is the difference between marketing and sales?</strong></summary>

Marketing creates market understanding, positioning, demand and customer programs. Sales develops and converts commercial opportunities through direct buyer conversations. They must share definitions and feedback.
</details>

<details>
<summary><strong>5. Why can cheap leads be bad for a business?</strong></summary>

Because low cost per lead says nothing about whether the leads fit the target customer, have a real need, can buy or become profitable customers. Evaluate downstream conversion and economics.
</details>

<details>
<summary><strong>6. What is the difference between segmentation, targeting and positioning?</strong></summary>

Segmentation groups the market by meaningful differences. Targeting chooses which group or groups to serve. Positioning defines how the offer should be understood relative to alternatives by the chosen audience.
</details>

<details>
<summary><strong>7. Is the customer journey always linear?</strong></summary>

No. People search, compare, ask others, revisit options, delay purchases and return after buying. Funnels simplify progression; journey maps capture context and experience.
</details>

<details>
<summary><strong>8. What is activation?</strong></summary>

Activation is when a new user reaches a meaningful first experience of value. Account creation alone may not qualify.
</details>

<details>
<summary><strong>9. What is the difference between demand generation and demand capture?</strong></summary>

Demand generation builds awareness, understanding and preference. Demand capture converts existing intent. Most businesses need both.
</details>

<details>
<summary><strong>10. Does 4x ROAS mean 4x profit?</strong></summary>

No. ROAS compares attributed revenue with ad spend. Profitability also depends on product costs, fulfilment, returns, salaries, overhead, taxes and whether the revenue was incremental.
</details>

<details>
<summary><strong>11. What is the difference between B2C and D2C?</strong></summary>

B2C describes a business selling to consumers. D2C describes a brand or manufacturer selling directly to consumers rather than through a third-party retailer for that transaction. D2C is generally a route-to-market form of B2C.
</details>

<details>
<summary><strong>12. What makes marketing ethical?</strong></summary>

Claims are accurate and supported, material terms are clear, data is used responsibly, disclosures are honest and people can make informed choices without deceptive pressure or manipulation.
</details>

---

# REFERENCES AND FURTHER READING

The sources below are selected to support the definitions, frameworks, history, measurement and ethics discussed in this document. Links are provided so readers can check the original material rather than relying on a copied summary.

## Core definitions and marketing thought

1. **American Marketing Association — What Is Marketing?**  
   Current definition of marketing, marketing research and brand.  
   https://www.ama.org/the-definition-of-marketing-what-is-marketing/

2. **What Is Marketing? A Précis of Marketing Definitions.**  
   Academic review of how definitions and the field evolved.  
   https://journals.sagepub.com/doi/full/10.1177/02734753241294025

3. **Philip Kotler, Hermawan Kartajaya and Iwan Setiawan — Marketing 3.0, Chapter 1.**  
   Publisher chapter describing the progression from product-centric to customer-centric and values-driven marketing.  
   https://onlinelibrary.wiley.com/doi/10.1002/9781118257883.ch1

4. **Philip Kotler, Hermawan Kartajaya and Iwan Setiawan — Marketing 6.0: The Future Is Immersive.**  
   Publisher page and description of immersive and connected marketing experiences.  
   https://www.wiley.com/en-in/Marketing%2B6.0%3A%2BThe%2BFuture%2BIs%2BImmersive-p-9781119835370

## History and strategic frameworks

5. **Johns Hopkins University Press — A Brief History of Advertising in America.**  
   Overview of the development of advertising techniques and media.  
   https://muse.jhu.edu/article/193868

6. **E. Jerome McCarthy — Basic Marketing: A Managerial Approach (1960).**  
   Bibliographic record for the foundational marketing text associated with the 4Ps.  
   https://books.google.com/books/about/Basic_Marketing.html?id=KoQKAQAAIAAJ

7. **Wendell R. Smith — Product Differentiation and Market Segmentation as Alternative Marketing Strategies (1956).**  
   Original *Journal of Marketing* article on market segmentation.  
   https://doi.org/10.1177/002224295602100102

8. **Bernard H. Booms and Mary J. Bitner — Marketing Services by Managing the Environment.**  
   Academic record related to services marketing and the expanded marketing mix.  
   https://journals.sagepub.com/doi/10.1177/001088048202300107

9. **Dentsu AISAS model — reproduced in a Japanese Ministry of Land, Infrastructure, Transport and Tourism document.**  
   https://www.mlit.go.jp/common/001037538.pdf

10. **Avoiding digital marketing analytics myopia: revisiting the customer decision journey as a strategic marketing framework.**  
    Academic article discussing AIDA and the limits of linear customer journey assumptions.  
    https://link.springer.com/article/10.1057/s41270-020-00098-0

11. **McKinsey — The New Consumer Decision Journey (2015).**  
    Research on active evaluation, customer influence and post-purchase experience.  
    https://www.mckinsey.com/capabilities/growth-marketing-and-sales/our-insights/the-new-consumer-decision-journey

12. **Oxford Research Encyclopedia — Integrated Marketing Communication.**  
    Overview of IMC theory and coordinated communication programs.  
    https://academic.oup.com/reference/62979/reference-article-abstract/565172403

## Growth, analytics and business models

13. **PostHog — AARRR Pirate Funnel.**  
    Practical explanation of acquisition, activation, retention, referral and revenue.  
    https://github.com/PostHog/posthog.com/blob/master/contents/product-engineers/aarrr-pirate-funnel.md

14. **Google Ads Help — About Attribution Models.**  
    Official explanation of attribution model settings and their effect on reported conversions.  
    https://support.google.com/google-ads/answer/6259715/about-attribution-models

15. **Google Analytics Help — Engagement Rate and Bounce Rate.**  
    Official definitions for GA4 engagement metrics.  
    https://support.google.com/analytics/answer/12195621?hl=en

16. **Shopify — Ecommerce Business Models: Types and Examples.**  
    Practical overview of B2B, B2C, D2C and other ecommerce models.  
    https://www.shopify.com/blog/business-model

## Advertising ethics, disclosures and privacy

17. **US Federal Trade Commission — Advertising and Marketing Basics.**  
    Guidance on truthful, non-deceptive and substantiated advertising claims.  
    https://www.ftc.gov/business-guidance/advertising-marketing

18. **US Federal Trade Commission — Bringing Dark Patterns to Light (2022).**  
    Staff report on deceptive interface design and consumer choice.  
    https://www.ftc.gov/reports/bringing-dark-patterns-light

19. **Advertising Standards Council of India — ASCI Code and Guidelines.**  
    Indian advertising self-regulation and influencer disclosure guidance.  
    https://www.ascionline.in/the-asci-code-guidelines/

20. **Government of India — Digital Personal Data Protection Act, 2023.**  
    Primary legal text. Check current commencement notifications and rules before relying on a particular provision.  
    https://www.indiacode.nic.in/indiacode/handle/123456789/22037?view_type=browse

---

# SOURCE AND EVIDENCE STANDARD

Marketing changes quickly, and some marketing frameworks are debated. A good educational resource should not pretend otherwise.

When this document is expanded or updated:

- Prefer original publications for named frameworks.
- Prefer academic research for theories and empirical claims.
- Prefer official regulator sources for legal and advertising requirements.
- Prefer official platform documentation for platform-specific metrics and policies.
- Prefer primary company filings and reports for company-reported performance.
- Record publication dates and access dates for information that changes.
- Separate verified facts, measured results, estimates, hypotheses, opinions and projections.
- Do not turn correlation into causation.
- Do not invent case-study numbers or present illustrative numbers as real outcomes.
- If a source is inaccessible or a claim cannot be verified, qualify it or remove it.

**A citation is not decoration. It is the trail that lets the reader check whether the claim deserves to be believed.**

---

## Final thought

Marketing is the system that connects a business to the people it exists to serve.

Understand the customer. Understand the market. Understand the product and the economics. Make the promise clear. Deliver what was promised. Measure what happened. Fix what is broken.

The channels will change. The platforms will change. The tools will change. The fundamentals do not become optional just because the interface gets newer.
