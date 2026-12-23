---
name: facebook-post-link-preview-qa
description: Review an organic link post destination, share-preview intent and campaign link labels without altering metadata. For organic Page posts only; not Ads, Reels or publishing.
---

# Link and preview QA

## Inputs and boundaries

Use the user's already-authorized Page export, aggregate report, approved brand facts or supplied creative. If absent, produce a clearly labeled hypothetical or evidence request. Never request credentials, scrape restricted content, assume a connection exists, or infer permission from possession of a post ID. These are draft/read-only instructions; no publish, schedule, edit, delete, boost, DM or comment actions. Do not send data to an additional service without authorization. The AI host processes inputs; optional authorized provider tools may process limited data subject to their own terms. Minimize personal information and obey current provider permissions.

## Workflow

1. Read or inspect only a user-authorized destination or supplied preview. Confirm HTTPS destination, expected brand, language, mobile landing intent and the action it actually supports; do not send identity or secret query parameters.
2. Compare the caption’s offer to the landing page and supplied link preview title, description and image. Distinguish platform-generated previews from what the author can supply; do not promise an override or immediate refresh.
3. Use deliberate UTM labels if requested; preserve existing valid query parameters and remove sensitive identifiers. Keep a link-post registry distinguishing destination, displayed preview, campaign tags and owner.
4. Return a QA table with observed vs expected, critical mismatch, test date, recommended correction and a paste-ready link only if verified. Never mutate site metadata or publish a test post.

## Worked fictional example

Fictional post links to example.com/workshop?utm_source=facebook&utm_medium=organic_social. Preview says “June workshop,” caption says July. Flag the mismatch; ask owner to verify source metadata and provide a refreshed preview before release.

## Deliverable quality

Mark every number as observed, calculated or hypothetical. Keep source scope and retrieval date alongside observations, separate recommendation from evidence, and state what cannot be verified. Never present sample data as real. End with the smallest useful next step, appropriate owner and any blocking approval.

## Official Meta references

- [Meta documentation: feed](https://developers.facebook.com/docs/graph-api/reference/page/feed/)
- [Meta documentation: post](https://developers.facebook.com/docs/graph-api/reference/page-post/)
