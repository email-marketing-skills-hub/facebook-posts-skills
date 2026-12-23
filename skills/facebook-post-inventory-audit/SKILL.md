---
name: facebook-post-inventory-audit
description: Build an evidence-backed inventory of authored Facebook Page posts from authorized exports or a supported read connector. For organic Page posts only; not Ads, Reels or publishing.
---

# Organic post inventory audit

## Inputs and boundaries

Use the user's already-authorized Page export, aggregate report, approved brand facts or supplied creative. If absent, produce a clearly labeled hypothetical or evidence request. Never request credentials, scrape restricted content, assume a connection exists, or infer permission from possession of a post ID. These are draft/read-only instructions; no publish, schedule, edit, delete, boost, DM or comment actions. Do not send data to an additional service without authorization. The AI host processes inputs; optional authorized provider tools may process limited data subject to their own terms. Minimize personal information and obey current provider permissions.

## Workflow

1. Capture Page scope, requested publication window and source timezone; distinguish publication time from scheduled time and retrieval time.
2. Apply authored-by-Page and published-state criteria; a Page feed can include visitor or tagged content. Exclude Reels, ads and posts without proven format/ownership from organic analysis or tag as unknown.
3. Use stable post identity where supplied and deduplicate exact IDs, not captions. Record source/cursor and pagination completeness; a partial page of results cannot establish total volume.
4. Output inventory with post ID alias, local date, format, topic, CTA, organic/paid status if known, evidence and missing data. Treat deleted/expired/inaccessible posts as unresolved, not zero publication.

## Worked fictional example

Fictional export has 26 rows: 20 distinct Page-authored published photo/text/link posts, 2 duplicate IDs, 2 visitor posts, 1 scheduled item and 1 unknown format. Eligible=20, report exclusions and whether the export was complete.

## Deliverable quality

Mark every number as observed, calculated or hypothetical. Keep source scope and retrieval date alongside observations, separate recommendation from evidence, and state what cannot be verified. Never present sample data as real. End with the smallest useful next step, appropriate owner and any blocking approval.

## Official Meta references

- [Meta documentation: feed](https://developers.facebook.com/docs/graph-api/reference/page/feed/)
- [Meta documentation: post](https://developers.facebook.com/docs/graph-api/reference/page-post/)
- [Meta documentation: overview](https://developers.facebook.com/docs/insights/overview)
