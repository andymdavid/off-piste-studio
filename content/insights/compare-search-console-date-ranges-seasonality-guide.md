---
title: How to Compare Search Console Date Ranges
slug: compare-search-console-date-ranges-seasonality-guide
description: Choose comparable Search Console date ranges, account for seasonality and weekdays, and interpret changes with confidence.
intro: A useful search report starts with a comparison that fits the question. Here's how to choose the dates and understand what they can tell you.
author: Lara
date: 2026-12-21
readTime: 9 min read
tags: Google Search Console, SEO Measurement, Search Performance, Seasonality, Reporting
topics: SEO & Search
cluster: AI Search Visibility / Google Search and AI Overviews
relatedPosts: search-console-page-vs-property-aggregation-guide, search-console-missing-query-data-diagnostic-guide, google-ai-overviews-traffic-drop-diagnostic
---

## Start with the decision your report needs to support

If a report says clicks are down, ask: compared with when? The answer changes what you can reasonably conclude and what you should do next.

For a routine review, you might want to know whether the latest four weeks improved on the previous four. For a seasonal business, the same weeks last year may provide useful context. If you have changed a page, track what happened afterwards and record other changes that could also affect the result.

Choose the comparison before interpreting the numbers. Keep the property, search type and filters consistent, and remember that a comparison describes movement. It doesn't establish what caused it.

## Choose a comparison that fits the question

An equal-length previous period is useful for recent direction. Compare 28 complete days with the preceding 28, for example. Both windows contain four of each weekday, which helps when your audience searches differently on weekdays and weekends. A shorter window can be useful for monitoring a recent change, though a few unusual days can have a large effect.

For a seasonal question, add a year-on-year comparison. A retailer may expect December to differ from November, so a comparison with last December adds context. It still won't control for a promotion moving dates, public holidays, changes in demand, a site migration or changes in search results. The same calendar dates can also fall on different weekdays. Choose whether matching dates or matching weekdays matters more, and note the trade-off.

Calendar months are convenient for business reporting, but they contain different numbers of days and weekday mixes. If the total changes, check whether extra days explain part of the change. A daily average can add context, provided you show the totals and don't mistake the average for a correction for holidays or demand.

## Set up comparable ranges in Search Console

Google's [traffic comparison guidance](https://developers.google.com/search/docs/monitor-debug/debugging-search-traffic-drops) describes the Date filter and its Compare tab. The following workflow uses the Search results Performance report.

1. Select the property you intend to report on and open the Search results Performance report. Check the Search type, such as Web, and identify the latest complete date available for your review.
2. Open the Date filter and select **Compare**. Choose a suitable preset or custom comparison and check both start and end dates. Record the dates as inclusive.
3. Keep the country, device, page and query filters consistent across the comparison. If you need a segment, apply and record it, then repeat for another segment as a separate question.
4. Choose clicks and impressions, and add CTR or average position when they help answer the question. Record the aggregation used for the view and export or save the results alongside your notes.

Google's [filtering and comparison instructions](https://support.google.com/webmasters/answer/17011165?hl=en) explain that query or URL filters can affect totals through truncation and omitted anonymised queries. Check the report's current controls when you work, since interfaces can change.

## Work through a seasonal reporting example

Imagine a fictional business reviewing its autumn campaign. All figures below are illustrative and use the same property, Web search type and filters.

The recent period, Monday 12 to Sunday 25 October 2026, has 1,200 clicks and 24,000 impressions. The previous period, Monday 28 September to Sunday 11 October 2026, has 1,000 clicks and 20,000 impressions. The prior-year period, Monday 13 to Sunday 26 October 2025, has 1,100 clicks and 22,000 impressions.

Each window has 14 days and two of each weekday. Recent clicks increased by 200, or 20%, against the previous period. Impressions increased by 4,000, also 20%. Against the prior-year window, clicks increased by 100, or about 9.1%, and impressions by 2,000, also about 9.1%. Calculate percentage change as the difference divided by the baseline, multiplied by 100. If the baseline is zero, percentage growth is undefined. Report the absolute change instead.

The prior-year window matches weekdays, but its calendar dates are one day later. A holiday or promotion may fall in only one window. The example suggests a rise in reported activity, but it doesn't show whether the campaign caused it. Check campaign timing and demand before deciding what to repeat.

## Read the pattern in context

Daily data can reveal a sudden interruption. Weekly or monthly chart views can make longer trends easier to see. Google's explanation of [weekly and monthly views](https://developers.google.com/search/blog/2025/12/weekly-monthly-views-search-console) notes that they smooth daily fluctuations and help with charts where weekends don't align. They don't make unequal periods or different holidays equivalent.

Search Console's [date and time guidance](https://support.google.com/webmasters/answer/17011259?hl=en) says report dates use Pacific Time except in the 24-hour view, which uses the browser's local time. Recent periods can contain preliminary data, and the first or last weekly or monthly point can be incomplete. Chart weeks run Sunday to Saturday, so the Monday-to-Sunday example above is a valid custom date comparison but doesn't align with those weekly chart buckets. Record the last complete date and revisit preliminary figures before treating them as final.

Zoom out too. Google recommends a [16-month view and similar-period comparisons](https://developers.google.com/search/docs/monitor-debug/debugging-search-traffic-drops) when investigating a change, and suggests Google Trends for context on search interest. Trends can help you explore demand, but it doesn't measure your site's clicks or prove the reason for a change. Add known promotions, holidays, site changes and other relevant events to your notes.

Check Google's [Search Console data anomalies](https://support.google.com/webmasters/answer/6211453) for the report and dates involved. For example, Google records a branded-query classification change from 5 December 2026 that may reduce clicks and impressions when filtering to branded queries. Google says this reporting change doesn't affect Search. It matters to comparisons using that filter across the change, not automatically to every report. The interface and anomaly guidance linked here were checked on 20 December 2026.

## Keep the comparison reproducible

Save the exact inclusive windows, reporting time zone, last complete date, property, search type, filters, metrics and aggregation. Add why you prepared the report, relevant events, your finding, uncertainty and the date of the next review. Another person should be able to recreate the view and understand why those dates were chosen.

Keep the level of aggregation consistent. Our guide to [page and property totals](/insights/search-console-page-vs-property-aggregation-guide) explains why they can differ. Visible query rows may not add up to the report total, so avoid forcing a reconciliation. The guide to [missing query data](/insights/search-console-missing-query-data-diagnostic-guide) explains the limitations. If impressions and CTR move in different directions, investigate the [change in CTR and query mix](/insights/search-console-low-ctr-high-impressions-diagnostic-guide) before deciding a page needs a rewrite.

## Decide what needs a closer look

If the movement is small and the periods are comparable, keep monitoring on the same schedule. If the latest data is preliminary or a holiday distorts the window, collect a complete period and compare again. If a meaningful change persists, narrow the investigation to the pages, queries or segments that matter to the decision.

When the question is whether AI features might be involved, use the separate guide to [diagnosing a traffic drop after AI Overviews](/insights/google-ai-overviews-traffic-drop-diagnostic) after establishing the baseline. For a broader investigation, [SEO measurement support](/services/seo) can help define the scope and decide what evidence to collect next.
