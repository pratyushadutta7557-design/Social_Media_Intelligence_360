# LumaTrail — Social Media Intelligence 360
## Project brief

**Portfolio project | Power BI | Fictional global direct-to-consumer outdoor lifestyle brand**

LumaTrail sells apparel and outdoor essentials through its own storefront. Its social team manages Instagram, Facebook, TikTok, YouTube and X, with organic publishing, community growth and sales-focused paid campaigns. Management needs one reporting experience to compare channels, find effective content, understand follower growth and monitor paid media efficiency.

- Reporting history: **1 December 2024 – 30 November 2026** (24 complete months; 730 days).
- Default report selection: 1 December 2025 – 30 November 2026, compared with the previous 12 months.
- Reporting currency: USD. Publication time: UTC.
- Exactly four fact tables, five dimensions, four visible report pages.
- Data is wholly synthetic and harmonized. No real customer identifiers, account credentials, company affiliation, API extraction or attribution proof.
- Intended stakeholders: Head of Social, Content Lead, Community Manager, Paid Media Lead.

## Business questions

1. Which platforms are driving organic visibility, paid delivery and audience growth? Are impressions and followers tracking to planned targets?
2. Which combinations of content format, theme, posting hour and creator type produce the best comparable first-seven-day engagement?
3. Where are followers growing or declining, and what does the latest measured demographic audience look like?
4. Which campaigns deliver purchases and attributed revenue efficiently, and where are budget or ROAS variances concentrated?

## Model and dataset

| Table | Grain | Rows | Role |
|---|---|---:|---|
| FactAccountDaily | Date × social account | 3,650 | Opening/closing followers, follows/unfollows, visits and targets |
| FactContentDaily | Activity date × organic post | 51,254 | Organic impressions, interactions, link clicks and video metrics |
| FactPaidSocialDaily | Date × paid campaign | 8,420 | Spend, budget, ad delivery, funnel, attributed purchases and revenue |
| FactAudienceMonthly | Month-end × social account × age/gender/country | 10,800 | Exclusive follower demographic snapshot |
| DimDate | Date | 730 | Calendar, time intelligence, sorting |
| DimAccount | Social account/platform | 5 | Instagram, Facebook, TikTok, YouTube, X |
| DimContent | Organic post | 2,476 | Format, theme, creator, title and publication metadata |
| DimCampaign | Paid campaign | 130 | Campaign name/type, period and ROAS goal |
| DimAudience | Demographic bucket | 90 | Six country groups × five age groups × three gender groups |

**Total fact rows: 74,124. Total dimension rows: 3,431.**

Data is in nine UTF-8 CSVs. The exhaustive Data_Dictionary.csv contains field definitions and Power BI types; import only the nine tables inside the data/ directory. Data_Validation.json includes independently calculated control totals and validation checks.

### Relationships

All relationships below are active, one-to-many, single direction (dimension filters fact).

| One side | Many side |
|---|---|
| DimDate[DateKey] | FactAccountDaily[DateKey] |
| DimDate[DateKey] | FactContentDaily[DateKey] |
| DimDate[DateKey] | FactPaidSocialDaily[DateKey] |
| DimDate[DateKey] | FactAudienceMonthly[DateKey] |
| DimAccount[AccountKey] | FactAccountDaily[AccountKey] |
| DimAccount[AccountKey] | FactContentDaily[AccountKey] |
| DimAccount[AccountKey] | FactPaidSocialDaily[AccountKey] |
| DimAccount[AccountKey] | FactAudienceMonthly[AccountKey] |
| DimContent[ContentKey] | FactContentDaily[ContentKey] |
| DimCampaign[CampaignKey] | FactPaidSocialDaily[CampaignKey] |
| DimAudience[AudienceKey] | FactAudienceMonthly[AudienceKey] |

Do not join fact tables or connect DimAccount to DimContent/DimCampaign; their redundant account metadata is for traceability only. Do not create an active date relationship to publication dates. DimDate is the activity-date axis. Mark DimDate[Date] as the date table column; disable auto date/time; sort weekday, age band and month labels by their numeric fields. Use a contiguous date range. Hide technical keys, duplicate AccountKey metadata and raw balances from Report view.

Audience fields filter audience visuals only. Content and campaign slicers are local to their own pages. Date and Platform slicers are synchronized. Use explicit measures, not implicit aggregation.

### Important metric rules

