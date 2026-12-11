---
title: Using Bing Webmaster Tools AI Performance Report
slug: bing-webmaster-tools-ai-performance-report-guide
description: Use Bing Webmaster Tools AI Performance to investigate cited pages and grounding queries, build a baseline and prioritise useful content improvements.
intro: Bing Webmaster Tools can show which pages are cited across supported AI experiences and which grounding queries are associated with them. A repeatable review helps you find pages worth investigating and interpret the results.
author: Lara
date: 2026-12-12
readTime: 12 min read
tags: Bing Webmaster Tools, AI Performance, AI Search, Copilot, Citations, Grounding Queries, SEO Measurement
topics: SEO & Search, AI & Automation
cluster: AI Search Visibility
relatedPosts: how-to-measure-ai-search-visibility, google-search-console-generative-ai-report-guide, track-ai-assistant-traffic-ga4-guide
checkedOn: 2026-12-11
refreshTriggers: Bing changes AI Performance metrics or supported surfaces, Bing changes preview feature availability or definitions, Bing changes filtering or export or sampling guidance
---
<!--
Microsoft documentation and announcements checked 11 December 2026. No verified property was available for direct interface inspection. The example is hypothetical and the monthly review is an editorial recommendation. Check the existing AI visibility tools evaluation article separately for potentially stale Google reporting claims. Add reciprocal links in a later backlink pass.
-->

## What the report can tell you

A citation report can show which pages and subjects to investigate when your content appears in AI answers. It can't tell you whether an answer generated a lead or whether your site is visible everywhere people use AI search.

