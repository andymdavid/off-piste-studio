---
title: How to Analyse Search Console Data in BigQuery
slug: analyse-search-console-bigquery-export-guide
description: Analyse a Search Console BigQuery export with bounded SQL and turn page and query data into defensible content decisions.
intro: Once Search Console data is flowing into BigQuery, the useful question is what it can help you decide. Here's how to analyse pages and visible queries with care.
author: Lara
date: 2026-12-05
readTime: 10 min read
tags: Google Search Console, BigQuery, Bulk Data Export, SQL, SEO Measurement, Content Strategy
topics: SEO & Search
cluster: AI Search Visibility / Google Search and AI Overviews
relatedPosts: search-console-bigquery-bulk-data-export-setup-guide, google-search-console-generative-ai-report-guide, google-ai-overviews-traffic-drop-diagnostic
---

## Start with a decision and a reliable window

A content team has time to investigate one established page. Which page has enough search visibility to justify a closer look, and what should the team check before changing it? A Search Console BigQuery export can help the team narrow its choice and repeat the analysis later.

This guide assumes the export is already working. If it isn't, start with [setting up Search Console bulk data export](/insights/search-console-bigquery-bulk-data-export-setup-guide). Choose a property, search type, country and device, then use the same scope for each comparison. Select two equally long, complete windows where possible. Record the dates and filters alongside the result so someone else can reproduce it.

Before querying, check delivery for every date and table you need. Google's [table reference](https://support.google.com/webmasters/answer/12917991) explains that `ExportLog` records successful exports by `namespace` and `data_date`, with each performance table normally delivered separately. Failed attempts aren't logged. When you need both tables, check both namespaces. Investigate absent dates and check the actual table partitions too. A missing delivery is unknown data, not zero traffic. Note any later revisions through `epoch_version`. Export dates use Pacific Time, which may differ from your reporting timezone.

## Choose the right table and define your measures

