---
title: Fix a Wrong or Missing Google Search Favicon
slug: fix-wrong-google-search-favicon-guide
description: Diagnose a wrong, old or missing Google Search favicon and give your developer a focused repair and verification brief.
intro: An outdated website icon can linger after a redesign or rebrand. Identify the affected search result, check the homepage and image Google can access, and give the right person a clear next step.
author: Lara
date: 2026-12-17
readTime: 7 min read
tags: Google Search Favicon, Search Appearance, Technical SEO, Brand Identity, Website Maintenance
topics: SEO & Search, Websites & UX
cluster: AI Search Visibility
relatedPosts: fix-wrong-google-site-name-guide, organization-schema-service-business-guide, fix-incorrect-google-knowledge-panel-business-guide
---
<!-- The example is fictional. No live site or Search Console property was inspected. -->

## Identify the icon and record the symptom

After a redesign, you search for your business and see the old symbol beside an organic result. That small image is a favicon. Google's [favicon guidance](https://developers.google.com/search/docs/appearance/favicon-in-search) explains how a site can become eligible to show one, but meeting the requirements doesn't guarantee it will appear.

First make sure you're fixing the right surface. If the text naming the website is wrong, follow the [site-name diagnostic](/insights/fix-wrong-google-site-name-guide). For an image in a Knowledge Panel, use the [Knowledge Panel correction guide](/insights/fix-incorrect-google-knowledge-panel-business-guide). A local Business Profile logo is managed through [Business Profile photo controls](https://support.google.com/business/answer/6103862). Google also describes how [organisation structured data](https://developers.google.com/search/docs/appearance/structured-data/organization) can influence other visual elements, including logos. Its `logo` property has a separate purpose from the homepage favicon link. Our [organisation schema guide](/insights/organization-schema-service-business-guide) covers that wider identity setup.

Give the person investigating enough detail to reproduce the result:

- Save a dated screenshot of the whole result and record the search query and result URL.
- Note the hostname, such as `www.example.com`, the icon you saw and the approved icon you expected.
- Record the device, location, language and sign-in conditions where known. Mark anything you couldn't confirm.
- Name the person who can approve the artwork and the developer or site owner responsible for the repair.

For example, a fictional consultancy called Northbank has rebranded. Its owner sees the old blue mark beside a result for `www.example.com/services`. She saves the result, supplies the approved new mark and asks her developer to inspect the public homepage for `www.example.com`. The homepage is the starting point even though the result points to a service page.

## Find the homepage declaration

Open the public homepage for the affected hostname and follow any redirect to its destination. Ask your developer to inspect the delivered page's `<head>` for a favicon link. A simple declaration can look like this:

```html
<link rel="icon" href="/favicon.ico">
```

The `href` identifies the image. It can be a relative path, as above, or an absolute URL, including a URL on a content delivery network. Open the resolved URL and compare the actual image with the approved artwork. Trace the declaration back to the CMS setting, theme, template or plugin that publishes it, so the next release doesn't undo the fix.

If several declarations point to different files, or the image URL delivers an older asset, either could explain the problem. Check the deployed response and any caches before changing settings. A familiar browser tab icon alone doesn't establish what the public homepage and image URL currently deliver to Google.

## Check the asset and crawler access

Google supports one favicon per hostname. A subdomain can therefore have its own favicon, while pages in subdirectories share the hostname's favicon. Check the homepage for the hostname in the result, including where it redirects.

The [Google Search favicon requirements](https://developers.google.com/search/docs/appearance/favicon-in-search) specify a square image of at least 8 by 8 pixels and recommend one larger than 48 by 48 pixels for appearance across surfaces. Supported formats are BMP, GIF, ICO, PNG, JPEG, PPM and TIFF. Choose artwork that remains recognisable at a small size and keep its URL stable rather than changing it frequently.

The developer should confirm that Googlebot can crawl the homepage and follow its redirects, and that Googlebot-Image can crawl the favicon file. Check `robots.txt` and other access controls at each relevant host, including a CDN if it serves the image. Open the image URL directly and check that it returns the intended image, not a login page, error or unexpected redirect. A successful visit in your own browser is useful evidence, but it doesn't by itself prove crawler access.

## Release and verify the repair

Before publishing, the owner should approve the asset and the developer should record the affected hostname, image URL and source of the homepage declaration. After release, record the release reference and check the public output again. Compare the delivered homepage link and image response with the baseline screenshot and the approved asset. Note any unresolved access or caching checks and who will resolve them.

If the team has Search Console access, the developer can inspect the homepage URL for available crawl and indexing information. Record what the tool shows and when it was checked. This can help investigate access, but it doesn't prove Google has selected the new favicon for a search result.

## Observe Google after the update

Once the public checks pass, an authorised Search Console owner or full user can request indexing of the homepage through URL Inspection. Google's [recrawl guidance](https://developers.google.com/search/docs/crawling-indexing/ask-google-to-recrawl) says crawling can take days to weeks, repeated requests don't make the same URL faster, and a request doesn't guarantee inclusion. Even an eligible favicon isn't guaranteed to display.

If a request was made, record its date. Choose an internal review date and name the person responsible for checking again. At that review, repeat the search as closely as possible under the recorded conditions and save a new screenshot. The review date is your team's deadline for checking again. Google may take longer.

If the old icon remains or no icon appears, revisit the public homepage declaration, image response, redirects and crawler access. Check available crawl evidence and document any uncertainty before making another change. If the deployed asset and access checks pass, allow time for Google to process the update.

Keep the original screenshot, access findings, release reference and open checks together for the follow-up owner. If the issue returns after releases, the publishing template or CMS configuration may need a broader [website design review](/services/website-design). Recurring problems across search identity signals may warrant a wider [SEO review](/services/seo).
