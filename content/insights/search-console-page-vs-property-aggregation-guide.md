---
title: Why Search Console Page and Property Totals Differ
slug: search-console-page-vs-property-aggregation-guide
description: Understand why Search Console page and property totals differ and check the scope of your search performance report.
intro: A page table and a property chart can count the same search appearance differently. Here's how to check the scope before drawing a conclusion.
author: Lara
date: 2026-12-09
readTime: 9 min read
tags: Google Search Console, SEO Measurement, Search Performance, Reporting, BigQuery
topics: SEO & Search
cluster: AI Search Visibility / Google Search and AI Overviews
relatedPosts: search-console-missing-query-data-diagnostic-guide, analyse-search-console-bigquery-export-guide, google-ai-overviews-traffic-drop-diagnostic
---

## Start with the reporting decision

You're preparing a search performance report for a meeting. The Search Console chart shows a different impression total from the sum of the Pages table. Which number should you present?

First establish what each number counts. Page and property aggregation can produce different totals, and the gap alone doesn't establish that traffic was lost or reveal its cause. This guide covers the standard Search results Performance report. Other reports can have their own rules.

## Understand what each aggregation counts

A Search Console property is the site or URL prefix you've verified. In Google's [explanation of property and page aggregation](https://support.google.com/webmasters/answer/17011364?hl=en-AU), results for the same query pointing to the same property are counted together at property level. Page aggregation counts unique URLs separately.

Imagine one fictional search results page with two different eligible URLs from the same property. Assume both results meet Google's impression requirements and are attributed to those two distinct URLs. For this one search appearance, property aggregation records one impression for the property. Page aggregation records one impression for each URL, giving two page impressions. The page total is larger because it counts each URL separately.

This is a simplified example, not a prediction for every search result. Google's [definitions of impressions, clicks and position](https://support.google.com/webmasters/answer/7042828?hl=en) explain that impression eligibility depends on the result type. Some links need to be scrolled or expanded into view. Attribution is generally to a canonical URL.

Clicks have their own rules. Google gives the example of someone clicking one result, returning to Search, then clicking a different URL from the same property. That’s one click at property level and one for each URL at page level. It doesn't follow that every page-level click total will exceed the property total.

Position depends on the counting unit too. Property aggregation uses the property's topmost result for an appearance. Page aggregation uses the topmost position of the particular page. CTR is clicks divided by impressions within the chosen scope. Changing the counting unit can change both CTR and average position, even for the same underlying search activity.

## Recreate the comparison with matching scope

Record the settings and values for both views. Save or export the report if someone else needs to check it.

1. **Fix the property and period.** Select the same verified property and a fixed range of complete days. Preliminary data can change, so note whether it’s included.
2. **Match the report and search type.** Use the Search results report in both views and the same search type, such as Web. Record country, device, search appearance, query and page filters.
3. **Choose one metric.** Compare impressions with impressions first. Record the chart total and the visible Pages rows, including whether the rows are complete. Repeat separately for clicks if needed.
4. **Record grouping and aggregation.** With no page filter, select Pages and compare its page-grouped table with the chart. Google's [page dimension guidance](https://support.google.com/webmasters/answer/17011259?hl=en) says the Pages table is aggregated by page while the graph is aggregated by property. Their totals need not match.
5. **Add a page filter deliberately.** Choose a specific URL or a meaningful path, record the filter and compare the new chart and table with the unfiltered view. The filtered view covers a different set of pages. Google's [discrepancy guidance](https://support.google.com/webmasters/answer/17010575) also says a page or Search appearance filter changes how chart and table data are aggregated and can cause chart clicks and impressions to rise or, rarely, fall. Treat the filtered result as a new scope rather than a like-for-like property total.

Remove the filter to return to the original view. Change one setting at a time and write down what moved. Even with the settings documented, a sum of page rows isn't required to equal a property total.

## Investigate the remaining gap

Look at the URLs receiving credit. Google says most performance data is assigned to the [canonical URL](https://support.google.com/webmasters/answer/17011259?hl=en), including when a user clicks a duplicate URL. If a page seems absent, inspect its canonical in Search Console and check whether the report credits another URL before treating it as missing performance.

Check whether your sum includes every available row. Google notes that the report table has a row limit, so a chart can include data omitted from the visible table. A page or query filter can also produce totals that don't add back to the unfiltered view because of truncation and omitted data. Check these separately from the counting unit.

For a query-table comparison, privacy matters too. Anonymised queries can be included in chart totals while omitted from query rows, and query filters exclude them. They aren't a blanket explanation for a page-table gap. Our guide to [missing Search Console query data](/insights/search-console-missing-query-data-diagnostic-guide) walks through that investigation.

Keep a comparison with Google Analytics separate. Search Console measures activity in Google Search, while Analytics measures activity on the site. Google's [guide to comparing the two tools](https://developers.google.com/search/docs/monitor-debug/google-analytics-search-console) explains why Search Console clicks and Analytics sessions are different measures. URL attribution and configuration can differ as well.

## Choose the right number for the decision

For a question about overall performance of the verified property, use a property-level measure with its date range, search type and filters stated. For a question about which page to investigate, use the relevant page-level row and describe its URL and scope. If page impressions sum above the property figure, explain that multiple eligible pages from the same property can be counted separately for an appearance.

Don't take a simple average of page CTRs or average positions to describe a group of pages. For a consistent, complete page-level dataset, calculate combined CTR from total clicks divided by total impressions, and weight page positions by their relevant impressions. Label the result as page-level. Those calculations don't recreate property-level CTR or position because property aggregation counts appearances and top positions differently. Missing rows or incompatible filters can make even a page-level roll-up incomplete.

When presenting the report, explain what each number is for. For example, show property impressions to describe the property's visibility, then show individual page impressions to guide page work. Explain any unresolved gap as an open measurement question, with the checks already made.

## Take the analysis further

For larger investigations, Google's [bulk export table reference](https://support.google.com/webmasters/answer/12917991) distinguishes the property-aggregated `searchdata_site_impression` table from the URL-aggregated `searchdata_url_impression` table. Exports can contain repeated keys that need aggregation, and the export log records successful deliveries for each table. Our guide to [analysing Search Console data in BigQuery](/insights/analyse-search-console-bigquery-export-guide) covers practical analysis and delivery checks.

If a decline remains after you've compared equivalent scopes and complete periods, use the [Google traffic drop diagnostic](/insights/google-ai-overviews-traffic-drop-diagnostic) to investigate it. For help defining a reporting baseline and deciding which numbers support your next content decision, explore our [SEO services](/services/seo).
