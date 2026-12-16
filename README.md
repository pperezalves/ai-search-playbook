# AI Search & SEO Playbook

I use this checklist for technical audits, launches, and content updates. Start with the URLs tied to a conversion or a decision, and record a baseline before changing anything.

## Scope and baseline

- [ ] Record the domain, environment, markets, languages, templates, conversion goals, owners, and access. Select critical URLs, representative pages for each template, and comparable pages for tests.
- [ ] Export 28 days of Search Console and GA4 data. Include the previous period and a year-over-year comparison where comparable. Segment by brand/non-brand, market, device, and landing page where available. Note seasonality, site changes, and tracking gaps.
- [ ] Mark each check as Pass, Partial, Fail, N/A (with reason), or Not tested (with dependency). Record the URL, date, evidence, impact, action, owner, and acceptance criteria.

## Technical checklist

| **Area** | **What to verify** | **Tools** |
| --- | --- | --- |
| Discovery | Sitemap entries are eligible canonical URLs. Important pages are reachable through internal HTML links. Check for orphan URLs and excessive click depth. | Screaming Frog, sitemap, Search Console |
| Access and crawling | Check HTTP status, robots.txt, meta robots, X-Robots-Tag, redirects, and recurring errors. Distinguish between controls for search and training. Check WAF/CDN rules and logs when available. | Crawl, headers, logs, URL Inspection, crawler documentation |
| Indexing | Compare declared and selected canonicals. Inspect exclusions, soft 404s, duplicates, and "Crawled" or "Discovered – currently not indexed" groups. Check representative URLs before assigning a cause. | Search Console Page Indexing and URL Inspection, Bing Webmaster Tools |
| Rendering and performance | Compare source and rendered HTML for copy, links, H1, CTA, and structured data. Test mobile navigation and review field Core Web Vitals when available. | Screaming Frog JavaScript rendering, DevTools, PageSpeed Insights, CrUX |
| International SEO | Check reciprocal hreflang, canonicals, status, sitemaps, and links for switching markets, where applicable. Test the language, currency, and local offer on actual URLs. | Crawl, Search Console, browser |
| On-page and intent | Check missing or duplicate titles, descriptions, and H1s against editorial guidelines. Review overlap by query and URL, descriptive headings, internal links, and the conversion destination. | Crawl, Search Console, Semrush, SERP review |
| Passage extraction and context | Read the visible passage on its own. Where necessary, name the entity, its relationship to the offer, the location, and relevant conditions. Verify facts, sources, dates, and useful material that should be preserved. | Rendered HTML, editorial review, primary sources |
| Structured data and entity consistency | Validate relevant schema types and check that they match the visible text. Compare names, locations, offers, and key attributes with official profiles, relevant listings, booking platforms, and feeds. | Rich Results Test, Schema Markup Validator, Business Profile or Merchant Center where applicable |
| Measurement | Test the events and destinations for forms, calls, purchases, or bookings. Distinguish identifiable referrals from direct traffic. Validate cross-domain measurement where applicable. | GA4, DebugView, CRM, Search Console |

## Visibility in AI answers