The [Bing AI Performance documentation](https://www.bing.com/webmasters/help/ai-performance-9f8e7d6c) describes aggregated citation activity across Microsoft Copilot, AI-generated summaries in Bing and select partner integrations. The report doesn't provide a separate Copilot-only total. The data is sampled and summarised, so it isn't a complete record of every answer or citation.

Microsoft defines **total citations** as the number of times your content was visibly referenced or shown as a source during the selected period. **Cited pages** counts unique pages cited on a given day. **Average cited pages** is the daily average of those unique pages across the selected range. A page cited on several days can contribute to more than one daily count, so don't read the daily average as the number of distinct pages across the whole period.

These measures describe citation activity. They don't measure clicks, engagement, rankings, authority or leads. A rise can prompt a useful question, but it doesn't establish that an edit caused the change or that more people need your service.

## Set a baseline you can repeat

Start with a verified property in Bing Webmaster Tools and open AI Performance. Choose an available date range and record the context you'll need for your next review. A completed calendar month is a practical starting point for many small teams, although Microsoft doesn't require that review cycle. Allow for the report's processing delay before recording a period.

Record the property, observation date, selected range, total citations, average cited pages and any filters. Note pages and grounding queries related to your services or customers' questions, along with data gaps, site changes and questions for the next review.

Microsoft says data refreshes daily with a short delay, and history is limited to the ranges available in the dashboard. Save your observations and any available exports so you can see what you compared later. Use the same property, measures and comparable periods at each review. If the report or a feature isn't available for your property, record that limitation rather than assuming the business has no citations.

## Investigate cited pages and grounding queries

Begin with a page that matters to the business. Select it in the report to see associated grounding queries, then read the page with those subjects in mind. Does it answer the underlying need clearly? Is its advice current and supported? Is there a useful next step for someone who wants more detail?

You can also start with a grounding query and select it to see associated cited pages. Microsoft's [grounding query and page mapping guidance](https://www.bing.com/webmasters/help/ai-performance-9f8e7d6c) describes a many-to-many relationship. One query can map to several pages and one page can appear under several queries. The phrases are grouped summaries of retrieval activity, not the original questions or prompts people typed.

Filtering works in one direction at a time. Microsoft says exports reflect the active filter, so label each export with the selected page or query and date range. Sampling windows can differ between the page-first and query-first views. If the same pairing produces different counts, don't force the numbers to reconcile or treat the difference as proof of missing data.

For example, imagine an accounting firm sees its guide to business record keeping associated with a grounding query about preparing records for an accountant. In this hypothetical example, the firm could check whether the guide explains which records to gather, how to deal with common gaps and when to seek advice. It could also review whether a relevant service page helps a reader who needs assistance. The query gives the firm a subject to investigate. It doesn't reveal the wording of a person's prompt or why the page was selected.

Sparse or infrequent activity may not surface at all, according to Microsoft. An absent page or query isn't proof of zero citations, a penalty or exclusion. Check over a sensible period and use other evidence before deciding a topic has no value.

## Use preview insights to ask better questions

Microsoft [announced Intents, Topics, Citation Share and Compare as preview capabilities](https://blogs.bing.com/search/2026/6/New-AI-Visibility-Insights-in-Bing-Webmaster-Tools-Intents-Topics-Citation-Share-Compare/). If they're available in your property, use them to guide your review. Availability and labels may change.

Intents classify grounding queries by the kind of need they appear to express. Topics group related queries into broader themes. Both rely on classifiers, and Microsoft cautions that their labels can be imperfect, particularly for ambiguous queries or specialist subjects. Read the underlying phrases before changing your content plan.

Citation Share is the percentage of citations attributed to your site among all citations shown for a specific grounding query. It isn't a share of traffic, a ranking or a quality score, and it doesn't identify the other domains receiving citations. Compare can help you observe changes across periods. Neither feature explains why a change occurred.

Microsoft also introduced [Topics Portfolio as a beta](https://blogs.bing.com/webmaster/2026/10/introducing-topics-portfolio-beta-in-ai-performance/) to group a site's presence into broader themes. If you have access, use it to identify themes to explore, then return to the relevant pages and queries. Treat the beta's opportunity signals as prompts for research, not a forecast of business demand or a guaranteed result.

## Turn the findings into a focused audit

Choose a commercially relevant page or subject and write down what you need to investigate. A frequently cited guide might need an accuracy check. A relevant topic with little visible activity might justify a review of existing coverage, while recognising that the report may not show sparse citations.

Review the page's substance before adjusting its format. Check whether it answers the reader's likely question, distinguishes advice from opinion, supports factual claims and makes its scope clear. Update outdated information and add evidence where it helps the reader make a decision. A new page is useful only when there's a distinct need that existing content doesn't serve.

Then check whether the page can be discovered and indexed. The [Bing Webmaster Guidelines](https://www.bing.com/webmasters/help/bing-webmaster-guidelines-30fba23a) describe the shared crawling and indexing foundation for Bing search and grounding experiences. Review access controls, canonical signals and the page's index status alongside content quality. Eligibility doesn't guarantee indexing or citation.

If you use IndexNow, it can notify participating search engines when URLs are added, updated or deleted. The [IndexNow FAQ](https://www.indexnow.org/faq.html) explains that notification doesn't guarantee crawling or indexing. It doesn't guarantee a citation either.

Assign the action to an owner and set a review date. At the next review, record what changed and look for patterns over comparable periods. Treat any movement as a hypothesis to investigate alongside other changes, rather than proof that the edit worked.

## Connect citation activity to the rest of the picture

The [AI search visibility scorecard](/insights/how-to-measure-ai-search-visibility) can help you decide which other signals matter to your business.

For Google-specific exposure, the [Search Console Generative AI performance report guide](/insights/google-search-console-generative-ai-report-guide) explains a different measure. Its impressions and Bing's citations have different definitions and coverage, so their counts shouldn't be treated as equivalent or added together.

For what happens after an identifiable referral, use the [GA4 AI assistant traffic guide](/insights/track-ai-assistant-traffic-ga4-guide). Google's [default channel group guidance](https://support.google.com/analytics/answer/9756891) describes its AI Assistant channel classification. Sessions and key events measure a separate post-click journey, and attribution may not identify every AI visit. You can't join those sessions to Bing citation counts as a complete funnel or infer a conversion rate from them.

## Choose the next useful action

Pick the cited page most closely connected to a customer question you can answer well. Record its associated queries, check the page for gaps and assign one improvement to an owner. If the report is sparse, begin with a commercially important page and use the same content and indexing checks.

When several pages or technical issues need attention, an [SEO audit](/services/seo) can help prioritise them.