The `searchdata_site_impression` table aggregates by property. The `searchdata_url_impression` table aggregates by URL, making it the starting point for the page question below. Don't add the two tables together or assume their totals are interchangeable. Google's [schema and aggregation definitions](https://support.google.com/webmasters/answer/12917991) describe their different scopes and note that repeated keys can occur, so sum the underlying rows first.

For either table, calculate click-through rate as total clicks divided by total impressions. For URL-level average position, divide the sum of `sum_position` by total impressions and add one. For property-level position, use `sum_top_position` instead. The offset converts Google's zero-based sums to the familiar one-based position. These are impression-weighted measures. Averaging row-level CTRs or positions gives small and large rows equal weight and can mislead. `SAFE_DIVIDE` returns null when the denominator is zero.

## Find pages worth investigating

The following GoogleSQL example lists pages for one complete window. Replace the project and dataset in backticks and the example property, dates and filters with your own. The country is an ISO three-letter code, while the property must match the export's `site_url` value. Confirm the device value in your data. The 100-impression threshold is an illustrative screening choice, not a universal standard. Adjust it to your traffic and decision.

```sql
SELECT
  url,
  SUM(clicks) AS clicks,
  SUM(impressions) AS impressions,
  SAFE_DIVIDE(SUM(clicks), SUM(impressions)) AS ctr,
  SAFE_DIVIDE(SUM(sum_position), SUM(impressions)) + 1 AS avg_position
FROM `your-project.searchconsole.searchdata_url_impression`
WHERE data_date BETWEEN DATE '2026-10-01' AND DATE '2026-10-28'
  AND site_url = 'sc-domain:example.com'
  AND search_type = 'web'
  AND country = 'aus'
  AND device = 'MOBILE'
  AND url IS NOT NULL AND url != ''
GROUP BY url
HAVING SUM(impressions) >= 100
ORDER BY impressions DESC
```

Run the same query for an equally sized earlier window only after confirming coverage for both. Compare the same URL and scope, and keep pages absent from either result distinct from zero. Because the threshold may exclude a page in one period, lower it if needed for a particular investigation. A change in impressions, CTR or position is a prompt to investigate, not an explanation of what caused it.

Before running either example, use a BigQuery dry run to estimate bytes processed and set a maximum bytes billed limit appropriate to your project. The explicit `data_date` range helps restrict partitions, and selecting only needed fields helps control processing. Google's [BigQuery efficiency guidance for Search Console exports](https://developers.google.com/search/blog/2023/06/bigquery-efficiency-tips) covers these choices. These examples follow the documented schema and GoogleSQL syntax, but haven't been executed against a live BigQuery dataset here. Check identifiers, values, permissions and costs in your environment.

## Inspect the visible queries behind a page

Once you've chosen a page, inspect named queries within the same window and scope. Replace the URL with the exact exported value. The query excludes rows marked anonymous, along with null and empty query strings.

```sql
SELECT
  url,
  query,
  SUM(clicks) AS clicks,
  SUM(impressions) AS impressions,
  SAFE_DIVIDE(SUM(clicks), SUM(impressions)) AS ctr,
  SAFE_DIVIDE(SUM(sum_position), SUM(impressions)) + 1 AS avg_position
FROM `your-project.searchconsole.searchdata_url_impression`
WHERE data_date BETWEEN DATE '2026-10-01' AND DATE '2026-10-28'
  AND site_url = 'sc-domain:example.com'
  AND search_type = 'web'
  AND country = 'aus'
  AND device = 'MOBILE'
  AND url = 'https://example.com/example-page'
  AND is_anonymized_query = FALSE
  AND query IS NOT NULL AND query != ''
GROUP BY url, query
ORDER BY impressions DESC
```

Treat the output as a partial view of named searches, not a complete list of what people asked. Google's [export overview](https://support.google.com/webmasters/answer/12918484) describes anonymised queries as excluded, while its table reference describes an anonymisation flag and uses both null and empty-string language for the query field. Inspect the fields in your own export before interpreting any difference between page totals and named-query totals. Don't label that difference as a measured anonymous remainder or try to reconstruct protected text. Search Console's [performance report guidance](https://support.google.com/webmasters/answer/7576553) also explains why aggregation and filters can affect comparisons.

## Turn the results into a content decision

Imagine a fictional guide with 2,000 impressions and 100 clicks in one complete 28-day window, followed by 2,000 impressions and 80 clicks in the next. Its CTR moved from 5% to 4%. The team had agreed to investigate a page with at least 1,000 impressions and a decline of one percentage point or more. This page qualifies, but the figures alone don't establish a cause.

The named-query output shows repeated questions about choosing a supplier. The editor reads the guide and finds that its supplier section is brief. That gives the editor a hypothesis to investigate, though it doesn't prove reader intent. The editor also checks whether the query mix, average position, search results and page title changed, and whether a technical issue or seasonal shift could explain the movement. If those checks support the hypothesis, the editor can expand the supplier guidance, record the change and review a comparable complete 28-day window after it has had time to settle. If the evidence is mixed, the team can investigate further before editing.

Write down the owner, hypothesis, chosen action, review date and limitations. Query and position figures are descriptive, and the visible queries don't represent every search. If several pages appear relevant to the same terms, a separate [keyword cannibalisation diagnosis](/insights/keyword-cannibalisation-search-console-diagnostic-guide) can help determine whether consolidation is warranted.

## Check the limits before sharing the result

Bulk export starts collecting prospectively. It doesn't recreate history before setup, and delays, missed deliveries or retention settings can leave gaps. Document coverage and filters, including the Pacific Time dates, when sharing a chart or recommendation. If a change needs broader investigation, use the [Google traffic drop diagnostic](/insights/google-ai-overviews-traffic-drop-diagnostic) to examine alternative explanations.

Ordinary export query wording doesn't identify AI Overview exposure, citations or the cause of a traffic change. Google's separate [generative AI performance report documentation](https://support.google.com/webmasters/answer/16984139) describes its Search-specific measures and availability. Our [guide to that report](/insights/google-search-console-generative-ai-report-guide) explains how to use it, while [measuring AI search visibility](/insights/how-to-measure-ai-search-visibility) puts it in a broader framework.

Document the query so the team can revisit the result. Our [SEO services](/services/seo) can help connect that measurement to a content strategy.