1. Build a fixed panel by market. Include informational, recommendation, comparison, branded, non-branded, and follow-up questions. Record where each prompt came from and keep wording stable between rounds.
2. Choose the surfaces that matter for the site: Google AI Overviews, AI Mode, ChatGPT Search, Copilot, and Perplexity, depending on access. Record the date, platform, visible version, location, language, search mode, session, and run number. Run each prompt independently three times per surface when practical. Keep errors and unavailable surfaces separate from valid answers without a mention.
3. Save the answer or screenshot, competitors named, source domains, and exact URLs. Preserve the observed URL and use a second field for the verified canonical when grouping. Label sources as first-party, third-party, competitor, or official. Record what each source supports, its market and recency, and any errors.
4. Code each answer separately for a **mention** (name appears), **recommendation** (offer is suggested), **first-party citation** (the brand's domain is linked), and **third-party citation about the brand**. The same answer can have several signals. Save the passage that supports each label.

| **KPI** | **Calculation or source** |
| --- | --- |
| Mention, recommendation, and first-party citation rate | Valid answers with the signal ÷ valid answers on the same surface and segment |
| AI Overview activation | Successful eligible searches with an Overview ÷ successful eligible searches in the panel |
| Sample share of voice | Brand occurrences ÷ all occurrences in the fixed comparison group, counting each brand once per answer |
| Factual accuracy | Correct claims ÷ claims checked; report unverifiable claims separately |
| Citation coverage | Distinct first-party URLs cited, priority URLs cited, and frequency by theme and source over time |
| Visibility and business performance | Native Search Console and Bing metrics when available; identifiable referrals and events in GA4; qualified leads, bookings, and measured revenue from the CRM or sales platform |

Compare results by platform, market, and intent. Show counts with percentages and keep the denominator. Bing grounding queries and the panel's prompts are different datasets. Use the Search Console generative report where available and document what it covers. [Google Search Central](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide) · [Bing Webmaster Tools](https://blogs.bing.com/webmaster/2026/10/introducing-topics-portfolio-beta-in-ai-performance/)

## Google generative search metrics via the Search Console API

The Search Analytics API accepts `scope: "generativeAi"` for clicks, impressions, and CTR from supported Google generative search features. For `type: "web"`, it covers both AI Overviews and AI Mode without separating them. The API also supports `webMultimodal` and `discover` in this scope. Data goes back to May 18, 2026; May is a partial month. [Google announcement](https://developers.google.com/search/blog/2026/12/search-console-api-ai-platforms?hl=en) · [API reference](https://developers.google.com/webmaster-tools/v1/searchanalytics/query) · [Generative AI performance report](https://support.google.com/webmasters/answer/16984139).

### Keep metrics separate

| **Source** | **What it measures** | **How to interpret it** |
| --- | --- | --- |
| Search Console `generativeAi` | Clicks, impressions, and CTR for the requested Google search type | Measures Google generative search performance. It does not expose prompts or measure sessions. |
| Search Console `overall` (default) | Overall search performance for the requested type, including generative features | Do not add this to the generative total or use it as a “non-AI” series. |
| GA4 AI referral reporting | Sessions, engaged sessions, key events, and attributed revenue from identifiable AI referrals | Measures what happens after a visit. It does not measure impressions or clicks in Google AI features. |
| Prompt and citation panel | Observed mentions, recommendations, answers, and cited URLs across selected platforms | Measures the panel sample. Keep platform, prompt, repetition, and denominator in the data. |

Do not equate Search Console clicks with GA4 sessions or add them to mentions and citations. The definitions, attribution, and coverage differ.

### Set up the request

- Confirm property access and use `sites.list` to find the exact `siteUrl` (for example, `sc-domain:example.com` or a URL-prefix property).
- Authorize the request with OAuth scope `https://www.googleapis.com/auth/webmasters.readonly`. This controls API access; it is separate from the `generativeAi` data scope in the request body.
- Keep one configuration row per property with an identifier, active status, search types, and start date. Request each search type separately. Backfill no earlier than May 18, 2026, or the first date available for the property.

Send a POST to `https://www.googleapis.com/webmasters/v3/sites/{siteUrl}/searchAnalytics/query`. Example:

```json
{
  "startDate": "2026-11-01",
  "endDate": "2026-11-30",
  "type": "web",
  "scope": "generativeAi",
  "dimensions": ["page", "country"],
  "aggregationType": "auto",
  "dataState": "final",
  "rowLimit": 25000,
  "startRow": 0
}
```

Use separate requests for daily trends (`date`), URL performance (`page`), market distribution (`country`), page-by-market (`page` and `country`), or device breakdowns. Use an ungrouped request for property totals. Country codes are ISO 3166-1 alpha-3 (for example, GBR, AUS, BRA, ESP, FRA). Search Analytics dates use Pacific Time. Match the period, scope, type, filters, and aggregation across comparisons.

Use `dataState: "final"` for closed reports. If you use `"all"`, flag recent data as provisional. When grouping or filtering by page, use `"auto"` or `"byPage"`, not property aggregation. Save the returned `responseAggregationType`.

Paginate with `startRow` in batches of up to 25,000 rows. Pagination does not guarantee exhaustive results; the API may return only top rows. For large datasets, split the requests by period, country, or page filter, and record the coverage and limits.

### Reporting and refresh

| **Sheet** | **Contents** |
| --- | --- |
| `Properties` | Property configuration, search types, start date, active status |
| `GSC_Daily` | Date, property, search type, clicks, impressions, CTR, and aggregation |
| `GSC_Monthly` | Monthly generative search totals by property and type |
| `GSC_Pages` | URL performance, with country for page-by-market requests |
| `GSC_Countries` | Country breakdown |
| `GSC_MoM` | Current month, previous month, absolute and percentage changes |
| `GA4_AI_Monthly` | Monthly sessions and outcomes from identifiable AI referrals |
| `GA4_AI_Sources` | Identifiable source or platform breakdown |
| `Sync_Log` | Run timestamp, property, type, period, row count, pagination, status, and errors |

Store the raw property, `type`, `scope`, period, dimensions, `keys`, metrics, and `responseAggregationType`. Preserve the URL sent back by the API, including www/non-www variants. Google may already attribute data to a canonical URL, so the export cannot undo upstream consolidation.

Run a historical backfill once. Refresh the two most recent months on subsequent runs, replacing existing rows rather than appending duplicates. Keep older months stable unless a correction is documented. Log partial periods and failed requests.

Calculate monthly CTR as **total clicks ÷ total impressions**, not the daily CTR average. Report month-over-month clicks and impressions in absolute and percentage changes, and CTR in percentage points. Use N/A when the previous value is zero. Compare complete months: the first available full-month comparison in this dataset is July versus June 2026.

### Validation and limitations

- Compare a sample with Search Console using the same property, dates, type, dimensions, filters, and final data state.
- Check `responseAggregationType`. Property totals can differ from the sum of URL rows because the levels count differently. Do not substitute page sums for property totals.
- Validate CTR as a ratio between 0 and 1 before display formatting. Use N/A when there are zero impressions. Check country keys, URLs, dates, duplicates, and pagination.
- Distinguish zero from missing rows. A property-level request may return no rows when there were no impressions. A missing page or country in a grouped request is not necessarily a zero.
- If API and UI totals differ, first check aggregation, canonicals, time zone, search type, filters, data state, and limits.
- The generative scope does not return average position, a query breakdown, prompt text, answers, or cited sources. It does not separately report AI Overviews and AI Mode. Do not infer any of these from the export.
- This scope covers `web`, `webMultimodal`, and `discover`. It excludes Search Labs, the Gemini app, and other Google products outside the documented Search and Discover coverage. In Discover, the source page can differ from the click destination.

### Interpreting the results

- **Clicks and impressions rise, with stable CTR:** exposure rose and generated more clicks. Check which pages and markets account for the change.
- **Impressions rise while CTR falls:** check intent, page fit, country, device, and SERP context before changing copy or metadata.
- **Clicks rise on flat impressions:** check CTR and changes in the page, country, or device mix.
- **Markets diverge:** compare local pages, language, hreflang, offers, and content fit. Do not extrapolate from one market to another.
- **High-exposure pages:** prioritize URLs that help people decide, and compare with the next step, such as a product visit, demo request, or qualified lead. Search Console alone cannot measure those outcomes.
- **B2B software example:** compare non-branded clicks by topic and market with visits from articles to product pages, demo requests, and qualified leads. Separate article citations from product-page citations and flag incorrect claims about availability or jurisdiction.
- **Professional services example:** report markets separately. Compare non-branded clicks to service pages with inquiries, leads, and pipeline. Check whether citations point to the correct country and whether service and case-study pages support the claims being made.

An increase in Google generative clicks is not evidence of increased visibility in ChatGPT or Perplexity. A panel citation is not evidence of traffic or incremental revenue. Keep Google generative search, overall Search Console results, GA4 AI referrals, and the observed AI answer panel separate.

## Documented practices and hypotheses

**Documented:** Make pages crawlable, indexable, and eligible under each platform's published controls. Publish original, verifiable content; use clear internal links and applicable structured data. Review OAI-SearchBot controls separately from GPTBot. Eligibility lets a page be considered; it does not guarantee selection. [Google Search Central](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide) · [OpenAI crawler documentation](https://developers.openai.com/api/docs/bots).

**Test before claiming an effect:** Useful FAQs, decision tables, original evidence, and more explicit entity attributes may improve some answers or citations. Test those changes against a baseline. Evaluate `llms.txt` only where platform use is documented or observable; Google says it does not use it for Search. Treat effects attributed to layout, source preference, or derived queries as hypotheses unless you have evidence. [Google Search Central](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide).

## GEO experimentation protocol

Use this protocol to test a specific change to an existing page. Define the diagnosis, hypothesis, comparison group, and decision criteria before publishing. A test of what a model can extract from a page you supply is not a test of whether the platform would find that page on its own.

### Research evidence and limits

[Tian et al., *Diagnosing and Repairing Citation Failures in Generative Engine Optimization*](https://arxiv.org/abs/2603.09296), accepted at NeurIPS 2026, classified 949 cited/uncited comparisons. These figures describe the authors’ sample, not the web at large.

| **Failure type** | **Share in the study** | **Audit question** |
| --- | --- | --- |
| Semantic alignment | 65.5% | Does the page answer the intent with the requested details for the correct market? |
| Technical integrity | 23.6% | Can relevant content be fetched and parsed without rendering issues, blocking, or excessive boilerplate? |
| System-level exclusion | 5.5% | Could source preference, redundancy, or context limits account for the result? Treat this as a hypothesis unless directly observable. |
| Content quality | 5.4% | Is the material too thin, fragmented, or hard to extract? |

The MIMIQ benchmark used 204 pages across more than 20 topics and 12,240 queries. AgentGEO improved citation rates by 15–40% relative in the tested setups, editing roughly 5% of content versus 25% for the comparison methods. Most tests were simulated, and the main experiment supplied the target page to isolate citation after retrieval. In a separate 160-query ChatGPT Search test with explicit instructions to fetch public URLs, citation rose from 39.3% to 48.2%. The authors did not test Google AI Overviews or AI Mode. The 5% figure is a study result, not a prescribed edit size.

Start by checking whether the right page is accessible and answers the question. Generic tactics such as adding statistics, quotes, or citations did not perform consistently across the study’s setups. Record the difference between a published research result, repeated observation in a live platform, a hypothesis to test, and an effect that has not been demonstrated.

### Pilot design

Choose existing pages with a clear search intent and enough baseline data to evaluate the proposed change. Let the scope of the test determine how many pages you include.

- When comparing pages, look for similar markets, topics, intent, templates, and baseline trends. Record meaningful differences in visibility, page age, citation history, authority, inbound links, and click depth.
- Prefer service, product, or case-study pages with enough baseline data and a clear citation opportunity. Avoid the homepage in the first test if a change could affect interpretation across the site. Exclude pages undergoing major concurrent work.
- Fix critical errors when you find them. Record any changes that could affect the comparison.
- Keep unrelated changes to navigation, templates, campaigns, schema, and `llms.txt` out of the intervention.
- Split each page's query panel into roughly **67% for diagnosis and 33% for validation**. Freeze the validation set before writing. Use natural phrasing and variants of the same need. Do not name the target brand or domain in the non-branded panel. Monitor branded questions separately from the primary KPI.

### Diagnosis and source comparison

| **Area** | **What to check** |
| --- | --- |
| Intent and coverage | Is the main answer easy to find? Does it cover the criteria, objections, and details the question asks for? |
| Entities and context | Does the passage identify the business, offer, industry, location, and relationships clearly? Do other official sources describe the same entity consistently? |
| Specificity and freshness | Are necessary dates, conditions, qualifications, examples, and approved facts present? Is anything stale or written for the wrong market? |
| Extraction and presentation | Is the relevant text visible and near a descriptive heading? Check source and rendered HTML; note content buried in tabs, widgets, long copy, or boilerplate. |
| Technical integrity | Check HTTP status, robots, canonical, indexing, rendered content, HTML links, WAF/CDN rules, and parsing issues. |
| Accuracy and evidence | Confirm facts against primary sources. Check consistency between schema and visible content, and flag unsupported promises or results. |

Save the observed answer, exact URLs, source titles, dates, and the passages that support individual claims. Compare the target page with the sources that were cited for the same question, market, and platform. A citation does not establish that a source is objectively better. Classify the likely gap, record the evidence and degree of confidence, and propose the smallest change that addresses what you found.

### Hypotheses to test

| **ID** | **Hypothesis** | **What I would expect to see** |
| --- | --- | --- |
| H1 | A closer match to the question’s intent improves the likelihood of citation. | More citations of the exact target URL on held-out questions with the same intent. |
| H2 | Specific, visible, self-contained passages improve answer coverage. | More accurate claims supported by the page and fewer omissions. |
| H3 | Linking to original, verifiable case studies gives the site stronger evidence for relevant questions. | More appropriate first-party service or case-study citations with accurate attribution. |
| H4 | Clearer links between a business, offer, sector, and place improve geographic relevance. | More citations to the correct market page, with less confusion between variants. |
| H5 | Effects differ by platform. | Different patterns across ChatGPT Search, AI Mode, and AI Overviews rather than one blended result. |
| H6 | A targeted repair can improve visibility without hurting organic performance or conversion. | Better primary results with no material decline in the predefined guardrails. |

### Intervention and change log

Pick one primary gap and one type of change per page you update. If several repairs are necessary, log them separately. Before publication, save the URL, market, language, template, intent, comparison page if applicable, HTML snapshot, headings, visible copy, internal links, canonical, robots directives, schema, and indexing status. Save diagnostic and validation queries with their baseline results, competing sources, and the exact section and before/after copy. Note the amount changed, reason, version, owner, approval, concurrent changes, and recrawl date. Preserve information that already serves other queries.

### Measure by platform

Repeat the same questions under comparable conditions, with three independent runs where practical. Log date and time, country, language, device, session, platform, model or version if visible, search mode, and result status. Preserve answers and screenshots. Errors and unavailable features are not uncited answers.

| **Platform** | **Record** | **Primary check** |
| --- | --- | --- |
| ChatGPT Search | Confirm web search ran. Save source links and order, mentions, and recommendations. | Was the exact URL cited, and which claim did it support? |
| Google AI Mode | Save the answer, sources, prominence, and any follow-ups. | Was the exact URL cited, and did it appear again in follow-ups? |
| Google AI Overviews | Log whether an Overview appeared; save sources and claims when it did. | Report activation separately from URL citation among displayed Overviews. |

**Primary KPI:** valid answers citing the exact target URL ÷ valid answers on the surface being measured. For AI Overviews, the citation denominator is displayed Overviews, not all attempted searches. Track activation separately.

Secondary metrics include domain citations, mentions, recommendations, source prominence, accuracy, competitor and third-party citation frequency, distinct first-party URLs, and correct-market citation share. Track organic clicks, impressions, CTR, average position, rankings, organic sessions, identifiable AI referrals, leads, and pipeline as secondary results or guardrails, where available.

### Decide and retest

Define the primary KPI, minimum useful effect, observation window, prompts, comparison pages, and guardrails in advance. Compare results before and after by platform, intent, market, and page. If the test includes comparable unchanged pages, use them to account for shifts that happened independently of the update.

**Difference-in-differences** = (treatment after − treatment before) − (control after − control before).

Look for a change that clears the predefined threshold, appears in held-out questions, holds across repeated measurements, and does not materially harm accuracy, editorial quality, indexing, or other guardrails. Without a credible comparison, treat the result as directional. With a small pilot, report counts, rates, denominators, and uncertainty. Classify findings as supported in the pilot, directional, inconclusive, or negative. Do not claim broad causality or expect results to transfer automatically across platforms.

| **Timing** | **Work** |
| --- | --- |
| Weeks 1–2 | Confirm pages, collect the baseline, crawl the site, freeze prompts, and record sources and organic metrics. |
| Week 3 | Compare the pages under review with cited sources, diagnose gaps, and define hypotheses and minimal changes. |
| Week 4 | Test drafts offline, check facts, and review the plan. If supplying candidate URLs for a controlled comparison, keep the source set fixed and vary presentation order reproducibly. Label this an extraction/citation test, not a discovery test. |
| After approval | Publish only approved changes. Confirm availability and recrawl; record the live date. |
| 6–8 weeks after publication | Repeat the panel, measure organic and business guardrails, and compare with unchanged pages where available. Calculate difference-in-differences only when the design supports it. |

Allow roughly 8–12 weeks depending on approvals and recrawl. Log changes to algorithms, templates, campaigns, tracking, or competitors that could invalidate the comparison.

### Preregistration template

- Site, market, language, and business objective:
- Intent, pages in scope, and comparison criteria if applicable:
- Diagnosis and hypothesis by page:
- Diagnostic and held-out queries:
- Platforms, search modes, models, and repetitions:
- Primary KPI, denominator, minimum useful effect, and guardrails:
- Proposed changes, version, and approval:
- Baseline, publication, recrawl, and retest dates:
- Difference-in-differences, limitations, and decision:

## Prioritization, implementation, and retesting

- **P0:** critical access or indexing block, or a serious factual error. **P1:** high-impact issue for a market, template, or conversion. **P2:** coverage or usability improvement. **P3:** experiment.
- Group tickets by implementation and template. Include URLs, evidence, objective, current condition, proposed change, owner, dependencies, effort, and acceptance test. For existing copy, include before and after per URL. For a new page, check intent and existing URLs before drafting.
- Check the implementation after launch and repeat measurements at comparable intervals, such as 2–4 and 6–8 weeks. Keep the comparison, intervention, KPI, minimum effect, and window stable. Flag concurrent changes. Call a result directional when the sample or design limits what you can conclude.

## Reusable prompts

```text
Audit [URL/market/template] using [crawl/export/sources]. Check discovery,
access, indexing, rendering, intent, coverage, context, entities, and facts.
For each issue, return the URL, evidence, impact, priority (P0–P3), grouped
implementation task, and acceptance test. Mark checks without evidence as not tested.
```

```text
Build a panel of [N] natural-language prompts in [locale] for [offer]. Cover
different intents, branded and non-branded wording, geography, and decision
criteria. Distinguish proposed prompts from observed queries. Define platforms,
three independent runs, and the fields for citations, recommendations, and accuracy.
```

```text
Compare [baseline] and [new round] using the same panel and denominators.
List changes in mentions, recommendations, cited URLs, third-party sources,
factual errors, and observable conversions. Separate evidence from hypotheses.
Propose a follow-up test with a KPI, comparison group, and success criterion.
```

```text
Design or review a controlled GEO experiment for [site/market/language] using
existing URLs. Select existing pages, define a comparison where useful, review cited sources, hold
out about one-third of queries, and propose a minimal intervention. Define
separate metrics for ChatGPT Search, AI Mode, and AI Overviews. Document the
baseline, denominator, minimum useful effect, guardrails, retest, and limitations.
Do not implement changes.
```

## Copyable records

**Audit finding:** site, market, template, URL, check, status, evidence, priority, action, owner, acceptance test, retest date.

**AI answer run:** round, prompt ID, text, intent, brand/non-brand, market, platform/mode, repetition, status, mention, recommendation, first-party citation, third-party source, observed URL, verified canonical, claim, accuracy, screenshot.

**Audit deliverables:** executive summary, URL inventory, prioritized backlog, prompt panel, citation log, baseline, and retest plan.
