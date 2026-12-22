# 18. SEO & Organic Search Marketing

SEO is often taught as a list of things to do to a website: add keywords, write articles, get backlinks, fix page speed and submit a sitemap. That list is not entirely wrong, but it misses the system.

Search engine optimisation is the work of making useful information discoverable, understandable, accessible and competitive in search experiences. It connects audience research, product strategy, content design, information architecture, web engineering, digital PR, analytics and commercial decision-making.

A page can be technically perfect and still deserve no ranking because it does not satisfy the searcher. A brilliant article can remain invisible because the search engine cannot crawl it. A site can earn traffic and still produce no business value because it attracts the wrong intent. SEO is therefore not a single channel tactic. It is a connected operating system.

This chapter follows that system from the mechanics of search to the economics of organic demand. It includes 30 topics, visual models, worked examples, diagnostic workflows, templates and exercises. Platform behaviour changes, so treat search engine documentation as the current technical authority and revisit the relevant guidance before making implementation decisions.

## How to use this document

- Read Parts I and II to understand search mechanics and how to choose opportunities.
- Use Parts III and IV to plan and implement site-level SEO.
- Use Part V to audit, migrate and measure.
- Open the expandable exercises before looking at the answers.
- Treat charts marked *illustrative* as teaching data, not industry benchmarks.
- Use the checklists as working artefacts, not as proof that SEO is complete.

<details>
<summary><strong>Jump to a section</strong></summary>

