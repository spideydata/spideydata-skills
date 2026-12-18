# SpideyData Agent Skills

**65 ready-made agent skills for web research, technical SEO, social media, ad campaigns and Google Maps, built for use with [SpideyData](https://kieapi.com).**

Each skill is a self-contained `SKILL.md` that teaches an AI agent a specific workflow: what inputs to collect, which steps to follow, how to check the evidence and what to deliver. Skills that need live data use the [SpideyData MCP server](https://github.com/spideydata/spideydata-mcp) (`https://kieapi.com/mcp`); others work directly on files or text you supply.

Browse every skill with examples on [kieapi.com/skills](https://kieapi.com/skills).

## Install

### With the skills CLI (recommended)

Install all skills, or pick specific ones, with the [skills CLI](https://github.com/vercel-labs/skills) used by [skills.sh](https://skills.sh):

```sh
# List the skills in this repository
npx skills add spideydata/spideydata-skills --list

# Install all skills
npx skills add spideydata/spideydata-skills

# Install one skill
npx skills add spideydata/spideydata-skills --skill spideydata-customer-voice
```

Add `-g` to install globally for your user instead of into the current project.

### Manual install

Copy a skill folder into your agent's skills directory. For project-level installs, the common location is `.agents/skills/<name>/SKILL.md`:

```sh
git clone https://github.com/spideydata/spideydata-skills.git
mkdir -p .agents/skills
cp -R spideydata-skills/skills/spideydata-customer-voice .agents/skills/
```

You can also download a single `SKILL.md` from its folder in this repository or from [kieapi.com/skills](https://kieapi.com/skills). Many skills link to worked CSV examples hosted on kieapi.com, for example https://kieapi.com/skill-packages/spideydata-csv-columns/column-checks.csv.

### Connect SpideyData (for skills that use live data)

Some skills call SpideyData APIs through MCP. Connect your agent to `https://kieapi.com/mcp` (Streamable HTTP) with a Team API key sent as `Authorization: Bearer <YOUR_API_KEY>`. The [`spideydata` setup skill](skills/spideydata/SKILL.md) walks through setup and a free connection check. See the [MCP setup guide](https://kieapi.com/api-docs/mcp) and the [MCP server repository](https://github.com/spideydata/spideydata-mcp).

## Skills

### Setup (1)

Connect an agent to SpideyData and verify the MCP connection.

| Skill | Description | Files | Website |
| --- | --- | --- | --- |
| `spideydata`<br>SpideyData Setup Skill | Connect an agent to SpideyData with a Team key, verify MCP discovery, find a public API operation, or build and troubleshoot a specific SpideyData request. Use for integration questions and one-off API calls. | [SKILL.md](skills/spideydata/SKILL.md) | [kieapi.com/skills/spideydata](https://kieapi.com/skills/spideydata) |

### Web Research (26)

Search, keyword, content and data-file research workflows.

| Skill | Description | Files | Website |
| --- | --- | --- | --- |
| `spideydata-competitor-content`<br>Competitor Content Analysis Skill | Analyze competitor domains with SpideyData's Semrush Top Pages data and turn estimated organic traffic into a source-linked content opportunity table. Use when a user names competing sites and asks which pages or topics merit investigation in a specific market. | [SKILL.md](skills/spideydata-competitor-content/SKILL.md) | [kieapi.com/skills/competitor-content-analysis](https://kieapi.com/skills/competitor-content-analysis) |
| `spideydata-google-trends-research`<br>Google Trends Keyword Research Skill | Use SpideyData and Google Trends related queries to research a seed keyword for a specific market and time window. Compare established related searches with rising interest and turn the evidence into a shortlist of content ideas. | [SKILL.md](skills/spideydata-google-trends-research/SKILL.md) | [kieapi.com/skills/google-trends-keyword-research](https://kieapi.com/skills/google-trends-keyword-research) |
| `spideydata-keyword-clustering`<br>SERP Keyword Clustering Skill | Group a supplied list of keywords by overlap in live Google organic results and decide which queries should share a page. Use for keyword clustering, SERP overlap and keyword-to-page mapping. | [SKILL.md](skills/spideydata-keyword-clustering/SKILL.md) | [kieapi.com/skills/serp-keyword-clustering](https://kieapi.com/skills/serp-keyword-clustering) |
| `spideydata-content-inventory`<br>Website Content Inventory Skill | Build a website content inventory from supplied public URLs. Use before a migration or content audit to produce an evidence-linked CSV of page titles, topics, read status and suggested editorial actions. | [SKILL.md](skills/spideydata-content-inventory/SKILL.md) | [kieapi.com/skills/website-content-inventory](https://kieapi.com/skills/website-content-inventory) |
| `spideydata-content-gaps`<br>Content Gap Analysis Skill | Compare the user's website guides with competitor material to find unanswered reader questions. Use for an evidence-based content gap analysis, a list of edits, or a review CSV separating covered steps from unknowns. | [SKILL.md](skills/spideydata-content-gaps/SKILL.md) | [kieapi.com/skills/content-gap-analysis](https://kieapi.com/skills/content-gap-analysis) |
| `spideydata-cannibalization`<br>Keyword Cannibalization Skill | Review possible keyword cannibalization in Google Search Console exports. Compare matched query and page clicks over two periods, identify changes in the leading URL and rule out different tasks or incomplete rows before discussing consolidation. | [SKILL.md](skills/spideydata-cannibalization/SKILL.md) | [kieapi.com/skills/keyword-cannibalization](https://kieapi.com/skills/keyword-cannibalization) |
| `spideydata-search-intent`<br>Search Intent Analysis Skill | Turn one organic SERP export into a search intent brief. Use for choosing a page format, grounding a short outline in ranked titles and snippets, and preserving mixed or ambiguous search evidence. | [SKILL.md](skills/spideydata-search-intent/SKILL.md) | [kieapi.com/skills/search-intent-analysis](https://kieapi.com/skills/search-intent-analysis) |
| `spideydata-content-decay`<br>Content Decay Analysis Skill | Compare page-level Google Search Console exports over two matched periods. Use for content decay triage when an editor needs a ranked list of click losses, changes in impressions and click-through rates, and checks before refreshing pages. | [SKILL.md](skills/spideydata-content-decay/SKILL.md) | [kieapi.com/skills/content-decay-analysis](https://kieapi.com/skills/content-decay-analysis) |
| `spideydata-title-review`<br>SEO Title Review Skill | Check SEO titles against visible headings, page passages and page-specific queries. Use to propose a supported title edit, keep a precise title or withhold a claim until a page owner supplies evidence. | [SKILL.md](skills/spideydata-title-review/SKILL.md) | [kieapi.com/skills/seo-title-review](https://kieapi.com/skills/seo-title-review) |
| `spideydata-search-performance`<br>Search Console Performance Review Skill | Reconcile a Google Search Console Performance chart with its query export for one reporting window. Use to calculate click-through rates, quantify gaps in visible rows and select a query for further investigation. | [SKILL.md](skills/spideydata-search-performance/SKILL.md) | [kieapi.com/skills/search-console-performance-review](https://kieapi.com/skills/search-console-performance-review) |
| `spideydata-json-export`<br>JSON Export Review Skill | Compare an authorized JSON export with a CSV copy. Use to check long identifiers, missing rows, nulls and absent keys before importing a dataset or investigating a discrepancy. | [SKILL.md](skills/spideydata-json-export/SKILL.md) | [kieapi.com/skills/json-export-review](https://kieapi.com/skills/json-export-review) |
| `spideydata-csv-deduplication`<br>CSV Deduplication Skill | Review duplicate CSV records by a declared key before any merge. Use to distinguish exact repeats, conflicting values, missing keys and unique rows while preserving a trace back to each input record. | [SKILL.md](skills/spideydata-csv-deduplication/SKILL.md) | [kieapi.com/skills/csv-deduplication](https://kieapi.com/skills/csv-deduplication) |
| `spideydata-query-segments`<br>Search Console Query Segmentation Skill | Segment a Search Console query export by two overlapping text rules. Use to measure the intersection, count each query once, reconcile clicks and impressions and provide test cases for the filters. | [SKILL.md](skills/spideydata-query-segments/SKILL.md) | [kieapi.com/skills/search-console-query-segmentation](https://kieapi.com/skills/search-console-query-segmentation) |
| `spideydata-funnel-review`<br>Conversion Funnel Review Skill | Review an ordered conversion funnel for a single cohort of users. Use to compare users lost, step completion and overall conversion, detect incompatible counts and identify the next measurement check. | [SKILL.md](skills/spideydata-funnel-review/SKILL.md) | [kieapi.com/skills/conversion-funnel-review](https://kieapi.com/skills/conversion-funnel-review) |
| `spideydata-bulk-links`<br>Bulk Link Review Skill | Prepare a manual review queue from a list of public links. Use to trace identical links back to their sources, keep separate anchors and hold links outside the approved scope before anyone opens them. | [SKILL.md](skills/spideydata-bulk-links/SKILL.md) | [kieapi.com/skills/bulk-link-review](https://kieapi.com/skills/bulk-link-review) |
| `spideydata-image-alt`<br>Image Alt Audit Skill | Review image alt attributes in pasted HTML against verified page context and editorial notes. Use to distinguish absent text, intentional empty alternatives, unnamed image links and cases that need visual evidence. | [SKILL.md](skills/spideydata-image-alt/SKILL.md) | [kieapi.com/skills/image-alt-audit](https://kieapi.com/skills/image-alt-audit) |
| `spideydata-heading-outline`<br>Heading Outline Review Skill | Review the heading outline in supplied HTML against an editor's intended section hierarchy. Use to separate skipped heading levels from legitimate section returns and headings that do not describe their content. | [SKILL.md](skills/spideydata-heading-outline/SKILL.md) | [kieapi.com/skills/heading-outline-review](https://kieapi.com/skills/heading-outline-review) |
| `spideydata-anchor-text`<br>Anchor Text Review Skill | Review link wording and destinations in supplied HTML using approved destination notes. Use for repeated generic labels, missing link names, image-only links and clear labels pointing to the wrong page. | [SKILL.md](skills/spideydata-anchor-text/SKILL.md) | [kieapi.com/skills/anchor-text-review](https://kieapi.com/skills/anchor-text-review) |
| `spideydata-csv-changes`<br>CSV Change Review Skill | Compare two CSV snapshots of one inventory by exact SKU. Use to identify changed fields, entries found in only one file and ambiguous matches that block a reliable before-and-after comparison. | [SKILL.md](skills/spideydata-csv-changes/SKILL.md) | [kieapi.com/skills/csv-change-review](https://kieapi.com/skills/csv-change-review) |
| `spideydata-csv-join`<br>CSV Join Audit Skill | Audit a proposed many-to-one CSV join between line items and a lookup with order-level charges. Use to detect repeated amounts, unmatched keys and invalid lookup multiplicity even when the joined row count looks right. | [SKILL.md](skills/spideydata-csv-join/SKILL.md) | [kieapi.com/skills/csv-join-audit](https://kieapi.com/skills/csv-join-audit) |
| `spideydata-csv-columns`<br>CSV Column Review Skill | Review CSV columns before a spreadsheet or database import. Use to find missing values, repeated identifiers, numeric-looking codes and leading zeros at risk of conversion, without changing the source records. | [SKILL.md](skills/spideydata-csv-columns/SKILL.md) | [kieapi.com/skills/csv-column-review](https://kieapi.com/skills/csv-column-review) |
| `spideydata-search-position`<br>Search Position Analysis Skill | Compare average Google Search positions for the same queries across two periods. Use impression weights from each period and a second calculation with earlier weights held fixed to explain why the overall average moved. | [SKILL.md](skills/spideydata-search-position/SKILL.md) | [kieapi.com/skills/search-position-analysis](https://kieapi.com/skills/search-position-analysis) |
| `spideydata-csv-json-handoff`<br>CSV to JSON Handoff Skill | Review a CSV to JSON handoff before import. Use to verify that each CSV record becomes one object and that long identifiers, leading zeros, empty strings and significant spaces survive a text-only conversion. | [SKILL.md](skills/spideydata-csv-json-handoff/SKILL.md) | [kieapi.com/skills/csv-json-handoff](https://kieapi.com/skills/csv-json-handoff) |
| `spideydata-markdown-table-review`<br>Markdown Table Review Skill | Review a CSV against a GitHub Flavored Markdown table. Use when a literal pipe, a tag, emphasis marks, extra spaces or a quoted line break might change the way a table reads. | [SKILL.md](skills/spideydata-markdown-table-review/SKILL.md) | [kieapi.com/skills/markdown-table-review](https://kieapi.com/skills/markdown-table-review) |
| `spideydata-query-turnover`<br>Query Turnover Analysis Skill | Explain differences between two Google Search Console query exports. Use when a report needs to separate shared query changes from rows present in one period only and reconcile observed clicks. | [SKILL.md](skills/spideydata-query-turnover/SKILL.md) | [kieapi.com/skills/query-turnover-analysis](https://kieapi.com/skills/query-turnover-analysis) |
| `spideydata-competitor-traffic`<br>Competitor Traffic Analysis Skill | Compare estimated website visits for two to five competitor domains in the same worldwide 28-day reporting window using SpideyData’s Similarweb traffic comparison. Use for traffic benchmarking and domain visit gaps. | [SKILL.md](skills/spideydata-competitor-traffic/SKILL.md) | [kieapi.com/skills/competitor-traffic-analysis](https://kieapi.com/skills/competitor-traffic-analysis) |

### Technical SEO (11)

Audits for indexing, canonicals, hreflang, sitemaps, internal links and migrations.

| Skill | Description | Files | Website |
| --- | --- | --- | --- |
| `spideydata-redirect-map`<br>Website Migration Redirect Map Skill | Draft a website migration redirect map from old and new URL inventories. Use when an editor wants a review CSV with proposed destinations, unchanged addresses, unmatched pages and reasons for every decision. | [SKILL.md](skills/spideydata-redirect-map/SKILL.md) | [kieapi.com/skills/website-migration-redirect-map](https://kieapi.com/skills/website-migration-redirect-map) |
| `spideydata-internal-links`<br>Internal Link Opportunities Skill | Find contextual internal link opportunities for a target page in supplied HTML or Markdown. Use when an editor wants exact source passages, natural anchors and a CSV distinguishing new suggestions from existing links. | [SKILL.md](skills/spideydata-internal-links/SKILL.md) | [kieapi.com/skills/internal-link-opportunities](https://kieapi.com/skills/internal-link-opportunities) |
| `spideydata-canonical-audit`<br>Canonical Tag Audit Skill | Reconcile HTML canonical tags, HTTP Link headers and crawl evidence for a set of pages. Use for a canonical tag audit that identifies conflicting declarations, incomplete destination evidence and checks for the site owner. | [SKILL.md](skills/spideydata-canonical-audit/SKILL.md) | [kieapi.com/skills/canonical-tag-audit](https://kieapi.com/skills/canonical-tag-audit) |
| `spideydata-hreflang-audit`<br>Hreflang Audit Skill | Audit hreflang reciprocity across localized versions of the same page. Use when a team has exports of alternate declarations and needs a CSV of missing return links, self-link checks and unverified pairs. | [SKILL.md](skills/spideydata-hreflang-audit/SKILL.md) | [kieapi.com/skills/hreflang-audit](https://kieapi.com/skills/hreflang-audit) |
| `spideydata-sitemap-audit`<br>Sitemap Quality Audit Skill | Audit sitemap URLs and lastmod dates against authorized HTTP captures and editorial records. Use to check inclusion decisions, redirect candidates and unverified pages before generating a new XML file. | [SKILL.md](skills/spideydata-sitemap-audit/SKILL.md) | [kieapi.com/skills/sitemap-quality-audit](https://kieapi.com/skills/sitemap-quality-audit) |
| `spideydata-indexability`<br>Indexability Review Skill | Review Google Search indexing directives in authorized page captures. Compare head and body meta tags, X-Robots-Tag headers and crawl access. Use to identify conflicts or missing evidence without claiming live index status. | [SKILL.md](skills/spideydata-indexability/SKILL.md) | [kieapi.com/skills/indexability-review](https://kieapi.com/skills/indexability-review) |
| `spideydata-breadcrumbs`<br>Breadcrumb Audit Skill | Audit breadcrumb JSON-LD against a saved visitor navigation trail. Use to find mislabeled destinations, incorrect ordering and missing intermediate URLs while distinguishing a valid omission of the last item URL. | [SKILL.md](skills/spideydata-breadcrumbs/SKILL.md) | [kieapi.com/skills/breadcrumb-audit](https://kieapi.com/skills/breadcrumb-audit) |
| `spideydata-slug-review`<br>Slug Migration Review Skill | Review proposed URL slugs against current paths and an ownership inventory before a migration. Use to find path collisions, occupied addresses, unchanged pages and accidental repetitions before drafting redirects. | [SKILL.md](skills/spideydata-slug-review/SKILL.md) | [kieapi.com/skills/slug-migration-review](https://kieapi.com/skills/slug-migration-review) |
| `spideydata-orphan-pages`<br>Orphan Page Audit Skill | Audit orphan page candidates from a saved page inventory and directed internal links. Use to distinguish zero incoming links from unreachable pages, including isolated cycles that an inbound count misses. | [SKILL.md](skills/spideydata-orphan-pages/SKILL.md) | [kieapi.com/skills/orphan-page-audit](https://kieapi.com/skills/orphan-page-audit) |
| `spideydata-duplicate-metadata`<br>Duplicate Metadata Audit Skill | Review titles and meta descriptions across a CSV page inventory. Use to group repeated values in each field, locate blank cells and prepare evidence requests before rewriting shared templates. | [SKILL.md](skills/spideydata-duplicate-metadata/SKILL.md) | [kieapi.com/skills/duplicate-metadata-audit](https://kieapi.com/skills/duplicate-metadata-audit) |
| `spideydata-migration-depth`<br>Migration Depth Review Skill | Compare two internal link depth exports during a website migration. Use confirmed URL moves to distinguish longer paths from missing inventory rows and unreachable pages. | [SKILL.md](skills/spideydata-migration-depth/SKILL.md) | [kieapi.com/skills/migration-depth-review](https://kieapi.com/skills/migration-depth-review) |

### Social Media (12)

Reddit, YouTube, X/Twitter and WhatsApp workflows.

| Skill | Description | Files | Website |
| --- | --- | --- | --- |
| `spideydata-x-mentions`<br>Twitter Brand Mentions Skill | Find Google-indexed public X posts mentioning a brand or handle and qualify the matches with linked snippet evidence. Use for a one-time Twitter brand mention review. | [SKILL.md](skills/spideydata-x-mentions/SKILL.md) | [kieapi.com/skills/twitter-brand-mentions](https://kieapi.com/skills/twitter-brand-mentions) |
| `spideydata-x-thread`<br>Article to Twitter Thread Skill | Draft a numbered Twitter or X thread from a public article or supplied text. Use for article repurposing, short-form editorial drafts and source-backed social copy. | [SKILL.md](skills/spideydata-x-thread/SKILL.md) | [kieapi.com/skills/article-to-twitter-thread](https://kieapi.com/skills/article-to-twitter-thread) |
| `spideydata-subreddit-finder`<br>Subreddit Finder Skill | Find relevant subreddits for an audience and check the rules of shortlisted communities against a specific intended question or contribution. | [SKILL.md](skills/spideydata-subreddit-finder/SKILL.md) | [kieapi.com/skills/subreddit-finder](https://kieapi.com/skills/subreddit-finder) |
| `spideydata-reddit-recommendations`<br>Reddit Lead Generation Skill | Find public Reddit threads asking for product recommendations or comparing alternatives. Use for a buying-intent review queue with dated evidence and thread links. | [SKILL.md](skills/spideydata-reddit-recommendations/SKILL.md) | [kieapi.com/skills/reddit-lead-generation](https://kieapi.com/skills/reddit-lead-generation) |
| `spideydata-customer-voice`<br>Reddit Market Research Skill | Research a product or category in public Reddit discussions using SpideyData. Produce a source-linked customer voice report covering recurring complaints, customer language, counterexamples and sampling limits. Use when a user wants findings from discussions. | [SKILL.md](skills/spideydata-customer-voice/SKILL.md) | [kieapi.com/skills/reddit-market-research](https://kieapi.com/skills/reddit-market-research) |
| `spideydata-youtube-comment-analysis`<br>YouTube Comment Analysis Skill | Analyze public comments on one YouTube video using SpideyData. Identify recurring viewer questions and points of confusion, cite source comments, and suggest follow-up videos grounded in the sample. | [SKILL.md](skills/spideydata-youtube-comment-analysis/SKILL.md) | [kieapi.com/skills/youtube-comment-analysis](https://kieapi.com/skills/youtube-comment-analysis) |
| `spideydata-whatsapp-handoff`<br>WhatsApp Support Handoff Skill | Prepare an evidence-linked customer support handoff from authorized anonymized WhatsApp chat excerpts. Use at shift change to find open team promises, pending customer replies and confirmed resolutions without sending messages. | [SKILL.md](skills/spideydata-whatsapp-handoff/SKILL.md) | [kieapi.com/skills/whatsapp-support-handoff](https://kieapi.com/skills/whatsapp-support-handoff) |
| `spideydata-youtube-chapters`<br>YouTube Chapter Generator Skill | Generate YouTube chapter titles and timestamps from timed captions and the final video duration. Use for a paste-ready description block and a check of chapter order, boundaries and minimum lengths. | [SKILL.md](skills/spideydata-youtube-chapters/SKILL.md) | [kieapi.com/skills/youtube-chapter-generator](https://kieapi.com/skills/youtube-chapter-generator) |
| `spideydata-subtitle-review`<br>Video Subtitle Review Skill | Review authorized SRT or WebVTT subtitle files against the final video duration. Use for a cue-by-cue playback checklist with measured overlaps, overruns and sound descriptions to verify before delivery. | [SKILL.md](skills/spideydata-subtitle-review/SKILL.md) | [kieapi.com/skills/video-subtitle-review](https://kieapi.com/skills/video-subtitle-review) |
| `spideydata-social-preview`<br>Social Preview Audit Skill | Compare a saved page with its Open Graph tags and an observed share card. Use for evidence-based review of stale dates, conflicting destinations or unexpected images before sharing a link. | [SKILL.md](skills/spideydata-social-preview/SKILL.md) | [kieapi.com/skills/social-preview-audit](https://kieapi.com/skills/social-preview-audit) |
| `spideydata-watch-time`<br>YouTube Watch Time Review Skill | Estimate watch hours and a view-weighted average duration for ordinary YouTube videos from authorized exports. Use to compare contributions, reconcile reported watch time and flag incompatible playback scopes. | [SKILL.md](skills/spideydata-watch-time/SKILL.md) | [kieapi.com/skills/youtube-watch-time-review](https://kieapi.com/skills/youtube-watch-time-review) |
| `spideydata-whatsapp-links`<br>WhatsApp Link Review Skill | Review direct WhatsApp click-to-chat links offline. Use to check international number formatting, the intended recipient, URL-encoded draft text and privacy risks across customer-facing placements. | [SKILL.md](skills/spideydata-whatsapp-links/SKILL.md) | [kieapi.com/skills/whatsapp-link-review](https://kieapi.com/skills/whatsapp-link-review) |

### Ad Campaigns (9)

Campaign tracking, Google Ads, budget and revenue analysis.

| Skill | Description | Files | Website |
| --- | --- | --- | --- |
| `spideydata-utm-audit`<br>UTM Naming Audit Skill | Audit UTM campaign names against an approved campaign register. Use for prelaunch reviews across links when one campaign ID has several names, names overlap across IDs, or ambiguous records need an owner. | [SKILL.md](skills/spideydata-utm-audit/SKILL.md) | [kieapi.com/skills/utm-naming-audit](https://kieapi.com/skills/utm-naming-audit) |
| `spideydata-negative-keywords`<br>Google Ads Negative Keywords Skill | Review a Google Ads Search terms export for narrowly scoped negative keyword candidates. Use before approving exclusions when the owner needs a product relevance check, protected converting terms and the cost of observed clicks. | [SKILL.md](skills/spideydata-negative-keywords/SKILL.md) | [kieapi.com/skills/google-ads-negative-keywords](https://kieapi.com/skills/google-ads-negative-keywords) |
| `spideydata-campaign-review`<br>Campaign Performance Review Skill | Compare an owned ad spend export with Google Analytics 4 purchase revenue and matched variable costs. Use for campaign reviews that require comparable ROAS, contribution after ads and a separate list of attribution or currency mismatches. | [SKILL.md](skills/spideydata-campaign-review/SKILL.md) | [kieapi.com/skills/campaign-performance-review](https://kieapi.com/skills/campaign-performance-review) |
| `spideydata-budget-pacing`<br>Ad Budget Pacing Skill | Reconcile campaign spending against a fixed plan through the last complete reporting day. Use to separate partial spend, calculate pacing variance and work out the remaining daily average without changing a campaign. | [SKILL.md](skills/spideydata-budget-pacing/SKILL.md) | [kieapi.com/skills/ad-budget-pacing](https://kieapi.com/skills/ad-budget-pacing) |
| `spideydata-parameter-audit`<br>Tracking Parameter Audit Skill | Review proposed removal of tracking parameters from public copies of URLs. Use when a link appears in both measured and unmeasured placements or when attribution, signatures or functional fields could be lost. | [SKILL.md](skills/spideydata-parameter-audit/SKILL.md) | [kieapi.com/skills/tracking-parameter-audit](https://kieapi.com/skills/tracking-parameter-audit) |
| `spideydata-repeat-purchase`<br>Repeat Purchase Cohorts Skill | Calculate a 30-day repeat purchase rate from a sanitized order history. Use when a team needs a buyer denominator with a complete observation window and separate treatment of top-ups, renewals and recent first orders. | [SKILL.md](skills/spideydata-repeat-purchase/SKILL.md) | [kieapi.com/skills/repeat-purchase-cohorts](https://kieapi.com/skills/repeat-purchase-cohorts) |
| `spideydata-refund-roas`<br>Refund-Adjusted ROAS Skill | Reconcile settled partial refunds to original transactions before calculating channel ROAS. Use to separate repeated refund exports, unmatched IDs and pending amounts from verified deductions without multiplying gross sales. | [SKILL.md](skills/spideydata-refund-roas/SKILL.md) | [kieapi.com/skills/refund-adjusted-roas](https://kieapi.com/skills/refund-adjusted-roas) |
| `spideydata-conversion-lag`<br>Conversion Lag Review Skill | Review two ad report snapshots by the same interaction week and conversion action. Use to decide whether a recent drop is ready for comparison, measure revisions and flag unexplained decreases without forecasting final conversions. | [SKILL.md](skills/spideydata-conversion-lag/SKILL.md) | [kieapi.com/skills/conversion-lag-review](https://kieapi.com/skills/conversion-lag-review) |
| `spideydata-first-channel`<br>First Purchase Channel Skill | Reconcile first purchase channels and 30-day repeat rates in an anonymized order history. Use when an analyst needs to explain which buyers count after a channel switch, missing attribution or a short observation window. | [SKILL.md](skills/spideydata-first-channel/SKILL.md) | [kieapi.com/skills/repeat-purchase-attribution](https://kieapi.com/skills/repeat-purchase-attribution) |

### Google Maps & Local (6)

Local business leads, contacts, competitors, reviews and schema.

| Skill | Description | Files | Website |
| --- | --- | --- | --- |
| `spideydata-maps-contact-finder`<br>Google Maps Scraper Skill for B2B Contacts | Build a B2B contact CSV from a Google Maps search or an existing business list. Match each branch to its listed phone and website, then verify a general business email or contact form on the company's own site. | [SKILL.md](skills/spideydata-maps-contact-finder/SKILL.md) | [kieapi.com/skills/google-maps-scraper](https://kieapi.com/skills/google-maps-scraper) |
| `spideydata-maps-business-leads`<br>Google Maps Lead Generation Skill | Find local business prospects on Google Maps by category and area, qualify their fit, and export a CRM-ready CSV with available business contact details and listing IDs. | [SKILL.md](skills/spideydata-maps-business-leads/SKILL.md) | [kieapi.com/skills/google-maps-lead-generation](https://kieapi.com/skills/google-maps-lead-generation) |
| `spideydata-review-analysis`<br>Customer Review Analysis Skill | Group authorized, de-identified customer reviews by topic and attach local evidence IDs. Use when a local business needs separate counts for written feedback, star ratings and mixed experiences. | [SKILL.md](skills/spideydata-review-analysis/SKILL.md) | [kieapi.com/skills/customer-review-analysis](https://kieapi.com/skills/customer-review-analysis) |
| `spideydata-maps-links`<br>Google Maps Link Audit Skill | Audit Google Maps search and directions URLs against an approved branch list and the action promised by each link. Use to find wrong locations, unexpected travel modes and buttons that search when they should request directions. | [SKILL.md](skills/spideydata-maps-links/SKILL.md) | [kieapi.com/skills/maps-link-audit](https://kieapi.com/skills/maps-link-audit) |
| `spideydata-local-schema`<br>LocalBusiness Schema Audit Skill | Audit LocalBusiness JSON-LD across branch pages using saved addresses and weekly schedules. Compare each branch separately, preserve split opening intervals and flag copied addresses or omitted closures. | [SKILL.md](skills/spideydata-local-schema/SKILL.md) | [kieapi.com/skills/local-business-schema-audit](https://kieapi.com/skills/local-business-schema-audit) |
| `spideydata-local-competitors`<br>Google Maps Competitor Analysis Skill | Use SpideyData Google Maps search to shortlist and compare businesses for a local service around a specified map center. Use for a local competitor analysis with categories, addresses and supporting listing evidence. | [SKILL.md](skills/spideydata-local-competitors/SKILL.md) | [kieapi.com/skills/local-competitor-analysis](https://kieapi.com/skills/local-competitor-analysis) |

## Related

- [SpideyData website](https://kieapi.com)
- [All skills on kieapi.com](https://kieapi.com/skills)
- [SpideyData MCP server](https://github.com/spideydata/spideydata-mcp) · [MCP setup guide](https://kieapi.com/api-docs/mcp)

## Free Online Tools

SpideyData also offers [free online tools](https://kieapi.com/tools) that run in the browser, with no installation required:

- [LLMs.txt Generator](https://kieapi.com/tools/llms-txt-generator) - build, preview and validate an llms.txt file
- [Free SERP Checker](https://kieapi.com/tools/free-serp-checker) - see the top 10 Google organic results for a keyword, no login
- [Schema Markup Validator](https://kieapi.com/tools/schema-markup-validator) - check JSON-LD or HTML for structured data errors and fixes
- [CSV to JSON Converter](https://kieapi.com/tools/csv-to-json) - convert CSV or TSV to JSON while preserving IDs as text
- [Reddit Scraper](https://kieapi.com/tools/reddit-scraper) - list subreddit posts, export comments to CSV, or search Reddit
- [YouTube Transcript](https://kieapi.com/tools/youtube-transcript) - get a public video's transcript and download it as TXT, SRT or VTT

## License

[MIT](LICENSE) © 2026 SpideyData