- Organic and paid impressions are display events; their sum is not unique reach. Reach/unique viewers and cross-platform deduplication are out of scope.
- Organic engagements = likes + comments + shares + saves. Organic link clicks are separate. Rate = sum of interactions / sum of organic impressions; never average row rates. Saves are modeled only where comparable; zero on other platforms.
- Followers are semi-additive. Opening is first selected date's balance and closing is last selected date's balance; aggregate across accounts only. Net follows are additive over dates. Accounts represent platform follows, not unique individuals.
- Audience is a mutually exclusive month-end distribution. Use the latest available snapshot inside the selection; demographics are descriptive, not a measure of acquisition source. Show the snapshot date. Exclude Other from a country map only; retain it in totals.
- Content metrics are daily increments for the first 21 modeled days after publication, truncated at the reporting cutoff. First-seven-day cohort metrics include only posts published within the contiguous selection with all first seven days present; ongoing posts still contribute to ordinary activity measures.
- Paid purchases and revenue are synthetic attributed outcomes, assumed nonduplicated within the paid fact. They are not audited store sales or multi-touch attribution. Paid ROAS = attributed revenue / media spend, not profitability or ROI.
- Budget and target data are fictional management plans. Target ROAS is weighted by actual spend; positive spend variance is overspend. Organic targets are account/date-level only.
- Video views and completion definitions are harmonized for this synthetic project; actual platforms use different reporting definitions.
- The full history is not a complete calendar-year date table, so use matched contiguous periods inside the dataset. Prior-year measures are meaningful where full comparable dates exist (default 12 months). Avoid prior-year labels on partial/unmatched periods.

## Report architecture: four pages

Canvas 1600 × 900 (16:9). Shared header nav: Overview / Content / Audience / Paid Social. Report design is intentionally distinct from branded platform dashboards. Use native Power BI visuals by default; optional Deneb for a precise custom visual, with native fallback. No separate drill-through or tooltip report pages; use ordinary visual tooltips and a same-page bookmark detail panel.

### Page 1 — Social Overview (portfolio hero)
**Question:** How is overall social performance changing and where is growth coming from?

- KPI strip: Total impressions, organic engagement rate, closing followers, net followers, paid ROAS. Show current and matched PY variance (rate differences in pp, ROAS difference in x).
- Hero chart: monthly organic versus paid impressions stacked columns, total impressions line (same units); target line only for organic series or separate actual/target chart. Tooltip includes monthly total, organic/paid breakdown, ER, and prior-year impressions.
- Platform scorecard matrix: platform, organic impressions, paid impressions, organic ER, closing followers, ROAS, and conditional in-cell bars for impression share. Sort by total impression contribution.
- Organic target trend: monthly actual vs target using clustered columns or line, with attainment and variance.
- Small multiples or compact bars: net followers by platform; show platform color and share.
- Interaction: platform row selection cross-filters account metrics; monthly time selection updates charts and cards. Use a metric field parameter (impressions/engagements/net follows) in trend as optional alternative, without summing snapshots across months.

### Page 2 — Content Intelligence
**Question:** What content works, and when should the team publish?

- KPI strip: Posts published, organic impressions, engagements, organic engagement rate, video completion rate.
- Main visual: post-level scatter, X = first-seven-day impressions, Y = first-seven-day weighted engagement rate; size = first-seven-day engagements; color = format. Display ContentKey in details, PostTitle in tooltip. Include eligible-post filters and reference lines for benchmark comparisons (constant lines or native chart analytics).
- Performance heatmap: publication weekday × UTC hour; color intensity = Engagement Rate 7D, tooltip includes mature post count, impressions, interactions. Sort weekday correctly; show sample-size cue (do not color cells with no mature posts).
- Format/theme matrix or horizontal bars: average 7-day impressions per mature post, 7-day ER and mature post count; highlight differences without implying causation.
- Video analysis: format-level views, completion rate and weighted average watch seconds; only show video formats for this panel.
- Top posts table: PostTitle, platform, publish date, format, first-seven-day impressions, engagement rate, interactions. Top N by engagements 7D; clicking a post cross-highlights scatter/details. For ranking, use ContentKey as category or use native Top N filter.
- Page-local slicers: Content Format, Theme, Creator Type. Use date/platform global slicers. Make cohort vs activity metrics explicit in visual titles.

### Page 3 — Audience & Community
**Question:** Is the follower base expanding, and which audience segments make up the community?

