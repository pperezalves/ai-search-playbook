# AI Search & SEO Playbook

This is the framework I use to audit how a website shows up in AI search. I start with a real question and the page that should answer it. Then I check whether that page is available to search, whether its content supports an answer, and which sources the platform actually cites.

## The audit

| Area | What I check | What I record |
| --- | --- | --- |
| Access and indexing | Status code, robots directives, canonical URL, internal links, and whether the key copy is in the rendered HTML. Check indexing where the platform provides that evidence. | URL tested, observed issue, and where to verify the fix. |
| Entity consistency | Compare names, locations, and offering details in page copy, structured data, business listings, and booking platforms where relevant. | The conflicting fact, each source URL, and the source of truth to confirm. |
| Passage retrieval | Read the relevant passage on its own. Does it identify the business or product and answer the question without relying on another tab, section, or booking step? | Exact passage, what is missing, and the smallest edit that would make it useful. |
| Grounding and citations | Check whether cited pages actually support the claims in the answer. Record mentions separately from links to the brand’s own site and links to other sources. | Claim, cited URL, supporting text, or an explicit note that the claim is unsupported. |

## Run a baseline and retest

1. Pick a small set of questions by intent: discovery, comparison, and booking or purchase. Record the market, language, platform, and date.
2. Save the answers and cited URLs. For each question, log whether the brand was mentioned, whether its site was cited, and which page carried the answer.
3. Act on verified gaps first. Fix an access problem, reconcile a conflicting fact, or improve the passage that should answer the question. Keep each recommendation tied to evidence.
4. After updates go live, rerun the same questions under comparable conditions. Compare brand mentions, first-party citations, and the URLs cited. Treat one changed answer as an observation, not proof of impact.

## Example

**Question:** Can non-guests book dinner at this restaurant?

**Finding:** The restaurant page has a booking button but does not say who can use it. The property FAQ says non-guests can book, while an older guide says the restaurant is for guests only.

**Recommendation:** Confirm the current policy, put it beside the booking button, and correct the conflicting guide. Retest whether the answer states the policy accurately and links to the restaurant page.

## What this can and can’t tell you

A crawl or indexing check can confirm a technical issue. A citation can show which source the platform surfaced for a specific answer. Neither reveals the full set of passages retrieved or explains why an uncited page was left out. Structured data and clear copy help describe what’s on a page; they don’t guarantee a citation.

For a small, reproducible experiment on passage retrieval, see the [AI Search Readiness Framework](https://github.com/pperezalves/ai-search-readiness). Its BM25 results illustrate a retrieval step; they aren’t a simulation of any commercial AI search platform.
