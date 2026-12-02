---
title: How to Diagnose Keyword Cannibalisation in Search Console
slug: keyword-cannibalisation-search-console-diagnostic-guide
description: Investigate multiple URLs for one query in Search Console and choose a proportionate response using evidence.
intro: Several pages appearing for the same search can raise a useful question. This guide helps you inspect the evidence and decide what, if anything, needs to change.
author: Lara
date: 2026-12-03
readTime: 9 min read
tags: SEO, Search Console, Keyword Cannibalisation, Search Intent, Content Strategy, Website Architecture
topics: SEO & Search, Content & Brand
cluster: Search Intent and Decision-Stage Content
relatedPosts: service-page-vs-blog-post-search-intent-guide, search-intent-decision-stage-content-guide, decision-stage-content-gap-analysis
---

## When two URLs appear for one search

You filter a valuable query in Search Console and find both a service page and a guide in the Pages report. Perhaps the guide gets the clicks while the service page barely appears. Is one page taking demand from the other, or are both useful answers to different needs?

This is often called keyword cannibalisation. Seeing multiple URLs is a reason to investigate, not proof of a penalty or lost traffic. Searchers may want different things from the same words, and Google may show different pages across searches or over time. An unnecessary merge can remove a useful route into your site. An unresolved overlap can leave a reader on a page that doesn't help them take the next step.

Use what you find to decide whether to keep the pages, clarify their roles, improve one or consolidate genuinely duplicated content.

## Inspect the query in Search Console

Start with one query and a question about what you expected to see. You'll need access to the relevant Search Console property. Google's [Performance report guide](https://support.google.com/webmasters/answer/17010961) explains the query and page views and how their aggregation differs.

1. Open **Performance**, then **Search results**. Choose a meaningful date range with enough data to interpret. Record the dates and search type, such as Web.
2. Add a **Query** filter and select **Exact query**. Enter the phrase you want to investigate. This examines that query, not every variation of it.
3. Set a country and device if they matter to the decision. For an Australian mobile audience, for example, use Australia and mobile. Record those filters so you can repeat the view.
4. Open the **Pages** tab. Record the URLs, impressions, clicks, click-through rate (CTR) and average position for each. Enable the metrics above the chart if needed. Export the view if you want a durable baseline.
5. Compare equivalent periods using the same filters. Check the trend as well as the totals. A page may appear in a different period or search context without the two URLs being shown together.

If the sample is tiny, widen the date range or remove a device filter and record the change. Review related query variants separately rather than treating an exact query as the whole market. The broader view answers a slightly different question.

## Read the evidence before changing a page

The chart and table don't always count in the same way. Google says the Pages table is aggregated by page, while a chart can use property-level aggregation. A search impression involving more than one page from your property can therefore affect the views differently. Don't add page rows and assume the sum must equal the property total.

Google also explains that [query and URL filters can affect totals](https://support.google.com/webmasters/answer/17011165?hl=en) because of data truncation and the omission of anonymised queries. Filtered results are a useful sample of reported activity, not a complete ledger of every search. Low counts make CTR and average position especially volatile. Average position is an aggregate across impressions, not a fixed rank or proof that one URL displaced another.

Open each page. What job does it do, what evidence does it offer, and what can a reader do next? Inspect current search results in the intended market and device context for clues about the range of jobs Google is serving. A single search is a snapshot, not a controlled study or a measure of demand. Compare the results with your own page purposes and conversion paths. The broader guide to [mapping search intent to buyer decisions](/insights/search-intent-decision-stage-content-guide) can help when those jobs aren't clear.

## A fictional two-page investigation

Imagine a Perth consultancy investigating the exact query “SEO audit for small business”. In the same three-month Search Console view, filtered to Australia, Web and mobile, both its SEO service page and its audit guide have impressions. The guide has more clicks. The service page has a lower click count and too few impressions to make its CTR stable.

The guide helps an owner understand what an audit involves. The service page explains the consultancy's offer, fit and enquiry process. Each has a plausible job, so the team initially keeps both and adds a useful link from the guide to the service page. The team records the baseline and checks whether the guide gives readers a clear next step.

That decision could change. If a closer review showed that both pages offered essentially the same audit explanation and the service page had no distinct offer or audience, consolidation might be worth considering. If the service page lacked important scope or proof, improving it could be the better first move. These are possible decisions, not measured ranking results.

## Choose a proportionate response

**Keep distinct pages and link them** when each serves a recognisable reader job. A guide can answer an early question and lead naturally to a service page for someone ready to assess help. Keep the link relevant to the passage around it.

**Clarify roles** when both pages are useful but their titles, introductions or content make the distinction hard to understand. Tighten the scope and explain how the pages connect. The guide to [choosing the right page for a keyword](/insights/service-page-vs-blog-post-search-intent-guide) helps decide which page type best serves each job.

**Improve the appropriate page** when the preferred destination has a clear purpose but falls short on relevance, useful detail, proof or its next step. Review the page as a whole rather than adding the same phrase repeatedly. If traffic reaches the right page but enquiries remain weak, investigate the [path from organic traffic to qualified leads](/insights/organic-traffic-not-generating-leads-intent-audit) as well.

**Consolidate** when pages substantially duplicate the same purpose and one destination can carry the useful material. Before retiring a URL, check what it contributes and what depends on it. If several overlapping pages are involved, a [content gap analysis](/insights/decision-stage-content-gap-analysis) can help build a wider inventory and prioritise the work.

A canonical signal has a specific role. Google's explanation of [canonicalisation](https://developers.google.com/search/docs/crawling-indexing/canonicalization) describes how it selects a representative URL for duplicate or very similar pages. It doesn't assign a distinct reader job to a page or replace the editorial decision to keep, improve or merge content.

## Make changes safely and monitor

Before editing, save the date range, search type, country and device, along with query-level and URL-level clicks and impressions. Record CTR and average position with their sample sizes. Where measurement is reliable, include relevant landing-page engagement and qualified leads, noting how they're defined and attributed.

Before a permanent move, inventory useful content, internal links, backlinks, conversion paths and other dependencies. Preserve material the destination needs, then redirect the retired URL to the relevant destination and update internal links. Google's [redirect guidance](https://developers.google.com/search/docs/crawling-indexing/301-redirects) recommends a server-side permanent redirect when possible for a permanent move. Check the destination and redirect, then use URL inspection to review indexing.

Revisit comparable periods with the same filters and note seasonality, campaigns, site changes and other events that could affect the result. Search Console data can show what changed in the reported view. It can't by itself prove the edit caused that change. Allow time for the revised pages and redirects to be processed, and keep watching the reader and lead measures that prompted the work.

## Decide what the evidence can support

Record your decision and the reason for it, even if you leave both URLs alone. If the evidence is thin, collect more before making a permanent change. If the roles are clear but the site needs a broader repair, [strategic SEO support](/services/seo) can help connect the diagnostic to the pages and conversion paths that matter.
