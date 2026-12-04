---
title: How to Set Up Search Console Bulk Data Export
slug: search-console-bigquery-bulk-data-export-setup-guide
description: Set up, verify and govern a Search Console bulk export to BigQuery, with practical guidance on access, data quality and costs.
intro: A Search Console export can give your team a durable dataset for deeper analysis. Here’s how to decide whether it’s useful, set it up and keep it reliable.
author: Lara
date: 2026-12-04
readTime: 10 min read
tags: Google Search Console, BigQuery, Bulk Data Export, SEO Measurement, Google Search, Reporting
topics: SEO & Search
cluster: AI Search Visibility / Google Search and AI Overviews
relatedPosts: google-search-console-generative-ai-report-guide, google-ai-overviews-traffic-drop-diagnostic, how-to-measure-ai-search-visibility
---

## Decide what the export needs to solve

A reporting question often arrives after the person who used to download the data has left. The team wants to compare pages over a longer period, combine Search Console data with other information, or reproduce a monthly analysis. No one is quite sure where the old files are or which filters were used.

Search Console bulk data export can give that team an ongoing, queryable dataset in BigQuery. Once it's flowing, our guide to [analysing Search Console data in BigQuery](/insights/analyse-search-console-bigquery-export-guide) shows how to investigate pages and visible queries. It's useful when someone will maintain the Cloud project and turn the data into decisions. If an occasional report download or Search Console API extraction already answers the question, adding a database and its administration may be unnecessary.

Before setting anything up, agree what you want to measure and who will use it. The export is prospective. Google says the first delivery contains data for the day of export, so arrange any earlier history separately through [Search Console reports or the API](https://support.google.com/webmasters/answer/12917675). Check the limits of those options before promising a complete historical backfill.

## Agree ownership, access and cost

You'll need a Search Console property owner to start the export, a Cloud administrator to configure the destination and permissions, and a reporting owner to check delivery and use the data. Record who covers each role when someone is away. Decide who can query the dataset and review access as responsibilities change.

Choose a billed Google Cloud project and a dataset location that satisfies your organisation's policies. Location matters because it's difficult to change after exporting begins. Agree how long the data should be retained, who reviews the bill and how often the export will be checked. Set budget alerts and give someone responsibility for responding to them.

Google's [BigQuery pricing guidance](https://cloud.google.com/bigquery/pricing) separates storage and query compute charges and describes free usage allowances. Rates and terms depend on the location and pricing model. Check the current figures for your project and expected workload with your Cloud administrator rather than assuming the export will be free. Budget alerts help people notice spending, but should not be treated as an automatic spending cap.

## Create the destination and start the export

The property owner and Cloud administrator can work through [Google's bulk export setup instructions](https://support.google.com/webmasters/answer/12917675) together. Record the chosen identifiers so the two sides match.

1. In Google Cloud Console, select the billed project and enable both the BigQuery API and BigQuery Storage API.
2. Create a BigQuery dataset. The recommended ID is `searchconsole`. A customised ID must start with `searchconsole_`, for example `searchconsole_secondary`. Choose and record its location.
3. Grant `search-console-data-export@system.gserviceaccount.com` the BigQuery Job User role at project level. Grant the same service account BigQuery Data Editor at project or dataset level, in line with your access policy.
4. In the relevant Search Console property, open Settings and then Bulk data export. Enter the Cloud project ID, rather than its project number, and the exact dataset ID and location you created.
5. Continue to confirm the settings. Resolve any reported access or configuration errors, then record the setup date and the person responsible for checking delivery.

A successful configuration is a useful first check. You'll still need to check that both tables continue to receive data. Google says the first export can take up to 48 hours after successful configuration.

## Verify the first delivery and read the tables

After the first delivery, inspect both `searchdata_site_impression` and `searchdata_url_impression` in the chosen dataset. Check `ExportLog` for successful entries for each table and expected `data_date`. The tables are exported separately and may arrive at different times, so allow for normal timing before treating a recent gap as a failure. Compare a settled date range with the relevant Search Console report as a sense check, keeping filters and aggregation consistent.

The [table reference](https://support.google.com/webmasters/answer/12917991) explains the distinction. The site table aggregates by property and the URL table by URL. A property impression and a sum of page impressions need not match because they're aggregated differently. Choose the table for the question instead of adding their totals together.

Dates in `data_date` use Pacific Time. Document that when joining to analytics or business data reported in Perth or another timezone. Rows can have repeated keys because Search Console accumulates data incrementally, so aggregate the metrics for the dimensions and dates you need rather than assuming each row is unique.

The export also protects searchers' privacy. Query text is unavailable for anonymised queries, even though associated metrics can be represented in the data. That means an analysis of named queries won't necessarily explain the entire total. Google's schema also identifies anonymised Discover rows, where some dimensions can be missing. Keep these limitations beside any report that uses the data.

## Keep the dataset useful and controlled

Make delivery checks part of an owner's routine. Search Console shows the status of the latest export attempt, while `ExportLog` records successful exports for each table and date. It doesn't record failed attempts. Review the current status and look for gaps in the log, allowing for the separate table schedules. Google's [monitoring guidance](https://support.google.com/webmasters/answer/12919198) says to fix non-transient errors promptly. Search Console retries a missed date for about a week, then stops trying to recover that date. After about a month of failed attempts it stops the export entirely.

If a gap appears, check the Search Console error, billing, enabled APIs and service-account access with the Cloud administrator. Confirm that the expected dataset still exists and that its location and permissions haven't changed. Check the log again after the fix and document any dates that were not recovered. A successful configuration test can't establish that every later date arrived.

Set a retention period that fits the reporting need and policy. Once the tables exist, Google advises setting partition expiration to at least 14 days. Avoid changing the exported table schema, which can cause delivery to fail. Google's [table guidance](https://support.google.com/webmasters/answer/12917991) notes that data otherwise persists by default, subject to project or organisation defaults. Expiring an entire table can delete all of its data, so review the setting carefully.

For analysis, filter queries on `data_date` to limit the partitions scanned and select only the columns needed. Google's [BigQuery efficiency tips for Search Console exports](https://developers.google.com/search/blog/2023/06/bigquery-efficiency-tips) explain how partition filters help control processing. Review query costs and access regularly, especially before putting a dashboard on an automatic refresh schedule.

## Use the evidence for the right question

A dependable export makes it easier to investigate changes in page and query performance over time. It doesn't explain the cause on its own. If clicks fall, combine the export with the checks in our [Google traffic drop diagnostic](/insights/google-ai-overviews-traffic-drop-diagnostic) before attributing the change to an AI Overview or another single event.

The standard bulk export covers Search performance rather than identifying AI Overview citations or isolated AI queries. Google's separate [generative AI performance report](https://support.google.com/webmasters/answer/16984139) currently reports clicks, impressions and CTR for supported Google Search AI experiences and provides its own chart and table export. Our [guide to that report](/insights/google-search-console-generative-ai-report-guide) covers its operating context. Google's documentation and report features can change, so check the current report before setting a recurring metric.

To check whether a page is cited in a particular result, use a separate [manual citation tracking process](/insights/how-to-track-google-ai-overview-citations-manually). Put that alongside the broader [AI search visibility measurement framework](/insights/how-to-measure-ai-search-visibility), with each source's limits clearly recorded.

If the dataset is arriving but nobody owns the interpretation, start by choosing one recurring question, a named reviewer and the next decision the answer should inform. Our [SEO support](/services/seo) can help a team establish that reporting routine and investigate what the changes mean for its pages.
