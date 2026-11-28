# KupasMedia

A Malay news platform with a custom editorial CMS and cloud-based content and media infrastructure.

**Developer:** Mohamad Syukri bin Mokhtar · **Status:** live platform, with continuing development.

[Visit KupasMedia](https://kupasmedia.com/)

![Desktop homepage](media/desktop.webp)

## What I built

- Responsive news homepage, category listings, article pages and search.
- Custom staff CMS with owner, editor and journalist roles.
- Editorial approval/revision flows and scheduling APIs for scheduled publishing. The scheduling integration is implemented; live scheduler configuration and database enforcement were not independently revalidated in the portfolio audit.
- Supabase authentication and content/database integration.
- Cloudflare R2 media handling with compatibility for historical Supabase media.
- Public HTML edge/CDN caching, eligibility controls and cache-purge integration.
- Article sanitization, isolated article presentation, canonical URLs and pagination validation.

## Technology

Astro · JavaScript/TypeScript · Tailwind CSS · Supabase Auth/PostgreSQL · Cloudflare Workers · Cloudflare R2 · Tiptap · Wrangler.

## Architecture

~~~mermaid
flowchart LR
  Reader[Public reader] --> Edge[Cloudflare edge and Workers]
  Staff[Authorised editorial staff] --> CMS[Astro custom CMS]
  Edge --> SSR[Astro SSR routes]
  CMS --> Auth[Supabase Auth]
  CMS --> DB[Supabase PostgreSQL]
  SSR --> DB
  CMS --> Media[Cloudflare R2 media]
  Media --> Delivery[Public media delivery]
  Delivery --> Reader
~~~

This diagram intentionally omits account identifiers, deployment configuration and database internals.

## Technical challenges and solutions

| Challenge | Implemented approach |
| --- | --- |
| Keep private editorial responses out of public caches | Anonymous eligibility checks; cookie/authorization/range requests bypass public HTML caching |
| Balance content freshness with edge caching | Configured TTLs and article-change purge integration |
| Introduce R2 while retaining existing content | Explicit R2 media paths alongside legacy Supabase media handling |
| Display rich content more safely | HTML sanitization, isolated article rendering and regression fixtures |
| Prevent invalid listing URLs | Bounded pagination parsing, canonical handling and offline tests |

## Performance-conscious engineering

The local implementation configures five-minute homepage, fifteen-minute listing and five-hour article HTML TTLs. These are cache settings, not measured latency reductions. No traffic, revenue, uptime or percentage speed gain is claimed.

## Verification

During the 28 November 2026 portfolio audit, **19 selected offline tests passed, with zero failures**, covering public SEO, HTML caching and article sanitization. This is scoped regression evidence, not a claim that every project test or production database policy was verified. Desktop and mobile homepage captures returned HTTP 200; additional published article and category captures also returned HTTP 200.

## Screenshots

| Mobile homepage | Published article |
| --- | --- |
| ![Mobile](media/mobile.webp) | ![Article](media/article.webp) |

![Technology category](media/category.webp)

Captures show the actual live site, with optional advertising/analytics hosts blocked during capture. CMS captures below show the authenticated dashboard and a blank unsaved editor, with account identity and dashboard counts redacted. Some dashboard panels visibly remain placeholders; they are not presented as completed analytics systems. The audited local implementation is not asserted to be byte-identical to production.

![Redacted CMS dashboard](media/cms-dashboard.webp)

![Blank unsaved article editor](media/cms-editor.webp)

## Development approach

AI-assisted implementation, debugging and documentation using Codex and Claude Code, with source inspection and regression checks. AI assistance does not replace verification of functionality or release readiness.

## Intellectual property

Copyright © 2026 Mohamad Syukri bin Mokhtar. All rights reserved. The original projects, source code and proprietary assets remain confidential. Showcase documentation, screenshots and demonstration media are provided for demonstration purposes only; no licence to the underlying software or assets is granted. Third-party materials remain subject to their respective owners’ rights.