- KPIs: Closing followers, net followers, follower growth rate, new followers, unfollows.
- Growth trajectory: monthly closing followers (line), new vs unfollows (separate small bar visual), never stack follower balances across time. Show actual vs net-follower goal as clustered bar or bullet-style matrix.
- Platform contribution: horizontal net followers bars, platform-level growth rate tooltip, optionally compact waterfall of opening → net additions by account → closing (only if implemented with disconnected category measure).
- Audience age × gender heatmap: counts and shares; latest month-end date clearly labeled; avoid interpreting demographic followers as site visitors.
- Audience country horizontal rank with data bars; optional map only for identified country buckets. Other remains in table.
- Audience mix by platform: 100% stacked age group bars, using latest month-end followers, not summed over dates. For country/age/gender page filter, apply only to audience visuals; account growth KPIs are unaffected.
- Design: separate a top growth area from bottom audience snapshot area with one subtle rule and snapshot date.

### Page 4 — Paid Social & Conversion
**Question:** How efficiently does paid social turn spend into attributed purchases?

- KPIs: Paid spend, attributed revenue, ROAS, CPA, purchases. Show budget utilization and ROAS target comparison directly under relevant figures.
- Main visual: campaign scatter, X = paid spend, Y = ROAS, bubble size = attributed revenue or purchases, color = campaign type. Use CampaignKey as grain, CampaignName tooltip. Account/platform filters apply; target line can use fixed benchmark with actual weighted target shown separately.
- Funnel: paid outbound clicks → landing-page views → add to cart → purchases. Display exact stage totals and transition rates, with purchase/click CVR. Paid impressions shown separately (scale difference).
- Variance analysis: spend vs budget by platform using clustered bars; conditional red for positive spend variance. Revenue vs spend-weighted target by campaign type.
- Campaign matrix: budget, cost, clicks, CPC, purchases, CPA, revenue, ROAS, target ROAS and ROAS variance; use compact conditional data bars, status-color variances and top/bottom sorting.
- Page-local slicers: Campaign Type. No separate campaign drill-through page; use selection on matrix and optionally bookmark detail panel within the page.

## Design system

| Token | Value |
|---|---|
| Canvas | #F4F7FB |
| Card / plot surface | #FFFFFF |
| Primary text | #17243B |
| Secondary text | #52627A |
| Primary accent | #2448A5 |
| Secondary series | #16A39A |
| Warning / over budget | #B45309 |
| Negative variance | #B83B4B |
| Positive variance | #137B62 |
| Border | #DCE4EF |
| Instagram / Facebook / TikTok / YouTube / X | #C13584 / #1877F2 / #0F766E / #E53935 / #475569 |

Typography: Segoe UI (Power BI-safe). Page title 25–29 px; main KPI 30–36 px; labels 13–14 px; chart titles 15–16 px; data labels 11–13 px. Use 24 px outer margin, 12–16 px gutters, 12 px panel padding. Flat surfaces, restrained borders, no decorative graphical clutter. Use exactly four page tabs with active state. Keep platform colors consistent only when platform is the series; use one primary and one contrasting color for organic vs paid.

## Development order

1. Unzip, import nine data/ CSV files with UTF-8 encoding. Apply Data_Dictionary.csv types in Power Query, verify row counts, use decimal fixed currency for paid monetary fields.
2. Configure relationships and sort fields as above. Mark date table. Disable automatic relationships/auto date/time where appropriate.
3. Create KPI measures from KPI_DAX_Catalog.md individually; start with base SUM measures across fact tables, then ratios, snapshots, cohort and prior-year measures.
4. Create a standard 1600 × 900 page theme and sync only Date and Platform slicers. Set default rolling comparison to the explicit dates above.
5. Use Google Stitch prompt for visual concepts. Upload this specification and Mockup_Reference.md; build the final report manually in Power BI using supported visuals and exact measure bindings.
6. Test default date, individual platforms, a month-end-only selection, content filter isolation, paid funnel, target variances and prior-year period completeness. Test snapshot labels and ensure no demographic filters change account totals.
7. Publish portfolio screenshots with synthetic-data disclosure. No real brand performance or official platform data is claimed.

## Advanced implementation options
- Dynamic metric selector through field parameters and conditional formatting.
- Page navigation buttons, mobile layout optional (not an extra report page), reset-filter bookmarks and accessible alt text.
- Optional Deneb scatter/heatmap for visual polish only; provide native scatter and matrix heatmap fallback.
- Optional RLS by account if publishing internally, based on a future user-to-account mapping; not included in this portfolio dataset.
- Optional migration to Fabric Lakehouse/warehouse or SQL staging later; CSV imports are sufficient for this portfolio.

**Deliverable scope:** datasets, semantic-model design, KPI/DAX catalog, reference metrics and UI/UX prompt. A PBIX report is not included; the DAX is provided for implementation in Power BI and has not been executed in a live Power BI model.