- [Part I — Search foundations](#part-i--search-foundations)
- [Part II — Research and relevance](#part-ii--research-and-relevance)
- [Part III — On-site optimisation and authority](#part-iii--on-site-optimisation-and-authority)
- [Part IV — Technical and specialised SEO](#part-iv--technical-and-specialised-seo)
- [Part V — Measurement, audits and change](#part-v--measurement-audits-and-change)
- [Part VI — Applied operating system](#part-vi--applied-operating-system)
- [Knowledge check and capstone](#part-vii--knowledge-check-and-capstone)

</details>

# Part I — Search foundations

## 1. How search engines work

A search engine is an information retrieval system operating at web scale. It tries to find documents that may satisfy a query, understand enough about those documents to compare them, and present a useful result in a particular search experience.

The simplified model has three broad stages:

1. **Discovery:** find URLs and resources that may exist.
2. **Understanding and indexing:** fetch accessible content, interpret it, and decide whether and how it should be stored.
3. **Serving and ranking:** select and order candidate results for a particular query and context.

These stages are related, but they are not interchangeable. A URL can be discovered without being crawled. It can be crawled without being indexed. It can be indexed without ranking prominently. Ranking is not a reward automatically granted to every page that passes a technical checklist.

### The search engine pipeline

```mermaid
flowchart TD
    A["URLs discovered"] --> B["Crawl scheduling"]
    B --> C["Fetch page and resources"]
    C --> D{"Fetch and render successful?"}
    D -->|No| E["Retry, defer or record failure"]
    D -->|Yes| F["Parse content, links and signals"]
    F --> G{"Indexing candidate?"}
    G -->|No| H["Not indexed or excluded"]
    G -->|Yes| I["Store and process document"]
    I --> J["Query arrives"]
    J --> K["Retrieve candidate documents"]
    K --> L["Evaluate relevance, quality and context"]
    L --> M["Rank and assemble search features"]
    M --> N["Search result shown"]
    classDef crawl fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
    classDef index fill:#F3E8FF,stroke:#9333EA,color:#581C87
    classDef rank fill:#DCFCE7,stroke:#16A34A,color:#14532D
    class A,B,C,D,E,F crawl
    class G,H,I index
    class J,K,L,M,N rank
```

The model is simplified. Modern search systems can use multiple crawlers, rendering systems, indexes, retrieval stages, ranking systems and presentation features. The diagram is a learning map, not a claim about one engine's internal architecture.

### Search is not one database lookup

A query such as “best accounting software for a small business” may involve several interpretations. The searcher may want a shortlist, pricing, feature comparisons, user reviews, setup advice or a recommendation. The engine has to retrieve candidate documents and estimate which ones are most useful for that intent.

The same words can have different meanings in different contexts. “Jaguar” may refer to an animal, a vehicle brand or a sports team. Search engines use language, context, entities, links, page content and other signals to interpret queries and documents.

### Search results are an interface

A search results page may include classic web links, ads, local results, images, videos, shopping experiences, featured snippets or other specialised features. The available layout depends on query, device, market, search product and current product design.

This matters commercially. Ranking first in a traditional blue-link list is not the same as owning the whole search experience. A query may be answered by a local pack, video carousel, product results or an AI-powered feature. SEO strategy must understand the result page, not only a keyword tool's volume estimate.

### What SEO can and cannot control

SEO teams can influence page quality, relevance, accessibility, architecture, links, structured data, performance and the way a site communicates its content. They cannot guarantee crawling, indexing, a particular ranking, a specific snippet, or a stable amount of traffic.

**Practical principle:** optimise the things you can control, monitor the outcomes you cannot guarantee, and do not confuse correlation with a confirmed ranking cause.

## 2. Crawling, indexing and ranking

These three terms are often used as if they mean the same thing. They describe different steps.

| Stage | What it means | Useful question |
|---|---|---|
| Crawling | A crawler requests a URL and fetches resources | Can the engine access the page? |
| Indexing | The engine processes and may store the page | Is the page eligible and useful enough to index? |
| Ranking | The engine orders eligible candidates for a query | Does this page best satisfy this search? |

### Crawling

A crawler follows known URLs, links and other discovery sources, then requests pages. Crawl activity is affected by URL discovery, site structure, server response, crawl controls, duplicate URL patterns, site scale and the search engine's own scheduling decisions.

Crawl budget is not a magic allocation that every small site needs to obsess over. It becomes more operationally relevant for very large sites, sites with huge numbers of low-value URLs, complex faceted navigation, or infrastructure that struggles to serve crawlers reliably.

Common crawl obstacles include:

- Important pages that are not linked from any crawlable page.
- Internal links that rely on interactions or scripts the crawler cannot process as intended.
- Server errors, timeouts and unstable responses.
- Accidental blocking through robots.txt.
- Infinite URL spaces created by filters, calendars, session parameters or faceted navigation.
- Redirect chains and loops.
- Large volumes of duplicate or near-duplicate URLs.

### Indexing

Indexing is not guaranteed after crawling. Search engines decide whether a page should be included and how it should be represented. A page may be excluded because of a `noindex` directive, duplication, canonical selection, low value, access problems, content quality or other system decisions.

A useful diagnostic sequence is:

```mermaid
flowchart TD
    A["URL not appearing in search"] --> B{"Can the URL be fetched?"}
    B -->|No| C["Check status, server, DNS, robots and access"]
    B -->|Yes| D{"Is indexing explicitly blocked?"}
    D -->|Yes| E["Review noindex and relevant directives"]
    D -->|No| F{"Is another URL selected as canonical?"}
    F -->|Yes| G["Review duplication and canonical signals"]
    F -->|No| H{"Does the page add distinct value?"}
    H -->|No| I["Improve, consolidate or remove low-value content"]
    H -->|Yes| J["Inspect internal links, rendering and indexing signals"]
    C --> K["Retest and monitor"]
    E --> K
    G --> K
    I --> K
    J --> K
    classDef issue fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D
    classDef check fill:#FEF3C7,stroke:#D97706,color:#78350F
    classDef action fill:#DCFCE7,stroke:#16A34A,color:#14532D
    class A,B,D,F,H check
    class C,E,G,I,J issue
    class K action
```

### Ranking

Ranking systems evaluate candidate documents against a query and the search experience. Relevance is central, but useful results can also depend on quality, usability, freshness where appropriate, location, language, device and other contextual factors.

Avoid simplistic claims such as “keyword density is a ranking factor” or “publishing every day makes Google rank a site.” Search engines do not publish a complete formula. Their systems evolve, and different queries may be served by different retrieval and ranking mechanisms.

### The practical distinction

Suppose an ecommerce site has 20,000 product URLs:

- 3,000 are not discovered because internal linking is weak.
- 2,000 are blocked accidentally.
- 5,000 are crawled but not indexed.
- 4,000 are indexed but receive almost no impressions.
- 6,000 are indexed and receive search visibility.

“SEO is down” is not a useful diagnosis. The team must identify which stage is failing and which URL groups are affected.

## 3. Search intent

Search intent is the task or outcome a person is trying to achieve when they search. Keywords are the visible expression; intent is the underlying need.

A query can be short and ambiguous, or long and highly specific. Search intent is inferred from the query, the surrounding language, the result page, the searcher's likely context and observed behaviour. It is not always possible to know intent with certainty.

### Four practical intent categories

| Intent | Searcher is trying to… | Example query | Suitable page |
|---|---|---|---|
| Informational | Learn or understand | “what is technical SEO” | Explanation or guide |
| Navigational | Reach a known destination | “Google Search Console login” | Official destination |
| Commercial investigation | Compare options | “best SEO audit tools” | Comparison or evaluation |
| Transactional | Take an action | “buy SEO software” | Product or signup page |

The categories are useful but not rigid. A query can contain multiple intents. “Best CRM pricing” may be commercial investigation and transactional. A search for a local service can carry immediate purchase intent even if the query is phrased as a question.

### Intent-to-page matching

```mermaid
flowchart TD
    A["Collect query and result-page evidence"] --> B["Infer the searcher's task"]
    B --> C{"What outcome is expected?"}
    C -->|Learn| D["Educational resource"]
    C -->|Compare| E["Comparison, alternatives or evaluation"]
    C -->|Act or buy| F["Product, service or conversion page"]
    C -->|Reach a known site| G["Clear navigational destination"]
    D --> H["Check whether the page fulfils the task"]
    E --> H
    F --> H
    G --> H
    H --> I{"Content format and depth fit?"}
    I -->|No| J["Rework page type, structure or scope"]
    I -->|Yes| K["Improve clarity, evidence and usability"]
    J --> H
    classDef evidence fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
    classDef decision fill:#FEF3C7,stroke:#D97706,color:#78350F
    classDef page fill:#DCFCE7,stroke:#16A34A,color:#14532D
    class A,B evidence
    class C,H,I decision
    class D,E,F,G,J,K page
```

### How to inspect intent

For a target query:

1. Search it in the target country and language.
2. Record the dominant page types: guides, product pages, category pages, videos, forums or local listings.
3. Look at the questions and subtopics that recur.
4. Identify what the current results do well and what they fail to answer.
5. Decide whether your page can offer a materially better answer.
6. Revisit the result page over time; intent and search presentation can change.

Do not copy the current top-ranking pages line by line. Use the result page to understand the task, then create a genuinely useful response.

## 4. Keyword research

Keyword research is the process of discovering and evaluating the language people use when looking for information, products, services and solutions. It helps a business understand demand, vocabulary, problems, comparisons and the relationship between queries and pages.

The job is not to collect the biggest possible list of phrases. It is to identify search opportunities that fit the organisation's audience, offer, authority, resources and commercial goals.

### Start with the business, not a keyword export

A practical research sequence:

1. Define the audience and the problems the business solves.
2. List products, services, categories, use cases and customer questions.
3. Collect seed terms from customers, sales calls, support tickets, site search and product language.
4. Expand the list with search suggestions, related searches, keyword tools and competitor research.
5. Inspect search results to infer intent and page type.
6. Estimate demand and competitiveness, treating third-party metrics as directional.
7. Prioritise terms and clusters by business value, relevance, feasibility and evidence.
8. Map opportunities to existing or planned URLs.

### Keyword data is estimated data

Search volume tools commonly model demand rather than expose a perfect count of searches. Different tools can report different volumes because of data sources, grouping, geography, time windows and methodology. Difficulty scores are proprietary estimates, not universal measures of ranking difficulty.

Treat metrics as inputs, not truth. The strongest opportunity may be a low-volume query with high purchase intent, low competition and a close connection to the product.

### Keyword opportunity model

A simple internal score can help teams compare opportunities. It should not be presented as a scientific prediction.

```text
Opportunity score =
(Relevance × Intent fit × Business value × Feasibility)
÷ Effort
```

Score each input on a consistent scale, for example 1–5. Define the scale before using it. If the team scores “business value” differently from one keyword to another, the model creates false precision.

### Worked example

A company sells accounting software to small businesses. Consider these three query groups:

| Query | Likely intent | Relevance | Business value | Strategic role |
|---|---|---:|---:|---|
| “what is bookkeeping” | Informational | High | Medium | Reach and education |
| “best accounting software for small business” | Commercial | High | High | Evaluation and demand |
| “accounting software free download” | Mixed / transactional | Medium | Low to medium | May attract poor-fit users |

The second query may be more valuable even if its volume is lower. The first can still matter if it introduces the audience to a problem the product solves and supports a useful internal-link journey.

# Part II — Research and relevance

## 5. Keyword clustering

Keyword clustering groups queries that can reasonably be served by the same page or closely related page set. The aim is to reduce duplication, clarify content scope and build topical coverage without producing a separate thin page for every wording variation.

A cluster should be based on shared intent and a coherent answer, not merely similar words.

### Three useful clustering methods

**Manual semantic clustering:** a strategist groups queries by meaning, problem and audience need. It is slower but helps when a market is specialised or the language is ambiguous.

**SERP-based clustering:** compare the pages ranking for different queries. If the same URLs repeatedly rank for several terms, those terms may be served by one page. If result sets differ significantly, separate pages may be warranted. This is evidence, not a mechanical rule.

**Embedding or tool-assisted clustering:** software groups phrases based on semantic similarity or ranking overlap. Useful at scale, but it can group terms that look similar while carrying different intent. Human review remains necessary.

### Clustering workflow

```mermaid
flowchart TD
    A["Raw keyword list"] --> B["Normalise spelling, language and duplicates"]
    B --> C["Group by topic and entity"]
    C --> D["Compare intent and result-page overlap"]
    D --> E{"Can one page satisfy the group?"}
    E -->|Yes| F["Create one primary cluster"]
    E -->|No| G["Split by intent, audience or page type"]
    F --> H["Assign primary and supporting queries"]
    G --> H
    H --> I["Review cannibalisation and gaps"]
    I --> J["Approve page plan"]
    classDef input fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
    classDef process fill:#F3E8FF,stroke:#9333EA,color:#581C87
    classDef output fill:#DCFCE7,stroke:#16A34A,color:#14532D
    class A,B,C,D input
    class E,F,G,H,I process
    class J output
```

### Example cluster

**Primary topic:** accounting software for small businesses.

Supporting queries might include:
- best accounting software for small business
- small business accounting software comparison
- accounting software features for small businesses
- accounting software for freelancers
- accounting software for service businesses

The final two may deserve separate pages if the audience, workflows and product requirements are materially different. The point is not to force all related terms into one giant page. It is to make page boundaries match real differences in intent.

## 6. Keyword mapping

Keyword mapping assigns a primary query theme and supporting query set to a specific URL. It connects research to the site's information architecture and editorial plan.

Without mapping, teams often publish multiple pages targeting the same intent, leave important categories unsupported, or optimise a page around a keyword that does not match its purpose.

### A useful keyword map

| URL | Page role | Primary theme | Supporting themes | Intent | Status |
|---|---|---|---|---|---|
| `/accounting-software/` | Product category | accounting software | features, pricing, use cases | Commercial | Existing |
| `/small-business-accounting/` | Audience landing page | accounting software for small business | freelancer, service business | Commercial | Planned |
| `/guides/bookkeeping-basics/` | Educational guide | bookkeeping basics | records, reconciliation | Informational | Existing |
| `/compare/alternatives/` | Comparison | software alternatives | competitor comparison | Commercial | Planned |

The URL examples are illustrative. A real map must reflect the actual product, URL conventions and evidence from search results.

### Mapping rules

- Give each important page one clear primary topic.
- Use supporting terms naturally where they belong.
- Do not create separate pages for tiny wording variations that share the same intent.
- Do not force unrelated intents onto one URL.
- Decide whether a new page is needed or an existing page should be improved.
- Record ownership, target audience, funnel role and conversion goal.
- Revisit the map when products, markets, URLs or search behaviour change.

### Cannibalisation is a diagnosis, not a scary label

Keyword cannibalisation is commonly used to describe multiple pages competing for the same query intent. Two pages mentioning the same phrase are not automatically cannibalising each other. They may serve distinct needs and both be useful.

Investigate when similar pages repeatedly alternate in results, split impressions and links, or make it unclear which page should be the primary answer. The remedy may be consolidation, clearer differentiation, stronger internal links or no change at all.

## 7. On-page SEO

On-page SEO improves the content and page-level signals that help people and search engines understand what a page is about and whether it satisfies a need.

It includes the main content, title element, headings, descriptive URLs, image context, internal links, page structure and user experience. It is not the practice of inserting a keyword into every available field.

### The anatomy of a useful search page

```mermaid
flowchart TD
    A["Search result promise"] --> B["Page title and main heading"]
    B --> C["Opening: confirm the user's task"]
    C --> D["Main answer and useful structure"]
    D --> E["Evidence, examples and original insight"]
    E --> F["Related information and internal links"]
    F --> G["Clear next step"]
    G --> H["Review against intent and user feedback"]
    H --> D
    classDef promise fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
    classDef content fill:#F3E8FF,stroke:#9333EA,color:#581C87
    classDef improve fill:#DCFCE7,stroke:#16A34A,color:#14532D
    class A,B promise
    class C,D,E,F,G content
    class H improve
```

### Title elements

A title element should accurately describe the page and help a searcher understand why it is relevant. Write for clarity and distinctiveness. Avoid repetitive boilerplate, keyword stuffing and titles that promise something the page does not deliver.

Search engines may generate a different title link in results. The title element is an input, not a guarantee of the exact displayed wording.

### Headings

Use headings to organise the page for readers. A clear hierarchy helps people scan and understand the relationship between sections. Do not use headings merely as keyword containers. A heading should describe the section that follows.

### Main content

Strong content is accurate, sufficiently complete for the task, easy to navigate and grounded in experience or evidence where appropriate. It should add value rather than simply rearrange information available elsewhere.

For high-impact subjects, show authorship, expertise, sources, review processes and limitations. Do not fabricate first-hand experience, testimonials, data or credentials.

### Images and descriptive text

Use meaningful filenames where practical, useful alt text for informative images, and appropriate surrounding context. Alt text should describe the image's purpose in context, not stuff it with target phrases. Decorative images can use empty alt text so assistive technology can skip them.

### Snippet-oriented writing

A page can answer a question clearly with a concise explanation, table, list or definition. This can improve usability and may make content easier for systems to interpret, but no specific format guarantees a featured snippet or special search display.

## 8. Off-page SEO

Off-page SEO concerns signals and reputation beyond the website itself. It includes editorial references, brand mentions, public relations, partnerships, reviews where relevant, community participation and other ways an organisation earns recognition.

The phrase is often reduced to “get backlinks.” That is too narrow. A business can build a credible reputation through useful products, original research, public expertise and strong customer experiences. Links can result from that work.

### Off-page ecosystem

```mermaid
flowchart TD
    A["Useful product, research or expertise"] --> B["Public value created"]
    B --> C["People discover and discuss it"]
    C --> D["Editorial coverage and references"]
    C --> E["Community and creator discussion"]
    C --> F["Brand searches and direct visits"]
    D --> G["Reputation and relevant links"]
    E --> H["Trust and audience relationships"]
    F --> I["Brand familiarity"]
    G --> J["Stronger discoverability ecosystem"]
    H --> J
    I --> J
    classDef source fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
    classDef activity fill:#F3E8FF,stroke:#9333EA,color:#581C87
    classDef outcome fill:#DCFCE7,stroke:#16A34A,color:#14532D
    class A source
    class B,C,D,E,F activity
    class G,H,I,J outcome
```

### What legitimate off-page work looks like

- Publish original research that others can cite.
- Make useful tools, datasets, calculators or resources.
- Build relationships with relevant journalists, analysts and practitioners.
- Contribute expertise to industry publications and communities.
- Earn genuine customer reviews on appropriate platforms.
- Participate in partnerships that create real value for both audiences.
- Make brand facts, leadership and contact information easy to verify.

### What to avoid

Avoid buying links to manipulate rankings, automated link schemes, private networks created to pass ranking credit, mass guest-post campaigns with no editorial value, and paid placements disguised as independent endorsements. Search engine spam policies evolve; consult the current policy before launching a link tactic.

## 9. Technical SEO

Technical SEO makes a website accessible, crawlable, renderable, understandable and maintainable. It covers the engineering and configuration that allow search engines to process the site correctly.

Technical SEO does not mean “make a developer change because an audit tool gave a red score.” It means understand the user or search-system problem, establish the cause, estimate impact and implement a safe fix.

### Technical SEO layers

```mermaid
flowchart TB
    A["Infrastructure"] --> B["Availability and server responses"]
    B --> C["Crawl access"]
    C --> D["Rendering and resource loading"]
    D --> E["Indexing directives and canonical signals"]
    E --> F["Architecture and internal links"]
    F --> G["Page experience and performance"]
    G --> H["Monitoring and change control"]
    classDef base fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
    classDef process fill:#F3E8FF,stroke:#9333EA,color:#581C87
    classDef monitor fill:#DCFCE7,stroke:#16A34A,color:#14532D
    class A,B,C base
    class D,E,F,G process
    class H monitor
```

### Technical issues to understand

- HTTP status codes and redirect behaviour.
- Robots.txt and meta robots directives.
- XML sitemap quality and submission.
- Canonical tags and duplicate URL handling.
- JavaScript rendering and resource access.
- Mobile usability and responsive layout.
- Site speed and Core Web Vitals.
- Internal link discovery and crawl depth.
- International targeting and language annotations.
- Structured data validity.
- Security, HTTPS and server reliability.
- Pagination, filters and parameter handling.

### Prioritise by impact, not by audit score

A blocked revenue category is more urgent than a minor warning on a low-value blog post. A sitewide template bug may affect thousands of URLs. A one-off metadata issue may affect one page. Estimate affected URLs, business importance, confidence in diagnosis, implementation effort and risk.

## 10. Local SEO

Local SEO helps a business appear when people search for products or services in a geographic context. It matters for storefronts, clinics, restaurants, professional services, service-area businesses and organisations with local branches.

Local search visibility can include map results, local packs, business profiles, local organic pages, review platforms and location-specific content.

### Local search system

```mermaid
flowchart TD
    A["Local search query"] --> B["Business and location relevance"]
    B --> C["Business profile information"]
    B --> D["Website and service relevance"]
    B --> E["Reviews and reputation"]
    B --> F["Distance and search context"]
    C --> G["Local result candidates"]
    D --> G
    E --> G
    F --> G
    G --> H["Local results and organic pages"]
    classDef signal fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
    classDef result fill:#DCFCE7,stroke:#16A34A,color:#14532D
    class A,B,C,D,E,F signal
    class G,H result
```

### Local SEO foundations

1. Claim and verify the relevant business profile.
2. Use accurate, consistent business name, address and phone details.
3. Select accurate primary and secondary categories.
4. Keep hours, services, products and attributes current.
5. Add real photos that help customers recognise the business.
6. Ask genuine customers for honest reviews without coercion or prohibited incentives.
7. Respond professionally to reviews.
8. Build useful location and service pages where there is a genuine customer need.
9. Earn relevant local citations and community references.
10. Track calls, direction requests, bookings, leads and qualified visits—not just profile views.

### Location pages need substance

A weak multi-location site creates hundreds of near-identical pages with only the city name changed. A useful location page provides real information: the branch's services, availability, staff, access, local proof, service boundaries and contact route.

Do not create fake addresses or virtual locations to manipulate local visibility. Business information must reflect reality.

## 11. International SEO

International SEO helps search engines and users understand which language or regional version of a page is appropriate. It is not simply translating the same page and changing the URL.

A company serving multiple countries must decide what should vary: language, currency, product availability, legal terms, shipping, customer support, examples, terminology and cultural context.

### International site architecture options

| Structure | Example | Advantages | Trade-offs |
|---|---|---|---|
| Country-code domain | `brand.fr` | Strong country signal and local identity | More domains to manage |
| Subdomain | `fr.brand.com` | Separate infrastructure possible | More operational complexity |
| Subdirectory | `brand.com/fr/` | Consolidated domain management | Requires clear architecture |
| Parameters | `brand.com/?lang=fr` | Can be easy to implement | Often harder to manage and signal clearly |

Choose based on business operations, technical capacity, branding and market strategy—not on a universal SEO myth.

### Hreflang relationship

`hreflang` annotations help indicate language and regional alternatives. They do not translate content, guarantee a ranking, or replace good URL architecture. Implement reciprocal and self-referencing annotations correctly, use valid language and region codes, and make sure each version is genuinely appropriate for the audience.

### International implementation flow

```mermaid
flowchart TD
    A["Choose target markets"] --> B["Research local demand and language"]
    B --> C["Decide URL and domain structure"]
    C --> D["Create locally useful content"]
    D --> E["Implement language and regional signals"]
    E --> F["Check canonical and indexability"]
    F --> G["Validate links, currency, UX and legal requirements"]
    G --> H["Launch and monitor by market"]
    H --> I["Localise based on performance and feedback"]
    I --> D
    classDef strategy fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
    classDef build fill:#F3E8FF,stroke:#9333EA,color:#581C87
    classDef learn fill:#DCFCE7,stroke:#16A34A,color:#14532D
    class A,B,C strategy
    class D,E,F,G build
    class H,I learn
```

## 12. Ecommerce SEO

Ecommerce SEO helps product, category and supporting pages appear for searches related to products, brands, attributes, problems and purchase decisions.

The challenge is scale. A store may have thousands of products, filters, variants, categories and out-of-stock states. The SEO system must help search engines discover valuable pages without creating an unmanageable number of low-value URLs.

### Ecommerce page hierarchy

```mermaid
flowchart TD
    A["Homepage"] --> B["Primary category"]
    B --> C["Subcategory"]
    C --> D["Product listing"]
    D --> E["Product detail"]
    B --> F["Buying guide"]
    F --> C
    E --> G["Related products"]
    E --> H["Reviews and FAQs where useful"]
    classDef category fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
    classDef product fill:#DCFCE7,stroke:#16A34A,color:#14532D
    class A,B,C,D,F category
    class E,G,H product
```

### Category pages

Category pages should help customers navigate and compare a meaningful product set. They need descriptive headings, useful copy where appropriate, sensible filters, internal links and a clear relationship to subcategories.

Do not bury the product grid under generic SEO paragraphs. Content should help customers choose.

### Product pages

A useful product page typically includes:
- Clear product name and differentiating details.
- Accurate descriptions written for the actual product.
- Price, availability and shipping information where applicable.
- Original product images and useful alt text.
- Product specifications and compatibility details.
- Genuine customer reviews where collected and displayed appropriately.
- Clear variants and selection controls.
- Useful related products and category links.
- Accurate structured data when eligible.

### Faceted navigation

Filters can create enormous numbers of URL combinations. Decide which filter combinations deserve indexable landing pages and which should remain navigation states. Use consistent URL rules, crawl controls and canonical strategy. Avoid accidentally blocking valuable category pages or allowing endless combinations to consume crawl resources.

### Out-of-stock products

Do not automatically delete every unavailable product URL. If the product will return, preserve useful information and communicate availability. If permanently discontinued, consider relevant alternatives, a replacement product or a suitable redirect when the relationship is genuinely equivalent. A redirect to an unrelated homepage is rarely a good customer experience.

## 13. Programmatic SEO

Programmatic SEO creates useful pages from structured data and repeatable templates. It can work when a business has many distinct entities, locations, products, comparisons or use cases that each satisfy a real search need.

It fails when a team generates thousands of thin pages by swapping city names, job titles or product attributes into the same paragraph.

### The programmatic SEO system

```mermaid
flowchart TD
    A["Search demand and user problem"] --> B["Structured source data"]
    B --> C["Page eligibility rules"]
    C --> D["Template and content components"]
    D --> E["Generated page"]
    E --> F["Quality and uniqueness checks"]
    F --> G{"Useful and index-worthy?"}
    G -->|No| H["Improve data, merge or do not publish"]
    G -->|Yes| I["Publish and connect internally"]
    I --> J["Monitor indexing and user outcomes"]
    J --> K["Update, consolidate or retire"]
    classDef data fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
    classDef build fill:#F3E8FF,stroke:#9333EA,color:#581C87
    classDef quality fill:#DCFCE7,stroke:#16A34A,color:#14532D
    class A,B,C data
    class D,E build
    class F,G,H,I,J,K quality
```

### Eligibility before generation

A page should be generated only if it has:
- A distinct and evidenced user need.
- Accurate data with clear provenance.
- Enough unique information to help the user.
- A clear role in the site's architecture.
- A useful next step.
- A maintenance owner and update process.

### Example: software integration directory

A SaaS company may create pages for supported integrations. Each page should explain what the integration does, supported workflows, setup requirements, limitations, examples and troubleshooting. If the page only says “Product A integrates with Product B” and repeats a template, it is unlikely to offer much value.

### Quality gates

Use automated validation for missing fields, duplicate titles, broken links, invalid structured data, stale records and empty sections. Use human review for usefulness, accuracy, differentiation and intent fit. Automation can check whether required fields exist; it cannot reliably certify that a page deserves to exist.

## 14. Enterprise SEO

Enterprise SEO operates across large websites, multiple teams, complex platforms, multiple markets and significant technical dependencies. The challenge is not only identifying an issue. It is getting the right change approved, prioritised, implemented and measured across a complex organisation.

### Enterprise operating model

```mermaid
flowchart TB
    A["SEO strategy and governance"] --> B["Product and engineering"]
    A --> C["Content and editorial"]
    A --> D["Design and UX"]
    A --> E["Analytics and data"]
    A --> F["Legal, brand and regional teams"]
    B --> G["Platform and template changes"]
    C --> H["Content portfolio"]
    D --> I["User experience"]
    E --> J["Measurement and diagnosis"]
    F --> K["Risk and market governance"]
    G --> L["Organic search outcomes"]
    H --> L
    I --> L
    J --> L
    K --> L
    classDef strategy fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
    classDef team fill:#F3E8FF,stroke:#9333EA,color:#581C87
    classDef outcome fill:#DCFCE7,stroke:#16A34A,color:#14532D
    class A strategy
    class B,C,D,E,F,G,H,I,J,K team
    class L outcome
```

### Enterprise priorities

- Establish a shared technical SEO standard for templates and components.
- Maintain an inventory of critical URL groups and owners.
- Integrate SEO requirements into product and engineering planning.
- Build release checks for crawlability, indexability and metadata.
- Create a repeatable process for migrations and major changes.
- Standardise reporting definitions while preserving market differences.
- Make prioritisation transparent across teams.
- Track implementation, not just recommendations.

### Governance is a performance capability

If SEO recommendations are repeatedly documented but never implemented, the bottleneck is not keyword research. It may be unclear ownership, weak business cases, engineering capacity, release risk or a lack of executive sponsorship. Enterprise SEO must manage the change system as well as the search system.

## 15. Content SEO

Content SEO is the practice of planning, creating, improving and maintaining content that satisfies search needs and supports business outcomes.

A strong content programme does not publish articles simply because a keyword tool found a phrase. It builds a useful information system around the problems the organisation can credibly solve.

### Content portfolio

```mermaid
flowchart TD
    A["Audience problem space"] --> B["Foundational pages"]
    A --> C["Educational content"]
    A --> D["Comparison and decision content"]
    A --> E["Product and solution pages"]
    B --> F["Internal linking and topic pathways"]
    C --> F
    D --> F
    E --> F
    F --> G["Search discovery and user progression"]
    G --> H["Feedback, updates and new questions"]
    H --> A
    classDef content fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
    classDef system fill:#F3E8FF,stroke:#9333EA,color:#581C87
    classDef outcome fill:#DCFCE7,stroke:#16A34A,color:#14532D
    class A,B,C,D,E content
    class F,H system
    class G outcome
```

### Content types and jobs

| Content type | User job | Business contribution |
|---|---|---|
| Explainer | Understand a concept | Awareness and education |
| Tutorial | Complete a task | Trust and product adoption |
| Comparison | Evaluate options | Qualified consideration |
| Case study | Assess proof | Risk reduction |
| Product page | Understand and act | Conversion |
| Glossary | Clarify terminology | Discovery and internal navigation |
| Original research | Find evidence | Authority and citations |
| Tool or calculator | Solve a practical problem | Engagement and demand |

### Content quality is not word count

Longer is not automatically better. Shorter is not automatically better either. The right depth is the amount of explanation required to satisfy the task. A definition may need a paragraph. A migration guide may need detailed steps, risk controls, examples and rollback procedures.

### Content refresh decisions

For each page, decide whether to:
- Keep as is.
- Update facts, examples, screenshots or links.
- Expand a missing section.
- Reframe the page for a changed intent.
- Merge it with a stronger page.
- Redirect it when there is a genuinely equivalent destination.
- Remove it when it has no continuing purpose and no valuable replacement.

Do not refresh a page merely to change its date. Update it because the information, product, evidence or user need has changed.

# Part III — On-site optimisation and authority

## 16. Link building

Link building is the process of earning or acquiring links from other websites. In a sustainable SEO programme, the central goal should be to create things that deserve reference and to make relevant people aware of them.

Links can help discovery and provide context about relationships between documents and organisations. But not every link is valuable, and manipulative link schemes can create policy and business risk.

### Link earning loop

```mermaid
flowchart LR
    A["Useful asset or expertise"] --> B["Relevant audience identified"]
    B --> C["Personalised, honest outreach"]
    C --> D["Editorial evaluation"]
    D --> E["Reference, coverage or collaboration"]
    E --> F["Audience and reputation value"]
    F --> A
    classDef create fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
    classDef connect fill:#F3E8FF,stroke:#9333EA,color:#581C87
    classDef value fill:#DCFCE7,stroke:#16A34A,color:#14532D
    class A create
    class B,C,D connect
    class E,F value
```

### Linkable assets

- Original studies and surveys.
- Public datasets with methodology.
- Useful free tools and calculators.
- Detailed explainers and reference guides.
- Industry maps and directories with editorial standards.
- Expert commentary and primary research.
- Open-source resources.
- Strong visual explanations that other publishers can cite.

### Outreach quality

Good outreach is specific. It explains why the resource is relevant to the recipient's audience. It does not pretend to be a personal relationship, hide commercial motives or demand a link.

Avoid buying links for ranking manipulation, automated mass outreach, link exchanges at scale and networks designed primarily to pass ranking credit. Sponsorships and advertising can be legitimate, but paid links should be qualified appropriately.

## 17. Backlink analysis

Backlink analysis examines the links pointing to a site or page. It can help understand authority, discover referring audiences, identify earned coverage, investigate lost links and diagnose suspicious patterns.

Third-party backlink databases are incomplete estimates. They crawl different parts of the web at different times and may report different link counts. Do not treat a tool's “domain authority” score as a Google metric.

### Backlink analysis workflow

```mermaid
flowchart TD
    A["Choose domain or page"] --> B["Collect link data from available sources"]
    B --> C["Normalise referring domains and URLs"]
    C --> D["Classify relevance and context"]
    D --> E["Inspect anchor text and destination"]
    E --> F["Review new, lost and changed links"]
    F --> G["Identify patterns and business meaning"]
    G --> H["Prioritise outreach, repair or monitoring"]
    classDef data fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
    classDef inspect fill:#F3E8FF,stroke:#9333EA,color:#581C87
    classDef action fill:#DCFCE7,stroke:#16A34A,color:#14532D
    class A,B,C data
    class D,E,F,G inspect
    class H action
```

### What to inspect

- Referring domains and the actual pages linking.
- Relevance to the topic, audience and market.
- Editorial context and placement.
- Link destination and whether it still works.
- Anchor text patterns.
- Follow and qualified link attributes.
- New and lost links over time.
- Whether the link sends meaningful referral traffic.
- Whether the relationship creates reputation or partnership value.

### Do not panic over every strange link

The web contains scraped pages, spam and automatically generated links. A random low-quality link does not automatically mean a penalty. Investigate patterns and manual action evidence before taking action. Google's disavow tool is intended for specific cases, not routine backlink housekeeping. Follow current search engine guidance and seek experienced review before disavowing.

## 18. Internal linking

Internal links connect pages within the same website. They help users navigate and can help crawlers discover pages and understand relationships between content.

Internal linking is one of the most controllable parts of SEO, but it is often neglected because teams publish pages without maintaining the paths between them.

### Internal link architecture

```mermaid
flowchart TD
    A["Core topic hub"] --> B["Foundational guide"]
    A --> C["Subtopic guide"]
    A --> D["Comparison page"]
    B --> E["Detailed tutorial"]
    C --> E
    E --> F["Relevant product or service"]
    D --> F
    F --> G["Conversion action"]
    E --> A
    F --> A
    classDef hub fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
    classDef content fill:#F3E8FF,stroke:#9333EA,color:#581C87
    classDef action fill:#DCFCE7,stroke:#16A34A,color:#14532D
    class A hub
    class B,C,D,E content
    class F,G action
```

### Good internal link practices

- Link when the destination genuinely helps the reader.
- Use descriptive anchor text that makes the destination clear.
- Link important pages from relevant, accessible pages.
- Keep key content reachable through normal navigation.
- Avoid orphan pages with no useful internal links.
- Review links when pages move, merge or disappear.
- Use breadcrumbs where they help people understand location.
- Do not use the same exact-match anchor repeatedly in an unnatural way.

### Internal links as product navigation

A useful guide should lead to the next useful question. A comparison page should link to the relevant product detail. A product page should link to setup instructions, compatibility information and support. Internal linking is part of the customer journey, not just an SEO technique.

## 19. Website architecture

Website architecture is the organisation of content, URLs and navigation. It determines how people and crawlers move through the site and how the site communicates relationships between pages.

A good architecture reflects the organisation's products, audience tasks and content model. It should be understandable to a first-time visitor and manageable by the teams who maintain it.

### Architecture design model

```mermaid
flowchart TD
    A["Audience and business model"] --> B["Information architecture"]
    B --> C["Content types and taxonomy"]
    C --> D["URL and navigation rules"]
    D --> E["Templates and internal links"]
    E --> F["Crawl and user pathways"]
    F --> G["Search and usability outcomes"]
    G --> H["Research and architecture refinement"]
    H --> B
    classDef strategy fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
    classDef design fill:#F3E8FF,stroke:#9333EA,color:#581C87
    classDef outcome fill:#DCFCE7,stroke:#16A34A,color:#14532D
    class A strategy
    class B,C,D,E design
    class F,G,H outcome
```

### Flat versus deep architecture

A flat architecture makes important pages reachable in relatively few steps. A deep architecture may bury useful pages several levels down. There is no universal maximum click depth, but important pages should be discoverable through clear navigation and contextual links.

### Taxonomy decisions

Decide:
- What are the site's primary content types?
- Which categories are meaningful to users?
- Can a page belong to more than one category?
- Are tags genuinely useful, or do they create clutter?
- How are products, topics, locations and audiences related?
- Which pages should be indexable?
- How will old categories and URLs be maintained?

### URL design

Use stable, readable URL structures. Avoid changing URLs without a clear reason. If a change is necessary, plan redirects and update internal links, canonical tags, sitemaps and relevant references. A descriptive URL is useful, but changing a stable URL solely to insert another keyword is rarely a strong business case.

## 20. Schema markup

Schema markup is structured information added to a page to describe entities, content and relationships using a vocabulary such as Schema.org. It can help systems interpret the page and may make it eligible for certain rich result features when the relevant search engine supports the type and the page meets its policies.

Schema markup is not a shortcut to ranking. Valid markup does not guarantee a rich result, and rich result eligibility does not guarantee display.

### Structured data workflow

```mermaid
flowchart TD
    A["Identify the page and its real content"] --> B["Choose an appropriate Schema.org type"]
    B --> C["Select properties supported by the page"]
    C --> D["Generate JSON-LD or another supported syntax"]
    D --> E["Validate syntax and required properties"]
    E --> F["Check search engine feature policies"]
    F --> G["Deploy on the correct page"]
    G --> H["Monitor enhancement and search reports"]
    H --> I["Maintain markup when content changes"]
    classDef define fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
    classDef validate fill:#F3E8FF,stroke:#9333EA,color:#581C87
    classDef maintain fill:#DCFCE7,stroke:#16A34A,color:#14532D
    class A,B,C define
    class D,E,F,G validate
    class H,I maintain
```

### Example JSON-LD

The following is a simplified example for an organisation. Replace every placeholder with verified facts and ensure the visible page supports the markup.

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "name": "Example Company",
  "url": "https://www.example.com/",
  "logo": "https://www.example.com/logo.png"
}
</script>
```

### Markup integrity

Do not mark up content that users cannot see or facts that are not true. Do not invent reviews, ratings, prices, availability, authors or business details. Keep structured data aligned with visible content and current search engine policies.

## 21. Structured data

Structured data is a standardised way of expressing information so software can interpret entities, attributes and relationships. Schema.org provides a widely used vocabulary, while formats such as JSON-LD, Microdata and RDFa provide ways to encode it.

Schema markup and structured data are closely related but not identical terms: Schema.org is a vocabulary; structured data is the broader practice of expressing information in a structured format.

### Common concepts and types

| Type or concept | Potential use |
|---|---|
| Organization | Describe an organisation |
| LocalBusiness | Describe an eligible local business |
| Product | Describe a product |
| Article | Describe editorial content |
| BreadcrumbList | Describe breadcrumb navigation |
| Event | Describe an event |
| Recipe | Describe a recipe |
| VideoObject | Describe a video |
| JobPosting | Describe a job listing |

The presence of a type in Schema.org does not mean a search engine currently offers a rich result for it. Check the current search feature documentation.

### JSON-LD versus Microdata

JSON-LD is often convenient because it can be managed separately from visible HTML markup. Microdata embeds structured attributes in the page elements. Both require accurate, maintained data. Choose a method that fits the platform and governance model.

### Validation layers

1. Syntax validation: is the JSON or markup valid?
2. Vocabulary validation: are types and properties recognised?
3. Search feature validation: does it meet the relevant engine's requirements?
4. Content validation: does the data accurately represent the visible page?
5. Operational validation: does the markup remain correct after content or template changes?

# Part IV — Technical and specialised SEO

## 22. Robots.txt and XML sitemaps

Robots.txt and XML sitemaps have different jobs.

- **robots.txt** provides crawl instructions to compliant crawlers. It is not a reliable way to keep a page out of an index.
- **XML sitemaps** provide URL discovery information and can include metadata such as last modification dates where accurate and supported.

### How they work together

```mermaid
flowchart TD
    A["Site publishes URLs"] --> B["Internal links expose important pages"]
    A --> C["XML sitemap lists preferred discoverable URLs"]
    B --> D["Crawler discovers URLs"]
    C --> D
    D --> E["robots.txt crawl rules checked"]
    E --> F["Crawler may fetch allowed URLs"]
    F --> G["Indexing systems evaluate pages"]
    classDef discover fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
    classDef control fill:#F3E8FF,stroke:#9333EA,color:#581C87
    classDef index fill:#DCFCE7,stroke:#16A34A,color:#14532D
    class A,B,C,D discover
    class E control
    class F,G index
```

### Robots.txt example

```text
User-agent: *
Disallow: /private-preview/
Sitemap: https://www.example.com/sitemap.xml
```

This is only an example. Test the exact rules against the site's real URL patterns. A broad `Disallow: /` can block crawling across the entire site. A robots.txt block does not guarantee that a URL will never appear in search; the URL may be known through links or other signals.

### XML sitemap principles

- Include canonical, indexable URLs that you want considered.
- Use accurate `lastmod` values when the page has materially changed.
- Avoid including redirects, error pages, blocked pages or noindex pages.
- Split large sitemaps when appropriate and use a sitemap index.
- Keep sitemap generation tied to the actual content system.
- Monitor sitemap processing and URL indexing in search tools.

A sitemap is a discovery hint, not an indexing command.

## 23. Canonicalization

Canonicalization is the process of identifying the preferred URL when multiple URLs contain duplicate or very similar content. Search engines may cluster duplicates and select a canonical URL based on several signals.

A canonical tag is a strong signal, not an absolute command. Search engines can select a different canonical when other signals conflict.

### Common causes of duplicate URLs

- Tracking parameters.
- Sorting and filtering parameters.
- HTTP and HTTPS versions.
- www and non-www variants.
- Trailing slash differences.
- Print or alternate views.
- Product variants.
- Session identifiers.
- Similar pages created by overlapping templates.

### Canonical decision flow

```mermaid
flowchart TD
    A["Multiple URLs show similar content"] --> B["Are they intentionally distinct for users?"]
    B -->|Yes| C["Keep distinct pages and clarify their purpose"]
    B -->|No| D["Choose the preferred URL"]
    D --> E["Align internal links"]
    E --> F["Use consistent redirects where consolidation is intended"]
    F --> G["Set appropriate canonical signals"]
    G --> H["Include preferred URL in sitemap"]
    H --> I["Monitor selected canonical"]
    classDef assess fill:#FEF3C7,stroke:#D97706,color:#78350F
    classDef action fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
    classDef result fill:#DCFCE7,stroke:#16A34A,color:#14532D
    class A,B assess
    class C,D,E,F,G,H action
    class I result
```

### Canonical versus redirect

Use a redirect when the old URL should send users and crawlers to another URL. Use a canonical signal when duplicate or similar URLs need to remain accessible but one is preferred for indexing. They solve different problems.

Do not canonicalise unrelated pages to a popular page simply to try to transfer ranking signals. The canonical target should be a genuine representative of the duplicate cluster.

## 24. Core Web Vitals

Core Web Vitals are a set of user experience metrics used by Google to assess loading performance, interactivity and visual stability. The current core metrics are:

- **Largest Contentful Paint (LCP):** loading performance; measures when the largest content element in the viewport is rendered.
- **Interaction to Next Paint (INP):** responsiveness; measures interaction latency across the page visit.
- **Cumulative Layout Shift (CLS):** visual stability; measures unexpected layout movement.

Google's published “good” thresholds are generally assessed at the 75th percentile of page visits, segmented by mobile and desktop:
- LCP: 2.5 seconds or less.
- INP: 200 milliseconds or less.
- CLS: 0.1 or less.

Always verify current thresholds and definitions in web.dev and Google Search Central documentation before using them in a live performance specification.

### Core Web Vitals scorecard

| Metric | Good | Needs improvement | Poor |
|---|---:|---:|---:|
| LCP | ≤ 2.5 s | 2.5–4.0 s | > 4.0 s |
| INP | ≤ 200 ms | 200–500 ms | > 500 ms |
| CLS | ≤ 0.1 | 0.1–0.25 | > 0.25 |

### Diagnose by metric

**LCP:** inspect server response, render-blocking resources, resource discovery, image priority, font loading and client-side rendering. The largest element is often a hero image or heading, but it must be measured rather than guessed.

**INP:** inspect long JavaScript tasks, expensive event handlers, main-thread work and rendering after interactions. A page can load quickly and still feel unresponsive when users click, type or open menus.

**CLS:** reserve space for images, embeds and ads; avoid injecting content above existing content; use stable font loading; and test dynamic components. Unexpected movement is frustrating even when the page eventually loads.

### Performance diagnosis loop

```mermaid
flowchart TD
    A["Collect field and lab evidence"] --> B["Identify affected templates and devices"]
    B --> C{"Which metric is weak?"}
    C -->|LCP| D["Inspect loading path and largest element"]
    C -->|INP| E["Inspect interactions and main-thread work"]
    C -->|CLS| F["Inspect layout shifts and reserved space"]
    D --> G["Implement targeted fix"]
    E --> G
    F --> G
    G --> H["Test representative pages"]
    H --> I["Monitor field data"]
    I --> J["Confirm improvement and regressions"]
    classDef evidence fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
    classDef diagnose fill:#F3E8FF,stroke:#9333EA,color:#581C87
    classDef improve fill:#DCFCE7,stroke:#16A34A,color:#14532D
    class A,B evidence
    class C,D,E,F diagnose
    class G,H,I,J improve
```

### Lab data and field data

Lab tools simulate conditions and help isolate causes. Field data reflects real users and devices, often across a rolling time window. Use both. A perfect lab score does not guarantee that real users experience the page as fast, and a single lab test does not represent every device or network.

## 25. Google Search Console

Google Search Console (GSC) is a free service that helps site owners understand how their websites perform in Google Search and identify certain search-related issues. It provides performance data, indexing information, sitemap reporting, URL inspection and other reports depending on site type and current product availability.

It is not a complete analytics system. It does not show every query, every user or every ranking movement, and its reporting has aggregation, privacy and processing limitations.

### GSC operating loop

```mermaid
flowchart LR
    A["Performance report"] --> B["Find query, page, country and device patterns"]
    B --> C["URL inspection and indexing reports"]
    C --> D["Diagnose technical or content issue"]
    D --> E["Implement change"]
    E --> F["Monitor performance and indexing"]
    F --> A
    classDef observe fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
    classDef diagnose fill:#F3E8FF,stroke:#9333EA,color:#581C87
    classDef action fill:#DCFCE7,stroke:#16A34A,color:#14532D
    class A,B observe
    class C,D diagnose
    class E,F action
```

### Core reports and tools

| Report or tool | What it helps answer |
|---|---|
| Search results performance | Which queries and pages receive impressions and clicks? |
| URL inspection | What does Google know about this URL? |
| Page indexing | Which URL groups are indexed or excluded, and why? |
| Sitemaps | Was a sitemap processed and what URLs were discovered? |
| Core Web Vitals | How do real-user page experience metrics look? |
| Manual actions | Is there a reported manual action? |
| Security issues | Are security problems reported? |
| Links | What link patterns does the report expose? |

Report names and availability can change. Use the current Search Console interface and help documentation.

### Performance dimensions

- **Clicks:** clicks from Google Search to the property.
- **Impressions:** appearances in search results under the report's counting rules.
- **CTR:** clicks divided by impressions.
- **Average position:** an aggregated position metric with important interpretation limits.

Average position is not a stable universal rank for every user. It can vary by query, device, location, result feature and reporting aggregation. Do not report it as if every searcher sees one fixed position.

### Useful GSC analysis

- Compare the same date range year over year where seasonality matters.
- Separate branded and non-branded queries.
- Segment by page type, country and device.
- Find high-impression, low-CTR queries and inspect title/result presentation.
- Find pages with declining clicks and identify whether impressions also declined.
- Inspect pages with impressions but poor conversion.
- Compare query and page trends before and after a release.
- Use URL inspection for specific technical investigations, not as a substitute for sitewide analysis.

# Part V — Measurement, audits and change

## 26. SEO audits

An SEO audit is a structured investigation of a website's search performance, technical health, content quality, architecture and competitive position. A useful audit does not dump every warning from a crawler. It explains what matters, why it matters, how widespread it is, what evidence supports the diagnosis and what should happen next.

### Audit layers

```mermaid
flowchart TD
    A["Business goals and search opportunity"] --> B["Technical accessibility"]
    A --> C["Indexing and canonicalisation"]
    A --> D["Content and intent fit"]
    A --> E["Architecture and internal links"]
    A --> F["Authority and external reputation"]
    A --> G["Measurement and conversion"]
    B --> H["Evidence and affected URL groups"]
    C --> H
    D --> H
    E --> H
    F --> H
    G --> H
    H --> I["Prioritised remediation roadmap"]
    I --> J["Implementation and validation"]
    J --> K["Outcome review"]
    classDef scope fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
    classDef inspect fill:#F3E8FF,stroke:#9333EA,color:#581C87
    classDef action fill:#DCFCE7,stroke:#16A34A,color:#14532D
    class A scope
    class B,C,D,E,F,G,H inspect
    class I,J,K action
```

### Audit workflow

1. Clarify the business objective and the site's critical page types.
2. Establish a baseline using analytics, Search Console and available crawler data.
3. Crawl representative and important URL groups.
4. Review robots, sitemaps, status codes, redirects and canonical signals.
5. Inspect templates, rendering, mobile experience and Core Web Vitals.
6. Evaluate search intent, content quality, duplication and gaps.
7. Review internal linking and architecture.
8. Analyse backlinks and external reputation.
9. Check conversion tracking and commercial outcomes.
10. Prioritise findings and assign owners.
11. Validate fixes after deployment.
12. Measure results over an appropriate period.

### Prioritisation model

A simple score can make trade-offs explicit:

```text
Priority score =
(Impact × Affected scale × Confidence)
÷ Implementation effort
```

Use a consistent scoring scale. Add risk and dependencies for major engineering changes. A high score does not remove the need for judgement: a legal or security issue may require action regardless of SEO impact.

### Audit finding template

| Field | Example |
|---|---|
| Finding | Important category URLs are excluded by a crawl rule |
| Evidence | URL inspection, robots file and crawler test |
| Scope | 42 category URLs |
| Business impact | Search discovery and organic category demand |
| Root cause | Broad disallow pattern introduced in release |
| Recommendation | Correct rule and validate affected URLs |
| Owner | Web platform team |
| Priority | Critical |
| Validation | Fetch test, URL inspection and indexing monitoring |

## 27. SEO migrations

An SEO migration is a significant change to a website's domain, URL structure, platform, architecture, content, protocol or rendering system. Migrations can be risky because search engines must discover and process changed URLs while users still need a reliable experience.

A migration should be treated as a product and engineering release with SEO requirements—not as a last-minute redirect spreadsheet.

### Migration lifecycle

```mermaid
flowchart TD
    A["Define migration scope"] --> B["Baseline traffic, rankings, URLs and conversions"]
    B --> C["Inventory current URLs and templates"]
    C --> D["Map old URLs to new destinations"]
    D --> E["Design redirects, canonicals and internal links"]
    E --> F["Build and test staging environment"]
    F --> G{"Critical checks pass?"}
    G -->|No| H["Fix and retest"]
    H --> F
    G -->|Yes| I["Launch with monitoring"]
    I --> J["Crawl new site and test redirects"]
    J --> K["Monitor indexing, traffic and conversions"]
    K --> L["Resolve defects and document learnings"]
    classDef plan fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
    classDef build fill:#F3E8FF,stroke:#9333EA,color:#581C87
    classDef launch fill:#DCFCE7,stroke:#16A34A,color:#14532D
    class A,B,C,D,E plan
    class F,G,H build
    class I,J,K,L launch
```

### Before launch

- Export a complete URL inventory.
- Identify high-value URLs using traffic, conversions, links and strategic importance.
- Map old URLs to the closest equivalent new URLs.
- Prepare one-hop redirects where possible.
- Update internal links, canonicals, hreflang and sitemaps.
- Check robots and noindex settings.
- Test structured data and rendering.
- Benchmark important templates and Core Web Vitals.
- Prepare rollback and incident ownership.
- Confirm analytics and conversion tracking.

### At launch

- Verify DNS, HTTPS, redirects and server responses.
- Crawl the new site.
- Test a sample of high-value URLs and all important templates.
- Check robots.txt and sitemap access.
- Check that staging restrictions have not been carried into production.
- Monitor server errors, redirect loops and unexpected URL patterns.
- Keep the old domain and redirect infrastructure active for the required period.

### After launch

Monitor clicks, impressions, indexing, rankings, conversions, crawl errors and server logs where available. Segment by template, directory, market and device. A traffic decline can have multiple causes: seasonality, tracking changes, content changes, technical defects, market shifts or search system updates. Do not blame the migration without evidence, but do not ignore a sudden technical pattern either.

### Redirect mapping rule

Redirect to the closest genuinely equivalent destination. Do not send every old URL to the homepage. If no equivalent page exists, decide whether the content should be recreated, consolidated, retired or return an appropriate status.

## 28. Image and video SEO

Image and video SEO make visual content easier to discover, understand and use. They involve file delivery, context, metadata, accessibility, page integration and media-specific search experiences.

### Image SEO

- Use clear, descriptive filenames when practical.
- Choose modern, efficient formats when supported by the delivery stack.
- Resize images to the dimensions needed by the page.
- Use responsive image delivery.
- Provide useful alt text for informative images.
- Use empty alt text for purely decorative images.
- Add captions when they provide meaningful context.
- Place images near relevant text.
- Ensure images are accessible to crawlers when they are intended to be discovered.
- Avoid using text embedded in images as the only way to communicate important information.

### Video SEO

- Give each important video a clear topic and purpose.
- Use a descriptive title and useful description.
- Provide captions and transcripts where appropriate.
- Make the video accessible and playable.
- Provide a stable watch page when the video is a primary asset.
- Use VideoObject structured data when accurate and eligible.
- Supply thumbnails that accurately represent the video.
- Make key information available outside the video when the audience needs to scan or search it.
- Monitor watch behaviour and the page's organic outcomes.

### Media discovery pathway

```mermaid
flowchart TD
    A["Image or video asset"] --> B["Accessible file and player"]
    B --> C["Descriptive metadata and context"]
    C --> D["Relevant page and internal links"]
    D --> E["Search engine discovery"]
    E --> F["Media interpretation and eligibility"]
    F --> G["Potential image or video search visibility"]
    G --> H["User engagement and useful next step"]
    classDef asset fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
    classDef context fill:#F3E8FF,stroke:#9333EA,color:#581C87
    classDef outcome fill:#DCFCE7,stroke:#16A34A,color:#14532D
    class A,B asset
    class C,D,E,F context
    class G,H outcome
```

## 29. SEO forecasting

SEO forecasting estimates possible future organic search outcomes based on assumptions about demand, rankings, click-through rates, content coverage, conversion rates and implementation capacity.

Forecasts are scenarios, not promises. Search demand changes, competitors respond, rankings fluctuate, search result layouts evolve and search engines may not index or rank new content as expected.

### A simple forecasting model

```text
Estimated organic clicks =
Search demand × Expected share of impressions × Expected CTR
```

A commercial model can extend this:

```text
Estimated leads = Organic clicks × Lead conversion rate

Estimated customers = Leads × Sales qualification / close rate

Estimated revenue = Customers × Average revenue per customer
```

Be explicit about whether the search demand is total monthly volume, estimated addressable clicks or a query-level forecast. Do not multiply every keyword's volume by a generic CTR curve without considering overlap, intent, country, SERP features and ranking feasibility.

### Scenario model

| Input | Conservative | Base | Upside |
|---|---:|---:|---:|
| Monthly organic clicks | 4,000 | 6,000 | 8,000 |
| Conversion rate | 1.5% | 2.0% | 2.5% |
| Leads | 60 | 120 | 200 |
| Close rate | 10% | 15% | 20% |
| Customers | 6 | 18 | 40 |

These figures are illustrative assumptions, not market benchmarks. They demonstrate why a forecast should show the assumptions behind the result.

### Forecasting workflow

```mermaid
flowchart TD
    A["Define business outcome and time horizon"] --> B["Build query and page opportunity set"]
    B --> C["Estimate demand and current baseline"]
    C --> D["Model ranking and CTR scenarios"]
    D --> E["Model conversion and revenue"]
    E --> F["Add production and implementation capacity"]
    F --> G["Create conservative, base and upside cases"]
    G --> H["Track actuals against assumptions"]
    H --> I["Update model and decisions"]
    I --> B
    classDef model fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
    classDef scenario fill:#F3E8FF,stroke:#9333EA,color:#581C87
    classDef learn fill:#DCFCE7,stroke:#16A34A,color:#14532D
    class A,B,C,D,E,F model
    class G scenario
    class H,I learn
```

### Forecasting mistakes

- Treating keyword tool volumes as exact traffic.
- Assuming every planned page will rank.
- Using one CTR assumption for every query and result layout.
- Ignoring query overlap between pages.
- Ignoring production, engineering and review capacity.
- Treating rankings as stable.
- Forecasting revenue without conversion and sales assumptions.
- Presenting upside as the expected outcome.
- Failing to compare actual performance with the forecast.

## 30. Organic search measurement

Organic search measurement connects search visibility to user behaviour and business results. A report that only tracks rankings or sessions is incomplete. The right measurement system should explain whether the organisation is becoming easier to discover, attracting the right people, satisfying their needs and generating valuable outcomes.

### Measurement hierarchy

```mermaid
flowchart TD
    A["Search visibility"] --> B["Impressions and query coverage"]
    B --> C["Clicks and organic visits"]
    C --> D["Engaged and qualified visits"]
    D --> E["Leads, signups or transactions"]
    E --> F["Revenue, retention and customer value"]
    F --> G["Investment and efficiency decisions"]
    G --> H["Content, technical and product priorities"]
    H --> A
    classDef visibility fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
    classDef engagement fill:#F3E8FF,stroke:#9333EA,color:#581C87
    classDef business fill:#DCFCE7,stroke:#16A34A,color:#14532D
    class A,B,C visibility
    class D engagement
    class E,F,G,H business
```

### Core metrics

| Layer | Metrics | Interpretation |
|---|---|---|
| Visibility | Impressions, query coverage, indexed URLs | Can the site appear? |
| Search engagement | Clicks, CTR, result position | Do people choose the result? |
| Website behaviour | Engaged sessions, key events, landing-page behaviour | Does the visit create useful engagement? |
| Conversion | Leads, purchases, trials, bookings | Does organic search contribute to action? |
| Commercial value | Revenue, gross profit, customer value | Is the channel economically useful? |
| Efficiency | Cost per qualified lead, content cost, contribution margin | Is the investment productive? |

### Segment before interpreting

Separate branded from non-branded search. Segment by country, device, directory, page type, intent and new versus returning audience where the data supports it. A site can grow branded demand while non-branded discovery declines. An ecommerce category can improve while editorial traffic falls. Aggregates hide these differences.

### Attribution limitations

Organic search often assists a journey that ends through another channel. Analytics systems use attribution models and identity rules that can change reported contribution. Search Console and web analytics measure different things and should not be expected to reconcile exactly.

Use a consistent measurement definition, document the source, and combine quantitative data with customer and sales evidence. Do not claim that organic search caused all revenue from users who touched an organic session.

### Illustrative organic search trend

The graph below uses invented monthly clicks to demonstrate trend reading. It is not a forecast or benchmark.

```mermaid
xychart-beta
    title "Illustrative monthly organic clicks"
    x-axis ["Jan", "Feb", "Mar", "Apr", "May", "Jun", "Jul", "Aug"]
    y-axis "Clicks" 0 --> 12000
    line [4200, 4500, 4700, 5100, 5600, 6200, 6800, 7600]
```

### Illustrative channel efficiency comparison

This fictional comparison shows why traffic volume alone is not a business outcome. The values are invented.

```mermaid
xychart-beta
    title "Illustrative qualified leads by acquisition channel"
    x-axis ["Organic", "Paid search", "Social", "Referral"]
    y-axis "Qualified leads" 0 --> 300
    bar [210, 260, 95, 125]
```

### Reporting cadence

| Cadence | Review | Decision |
|---|---|---|
| Weekly | Technical incidents, indexing anomalies, major query/page movement | Investigate and respond |
| Monthly | Page and query performance, conversions, content performance | Reallocate work |
| Quarterly | Market opportunity, content portfolio, technical roadmap, forecast | Strategic priorities |
| After major release | Crawlability, indexing, redirects, tracking, templates | Validate release |

# Part VI — Applied operating system

## A. The 90-day SEO operating plan

The plan below is a starting model for a team with a functioning website and some access to analytics and engineering. A new site, enterprise migration or highly regulated market may require a different sequence.

### Days 1–15: establish the truth

- Confirm business goals, markets, products and conversion definitions.
- Verify Search Console and analytics access.
- Establish organic search baselines.
- Inventory templates, URL groups and critical pages.
- Identify urgent indexing, security and crawl issues.
- Review branded and non-branded search separately.
- Interview sales, support and product teams for audience language.

**Exit condition:** the team can explain the site's current search position, major risks and highest-value page groups.

### Days 16–30: build the opportunity model

- Research queries and search intent.
- Cluster and map keywords.
- Review competitor result pages and content gaps.
- Audit architecture and internal links.
- Prioritise technical and content fixes.
- Build a 90-day implementation backlog with owners.
- Define measurement and reporting rules.

**Exit condition:** opportunities are mapped to pages, actions and accountable owners.

### Days 31–60: implement high-confidence work

- Fix high-impact crawl, index and canonical issues.
- Improve priority category, product and service pages.
- Publish or update high-value content.
- Improve internal linking.
- Validate structured data where relevant.
- Improve measured performance bottlenecks.
- Start legitimate digital PR or link-earning activity.

**Exit condition:** priority changes are deployed and technically validated.

### Days 61–90: measure and improve

- Review query and page performance.
- Inspect index coverage and crawl behaviour.
- Compare conversions and qualified outcomes.
- Identify pages with impressions but weak click-through.
- Identify pages with traffic but weak conversion.
- Update the forecast using observed evidence.
- Plan the next quarter's experiments and releases.

**Exit condition:** the team has an evidence-backed next-quarter roadmap.

## B. SEO opportunity brief template

```text
Opportunity name:
Business objective:
Target audience:
Search problem:
Primary query theme:
Supporting query themes:
Search intent:
Current result-page observations:
Target URL or proposed URL:
Existing page overlap:
Recommended content or technical change:
Evidence and data sources:
Expected outcome:
Assumptions:
Risks and dependencies:
Owner:
Effort estimate:
Priority:
Success metric:
Review date:
```

## C. Technical SEO release checklist

- [ ] Important URLs return the intended HTTP status.
- [ ] Production pages are not blocked accidentally.
- [ ] No unintended `noindex` directives exist.
- [ ] Canonical URLs are correct and consistent.
- [ ] Redirects resolve to relevant destinations.
- [ ] Internal links use preferred URLs.
- [ ] XML sitemap contains intended canonical URLs.
- [ ] Structured data matches visible content.
- [ ] JavaScript-rendered content is accessible as intended.
- [ ] Mobile layouts and navigation work.
- [ ] Core Web Vitals are measured on representative templates.
- [ ] Analytics and conversion events are functioning.
- [ ] Staging protections are not present on production.
- [ ] Error logs and monitoring are ready.

## D. Content page quality checklist

- [ ] The page serves a clearly defined audience need.
- [ ] The intent matches the page type.
- [ ] The title accurately describes the page.
- [ ] The opening confirms the task and gives a useful direction.
- [ ] The content is accurate, current and sufficiently detailed.
- [ ] Claims are supported by credible evidence.
- [ ] Examples are specific and useful.
- [ ] The page adds something beyond generic summaries.
- [ ] Headings create a logical structure.
- [ ] Images and media are useful and accessible.
- [ ] Internal links support the reader's next step.
- [ ] The conversion action fits the intent.
- [ ] Ownership and review date are defined.

## E. SEO experiment design

An SEO experiment should isolate a meaningful change as far as practical. SEO is difficult to experiment on because search engines control crawling and ranking, results are affected by seasonality and competitors, and pages may be interdependent.

A disciplined experiment records the hypothesis, affected pages, change, comparison method, observation window and limitations.

### Example

**Observation:** a set of category pages receives impressions but has a low click-through rate compared with similar pages.

**Hypothesis:** clearer titles that communicate product range and audience value may improve search result selection.

**Change:** revise titles for a defined group of comparable pages.

**Measurement:** compare clicks, impressions and CTR before and after; inspect query mix and position changes; use a comparison group if feasible.

**Limitations:** result features, seasonality, ranking changes and query mix may affect outcomes. The experiment does not prove that title wording alone caused any movement.

### Experiment loop

```mermaid
flowchart LR
    A["Observe a pattern"] --> B["Form a testable hypothesis"]
    B --> C["Select pages and comparison"]
    C --> D["Implement controlled change"]
    D --> E["Wait for sufficient search processing"]
    E --> F["Measure relevant outcomes"]
    F --> G{"Evidence supports hypothesis?"}
    G -->|Yes| H["Expand carefully"]
    G -->|No or unclear| I["Revise, retest or stop"]
    H --> A
    I --> A
    classDef learn fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
    classDef test fill:#F3E8FF,stroke:#9333EA,color:#581C87
    classDef decision fill:#DCFCE7,stroke:#16A34A,color:#14532D
    class A,B learn
    class C,D,E,F test
    class G,H,I decision
```

## F. Common SEO failure patterns

| Failure | Why it fails | Better response |
|---|---|---|
| Publishing for every keyword variation | Creates duplication and thin pages | Cluster by intent and distinct need |
| Chasing volume alone | Can attract low-value traffic | Evaluate relevance and commercial value |
| Treating technical scores as strategy | Fixes low-impact warnings | Prioritise real user and search-system problems |
| Buying manipulative links | Creates policy and reputation risk | Earn relevant editorial references |
| Blocking URLs to remove them from search | Robots.txt is not an index-removal tool | Use the correct indexing and access controls |
| Canonicalising unrelated pages | Sends conflicting signals | Canonicalise genuine duplicates |
| Launching a migration without URL mapping | Breaks discovery and user journeys | Inventory, map, test and monitor |
| Publishing mass-generated pages | Creates low-value search inventory | Apply strict eligibility and quality gates |
| Reporting rankings without outcomes | Hides commercial performance | Connect visibility to qualified actions |
| Treating SEO as a one-off audit | Issues and opportunities keep changing | Operate a continuous improvement cycle |

# Part VII — Knowledge check and capstone

## Knowledge check

Try these before revealing the answer key. Explain the reasoning, not just the definition.

<details>
<summary><strong>Questions 1–10: search foundations</strong></summary>

1. Explain the difference between crawling, indexing and ranking.
2. Why can a page be crawled but not indexed?
3. What is search intent, and why should it influence page type?
4. Why is keyword volume not enough to prioritise an opportunity?
5. When should two related queries be grouped into one keyword cluster?
6. What evidence would make you create separate pages for two similar keyword groups?
7. What is the difference between on-page and off-page SEO?
8. Give three examples of technical SEO problems that can prevent useful pages from being discovered or processed.
9. Why does local SEO require accurate real-world business information?
10. What problem does hreflang help solve, and what does it not do?

</details>

<details>
<summary><strong>Questions 11–20: implementation</strong></summary>

11. What makes a programmatic SEO page genuinely useful rather than a thin template variation?
12. Why is enterprise SEO partly an organisational change-management problem?
13. What makes content useful for search beyond the presence of keywords?
14. Describe a legitimate link-earning asset.
15. Why should a team not treat a third-party domain authority score as a Google metric?
16. What makes an internal link useful to a reader?
17. Why should website architecture reflect audience tasks and business structure?
18. What is the difference between Schema.org and structured data?
19. Why does valid structured data not guarantee a rich result?
20. Why is robots.txt not a reliable way to remove a URL from the search index?

</details>

<details>
<summary><strong>Questions 21–30: technical and measurement</strong></summary>

21. When should a redirect be used instead of a canonical tag?
22. Name the three current Core Web Vitals and explain what each measures.
23. Why should Search Console and web analytics not be expected to match exactly?
24. What should a useful SEO audit deliver beyond a list of warnings?
25. Name five tasks that should happen before an SEO migration.
26. How can image and video SEO improve accessibility as well as discovery?
27. Why should SEO forecasts use scenarios rather than a single guaranteed number?
28. Why is branded versus non-branded segmentation important?
29. What should be monitored immediately after a site migration?
30. Describe a complete SEO measurement hierarchy from visibility to commercial value.

</details>

<details>
<summary><strong>Reveal answer key</strong></summary>

1. Crawling is fetching a URL; indexing is processing and potentially storing it; ranking is ordering eligible results for a query.
2. It may be blocked from indexing, duplicate, low-value, inaccessible during processing, or selected as a duplicate of another canonical URL.
3. Intent is the task behind a query. It influences whether the right answer is a guide, comparison, product page, local listing or another format.
4. Volume does not show relevance, conversion potential, competition, feasibility or business value.
5. When the queries express substantially the same need and the same page can satisfy them well.
6. Different result sets, page types, audience needs, product requirements or tasks may justify separate pages.
7. On-page SEO concerns page content and page-level signals; off-page SEO concerns reputation and references beyond the site.
8. Examples include accidental robots blocking, server errors, inaccessible rendering resources, broken internal links, incorrect noindex or canonical directives.
9. Local visibility depends on trustworthy information about a real business, its location, services and customer experience.
10. Hreflang helps indicate language and regional alternatives. It does not translate content or guarantee ranking.
11. It must meet a distinct user need, use accurate data, provide meaningful unique value and be maintained.
12. Recommendations need coordination across engineering, product, content, design, legal, analytics and regional teams.
13. Accuracy, intent fit, completeness, evidence, clarity, usefulness, originality and good information design.
14. An original dataset, useful calculator, research report or detailed resource that relevant publishers may independently choose to reference.
15. It is a third-party estimate, not a published Google ranking metric.
16. It is contextually relevant, uses clear anchor text and helps the reader reach a useful next step.
17. It makes the site understandable and navigable while helping teams maintain content and URL relationships.
18. Schema.org is a vocabulary of types and properties; structured data is the broader practice of encoding information in a machine-readable structure.
19. Eligibility and display depend on search engine policies and systems; valid markup is not a display guarantee.
20. Crawling restrictions do not reliably prevent a URL from being known or indexed through other signals.
21. Use a redirect when the old URL should send users and crawlers to a replacement; use canonicalisation to indicate a preferred URL among accessible duplicates.
22. LCP measures loading, INP responsiveness, and CLS visual stability.
23. They use different systems, definitions, processing, privacy thresholds and attribution rules.
24. Evidence, affected scope, root cause, business impact, prioritised recommendations, owners and validation steps.
25. URL inventory, baseline, URL mapping, redirect design, canonical and sitemap planning, staging tests, analytics validation and rollback planning.
26. Captions, transcripts, descriptive alt text and clear context make media more usable while also helping systems understand it.
27. Demand, ranking, CTR, conversion and competition are uncertain. Scenarios expose assumptions and avoid false certainty.
28. Brand demand can hide changes in non-brand discovery, which often represents a different acquisition opportunity.
29. Redirects, status codes, crawlability, indexing, traffic, conversions, server errors, canonicals, sitemaps and tracking.
30. Visibility → clicks → qualified visits → leads or transactions → revenue and customer value → efficiency and investment decisions.

</details>

## Capstone: build an SEO operating strategy

### Scenario

You are responsible for organic search at a growing software company. The website has a homepage, product pages, a blog and a small set of comparison pages. Organic traffic is growing slowly, but the leadership team does not know whether the traffic is commercially valuable. The content team publishes regularly, engineering capacity is limited, and the site has not had a structured technical audit in the last year.

Build a 90-day SEO strategy that can be executed by a small cross-functional team.

### Required deliverables

- [ ] Business and audience diagnosis.
- [ ] Search intent and keyword opportunity research.
- [ ] Keyword clusters and URL mapping.
- [ ] Technical SEO audit with evidence and prioritisation.
- [ ] Content portfolio and page improvement plan.
- [ ] Internal linking and website architecture recommendations.
- [ ] Backlink and reputation assessment.
- [ ] Measurement framework connecting search to business outcomes.
- [ ] Forecast with conservative, base and upside scenarios.
- [ ] 90-day roadmap with owners, dependencies and decision gates.

### Evaluation rubric

| Dimension | Weight | What good work demonstrates |
|---|---:|---|
| Audience and intent understanding | 15% | Correctly identifies search tasks and page needs |
| Research and mapping | 15% | Clusters and maps queries without creating needless duplication |
| Technical diagnosis | 20% | Uses evidence and prioritises material problems |
| Content and architecture | 15% | Builds useful, connected pages |
| Authority strategy | 10% | Focuses on legitimate reputation and relevant references |
| Measurement and forecast | 15% | Connects search visibility to qualified outcomes and exposes assumptions |
| Execution plan | 10% | Assigns owners, dependencies and validation steps |

### What a strong submission looks like

A strong submission does not recommend “publish 50 blogs and build 100 backlinks.” It explains which audience problems are worth serving, which pages should exist, what is currently preventing those pages from performing, what the team can realistically implement, and how the business will know whether the work mattered.

# Visual index

| Question | Visual |
|---|---|
| How does a search engine process information? | Search engine pipeline |
| Where can a URL fail? | Crawl and indexing diagnostic |
| How does intent shape page choice? | Intent-to-page flow |
| How are keywords turned into page plans? | Clustering workflow |
| How should content be structured? | On-page page anatomy |
| How do off-page signals connect? | Off-page ecosystem |
| How does local visibility work? | Local search system |
| How should international pages be planned? | International implementation flow |
| How does ecommerce architecture connect pages? | Ecommerce hierarchy |
| When is programmatic SEO appropriate? | Programmatic SEO system |
| How do enterprise teams work together? | Enterprise operating model |
| How does link earning work? | Link earning loop |
| How should backlinks be inspected? | Backlink analysis workflow |
| How do internal links support journeys? | Internal link architecture |
| How is site architecture designed? | Architecture design model |
| How is structured data deployed? | Structured data workflow |
| How do robots and sitemaps work together? | Crawl discovery model |
| How should canonical choices be made? | Canonical decision flow |
| How are Core Web Vitals diagnosed? | Performance diagnosis loop |
| How should GSC inform action? | GSC operating loop |
| How does an audit become a roadmap? | Audit layers |
| How should a migration run? | Migration lifecycle |
| How is media discovered? | Media discovery pathway |
| How should forecasts be built? | Forecasting workflow |
| How does SEO connect to business? | Measurement hierarchy |

# Further reading and primary references

The following sources are the technical reference layer for this discipline. Search products and documentation change; verify current guidance before implementation.

1. Google Search Central — SEO Starter Guide: https://developers.google.com/search/docs/fundamentals/seo-starter-guide
2. Google Search Central — How Search Works: https://developers.google.com/search/docs/fundamentals/how-search-works
3. Google Search Central — Crawling and indexing: https://developers.google.com/search/docs/crawling-indexing/overview
4. Google Search Central — Robots.txt introduction: https://developers.google.com/search/docs/crawling-indexing/robots/intro
5. Google Search Central — Sitemaps: https://developers.google.com/search/docs/crawling-indexing/sitemaps/overview
6. Google Search Central — Canonicalization: https://developers.google.com/search/docs/crawling-indexing/consolidate-duplicate-urls
7. Google Search Central — Structured data introduction: https://developers.google.com/search/docs/appearance/structured-data/intro-structured-data
8. Google Search Central — Search Essentials and spam policies: https://developers.google.com/search/docs/essentials
9. Google Search Console Help: https://support.google.com/webmasters/
10. web.dev — Web Vitals: https://web.dev/articles/vitals
11. Schema.org — Full vocabulary: https://schema.org/
12. Bing Webmaster Guidelines: https://www.bing.com/webmasters/help/webmaster-guidelines-30fba23a

## Final operating principle

SEO is the discipline of connecting a real audience need to a useful page, making that page accessible and understandable, earning the trust and references that help it compete, and measuring whether the resulting discovery creates value.

The durable advantage does not come from finding a loophole in an algorithm. It comes from understanding people better, building a better information system, maintaining technical quality and learning from evidence faster than competitors.

---

## Interactivity and rendering notes

This chapter uses GitHub-native Markdown, Mermaid flowcharts, diagrams, quadrant and XY charts, expandable sections and task checklists. The diagrams are visual explanations, not live dashboards. Charts labelled illustrative use invented data for teaching. For live, filterable reporting, connect real datasets to a dedicated analytics tool.
