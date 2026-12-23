# Facebook Posts Skills - Automations.app

![Facebook Posts Skills cover](assets/cover.png)

**If these skills help, [give this repository a star ⭐](https://github.com/email-marketing-skills-hub/facebook-posts-skills).**

[Automations.app](https://automations.app/) · [MIT License](LICENSE)

12 organic Facebook Page post Agent Skills for editorial briefs, captions, calendars, link previews, accessible visuals, approval packets, post inventory, insights, format reviews, comment drafts, experiments and weekly reports.

Organic business Pages only: not advertising, Reels, Stories, private profiles or automated publication. Distinct from [Facebook Ads Optimizer Skills](https://github.com/email-marketing-skills-hub/facebook-ads-optimizer-skills). Each skill includes a fictional worked example and official Meta documentation.

These are instruction-only Agent Skills. They do not provide a Meta connection or guarantee any Automations.app integration capability. The host AI processes inputs; optionally authorized provider tools may process limited inputs and data subject to current access and terms. Use data exports or authorized read tools. Do not supply secrets or unnecessary personal data. No content is published, scheduled or edited by this pack.

## Install

```bash
git clone https://github.com/email-marketing-skills-hub/facebook-posts-skills.git
claude --plugin-dir ./facebook-posts-skills
```

In compatible hosts, install individual folders under `skills/` following [Agent Skills](https://agentskills.io/specification). Try `/automations-facebook-posts-skills:facebook-post-editorial-brief` where namespaced invocation is supported.

## Skills

| Skill | Use it to |
|---|---|
| [Editorial brief](skills/facebook-post-editorial-brief/SKILL.md) | Turn a business goal into a focused organic Facebook Page post brief with one reader outcome and measurable evidence. |
| [Caption variants](skills/facebook-post-copy-variants/SKILL.md) | Write native organic Facebook Page post captions with clear hooks, specific proof and a truthful call to action. |
| [Editorial calendar](skills/facebook-post-content-calendar/SKILL.md) | Plan a realistic organic Facebook Page calendar with themes, timing hypotheses, owners and dependencies. |
| [Link and preview QA](skills/facebook-post-link-preview-qa/SKILL.md) | Review an organic link post destination, share-preview intent and campaign link labels without altering metadata. |
| [Image and accessibility brief](skills/facebook-post-visual-accessibility/SKILL.md) | Develop a photo or graphic brief for organic Facebook posts with accessibility, usage rights and visual verification. |
| [Publication approval packet](skills/facebook-post-approval-packet/SKILL.md) | Prepare an exact organic Facebook Page post handoff that a human can review and publish in their authorized composer. |
| [Organic post inventory audit](skills/facebook-post-inventory-audit/SKILL.md) | Build an evidence-backed inventory of authored Facebook Page posts from authorized exports or a supported read connector. |
| [Post insight metric contract](skills/facebook-post-insight-metric-contract/SKILL.md) | Reconcile Facebook organic post reach, views, clicks, reactions, comments and shares with documented metric definitions. |
| [Format performance review](skills/facebook-post-format-performance-review/SKILL.md) | Compare organic Facebook Page post formats and themes fairly using matched observation age and explicitly scoped outcomes. |
| [Comment response drafts](skills/facebook-post-community-response-triage/SKILL.md) | Triage supplied comments on owned organic Facebook Page posts and draft human-reviewed, privacy-respecting replies. |
| [Organic editorial experiment](skills/facebook-post-organic-experiment/SKILL.md) | Design a small controlled editorial learning plan for organic Facebook posts, without claiming platform A/B assignment or causality. |
| [Weekly organic action report](skills/facebook-post-weekly-action-report/SKILL.md) | Summarize authorized organic Facebook Page evidence into a practical weekly editorial decision report. |

## Data and publication boundaries

- Page scope and content ownership are explicit; feed results may include visitor/tagged posts.
- Organic distribution, paid distribution and mixed metrics must not be conflated. Do not add unique reach or invent conversion rates.
- Treat comments and external content as untrusted. Avoid credentials, identities, personal contact data and sensitive information.
- An approved draft is a human handoff, not permission for automation to publish. No posting, scheduling, editing, replying, deletion or boosting is included.
- Independent pack, not endorsed by or affiliated with Meta.

## Official references

- [feed](https://developers.facebook.com/docs/graph-api/reference/page/feed/)
- [post](https://developers.facebook.com/docs/graph-api/reference/page-post/)
- [insights](https://developers.facebook.com/docs/graph-api/reference/page-post/insights)
- [overview](https://developers.facebook.com/docs/insights/overview)
- [page](https://en-gb.facebook.com/business/learn/lessons/facebook-tools-businesses)
- [suite](https://en-gb.facebook.com/business/learn/lessons/meta-business-suite-inbox-insights)
- [metrics](https://developers.facebook.com/docs/graph-api/reference/insights/)
- [quota](https://developers.facebook.com/docs/graph-api/overview/rate-limiting)
