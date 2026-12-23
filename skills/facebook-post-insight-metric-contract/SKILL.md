---
name: facebook-post-insight-metric-contract
description: Reconcile Facebook organic post reach, views, clicks, reactions, comments and shares with documented metric definitions. For organic Page posts only; not Ads, Reels or publishing.
---

# Post insight metric contract

## Inputs and boundaries

Use the user's already-authorized Page export, aggregate report, approved brand facts or supplied creative. If absent, produce a clearly labeled hypothetical or evidence request. Never request credentials, scrape restricted content, assume a connection exists, or infer permission from possession of a post ID. These are draft/read-only instructions; no publish, schedule, edit, delete, boost, DM or comment actions. Do not send data to an additional service without authorization. The AI host processes inputs; optional authorized provider tools may process limited data subject to their own terms. Minimize personal information and obey current provider permissions.

## Workflow

1. Record exact metric label/identifier as supplied, source surface, API version if known, date basis, aggregation, distribution scope and availability. Check live documentation for deprecated or missing metrics.
2. Separate reach (people/accounts where documented) from repeated views/impressions; link clicks from all clicks; reaction/comment/share events from unique engaged people. Do not substitute names or mix organic, paid and combined.
3. Use explicit numerator and denominator for locally calculated rates. If organic-only components or denominators are unavailable, classify result as mixed or unavailable. Never sum unique reach across posts to estimate unique audience.
4. Return a metric dictionary, denominator formula, supported comparisons and freshness caveats. Permission errors, absent series and suppressed rows are not zeros.

## Worked fictional example

Fictional organic-only post A has 1000 reach, 30 reactions, 8 comments, 2 shares: 40 recorded interactions / 1000 reach = 4% interaction events per reached account, not unique engagement rate. Another post with 500 reach cannot establish combined unique reach.

## Deliverable quality

Mark every number as observed, calculated or hypothetical. Keep source scope and retrieval date alongside observations, separate recommendation from evidence, and state what cannot be verified. Never present sample data as real. End with the smallest useful next step, appropriate owner and any blocking approval.

## Official Meta references

- [Meta documentation: insights](https://developers.facebook.com/docs/graph-api/reference/page-post/insights)
- [Meta documentation: overview](https://developers.facebook.com/docs/insights/overview)
- [Meta documentation: metrics](https://developers.facebook.com/docs/graph-api/reference/insights/)
