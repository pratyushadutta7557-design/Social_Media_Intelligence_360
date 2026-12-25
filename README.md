<div align="center">

# 📱 Social Media Intelligence 360

**A multi-platform social analytics dashboard built in Power BI**

`4 report pages` · `5 dimensions + 4 fact tables` · `Star-schema data model`

</div>

---

## 🎯 Business Problem

Social media teams today manage 5+ platforms simultaneously — organic publishing, paid advertising, community growth, and content strategy — but most reporting tools only handle one channel at a time. The result:

- **Siloed data** across Instagram, Facebook, TikTok, YouTube, and X with no unified view of cross-platform performance.
- **Content effectiveness guesswork** — teams publish based on intuition, not evidence about which formats, themes, and posting times actually drive engagement.
- **Paid media blind spots** — campaign spend and ROAS are tracked in platform-specific tools, but cross-campaign budget optimization and efficiency comparisons are manual and error-prone.
- **Audency insight lag** — demographic follower trends emerge slowly through quarterly reports, not real-time enough to inform content and targeting decisions.

### How This Solution Solves It

**Social Media Intelligence 360** brings all social data into one coherent view, enabling decision-makers to answer four core questions without switching tools:

1. **Which platforms are driving visibility and growth?** Side-by-side organic vs. paid impressions, engagement rates, and follower trajectories — all benchmarked against plan.
2. **What content actually works?** Post-level analysis across format, theme, creator type, and publish time to isolate high-performing patterns.
3. **Who is the audience?** Demographic snapshots by age, gender, and geography — surfaced fast enough to inform targeting and content.
4. **Where is paid budget best deployed?** ROAS, CPA, funnel drop-off, and budget variance by campaign type, all in one matrix.

---

## 📁 Project Structure

```
Social_Media_Intelligence_360/
│
├── PBIP/
│   ├── SM 360.pbip                    # ← PBIP project manifest (open this in Power BI Desktop)
│   ├── SM 360.Report/                 #   report layout, visuals, themes, bookmarks
│   └── SM 360.SemanticModel/          #   data model, DAX measures, relationships
│
├── data/
│   ├── DimAccount.csv                 #   social accounts / platforms
│   ├── DimAudience.csv                #   demographic buckets (country × age × gender)
│   ├── DimCampaign.csv                #   paid campaign metadata
│   ├── DimContent.csv                 #   organic post metadata
│   ├── DimDate.csv                    #   calendar dimension (730 days)
│   ├── FactAccountDaily.csv           #   daily follower balances, targets
│   ├── FactAudienceMonthly.csv        #   month-end demographic snapshots
│   ├── FactContentDaily.csv           #   daily organic post performance
│   └── FactPaidSocialDaily.csv        #   daily paid campaign spend & conversions
│
├── Documentation/
│   ├── Project_Specification.md       #   full build specification
│   ├── KPI_DAX_Catalog.md             #   all DAX measures with formulas
│   ├── Data_Dictionary.csv            #   field-level reference
│   ├── Mockup_Reference.md            #   expected report values
│   └── Google_Stitch_Prompt.md        #   visual design prompt
│
└── README.md
```

> **Tip:** the `.pbip` manifest references the two sibling folders `SM 360.Report` and `SM 360.SemanticModel`, so **keep the whole `PBIP/` folder together** when moving or sharing.

---

## 🚀 Getting Started

### Prerequisites
- [Power BI Desktop](https://app.powerbi.com) (current month or later — PBIP support)

### 1. Open the project
Double-click `PBIP/SM 360.pbip`, or in Power BI Desktop: **File → Open a Power BI project (.pbip)**.

### 2. Point data sources at the `data/` folder
The model loads nine CSVs via `File.Contents()`. If you see *Data source* errors on first refresh:
- **File → Options → Data source settings**, or edit each query (**Transform Data → Data source settings**) and browse to your `data/*.csv` files.

### 3. Refresh
**Home → Refresh**. Import mode loads all tables into memory (74,124 fact rows + 3,431 dimension rows).

---

## 🧭 Report Pages (4)

| # | Page | What it shows |
|---|------|---------------|
| 01 | **Social Overview** | Portfolio hero: impressions, engagement rate, followers, and ROAS with platform scorecard and organic target trend |
| 02 | **Content Intelligence** | What content works: scatter analysis, publish-time heatmap, format efficiency, video completion, and top posts |
| 03 | **Audience & Community** | Follower growth trajectory, platform contribution, and demographic mix (age × gender × country) |
| 04 | **Paid Social & Conversion** | Spend-to-revenue efficiency: campaign scatter, conversion funnel, budget variance, and ROAS matrix |

---

## 🧬 Data Model

Star schema: **5 dimension tables** feed **4 daily-grain fact tables**, joined through surrogate keys, plus a demographic snapshot fact table.

| Dimensions | Facts |
|------------|-------|
| DimDate · DimAccount · DimContent · DimCampaign · DimAudience | FactAccountDaily · FactContentDaily · FactPaidSocialDaily · FactAudienceMonthly |

> **Grain:** 730 days × 5 platforms × content/campaign/demographic keys. **Data period:** 1 Dec 2024 – 30 Nov 2026 (730 days). **Default selection:** 1 Dec 2025 – 30 Nov 2026 vs. prior 12 months.

→ **Full field definitions:** [Documentation/Data_Dictionary.csv](Documentation/Data_Dictionary.csv) · **All measures with DAX:** [KPI_DAX_Catalog.md](Documentation/KPI_DAX_Catalog.md)

---

## 📐 Key Measures

| Category | Measures |
|----------|----------|
| **Organic** | Organic Impressions, Organic Engagement Rate, Organic CTR, Video Completion Rate, Avg Watch Seconds |
| **Follower Growth** | Opening/Closing Followers, Net Followers, Follower Growth Rate, Unfollow Rate, Net Follower Target Attainment |
| **Content** | Posts Published, Mature Posts 7D, Engagement Rate 7D, Avg Impressions per Mature Post, Post Rank 7D |
| **Paid Social** | Paid Spend, Paid Budget, ROAS, Target ROAS, ROAS Variance, CPA, CPC, CPM, Budget Utilization, Paid Conversion Rate |
| **Audience** | Audience Followers, Audience Share, Audience Snapshot Label |
| **Period Comparison** | All key KPIs carry prior-year (PY) variants with YoY % and YoY difference (pp / x) |

→ **Full measure library (59 measures):** [Documentation/KPI_DAX_Catalog.md](Documentation/KPI_DAX_Catalog.md)

---

## 📚 Documentation

| File | Contents |
|------|----------|
| [Project_Specification.md](Documentation/Project_Specification.md) | Business requirements, model design, report architecture, metric rules, design system |
| [KPI_DAX_Catalog.md](Documentation/KPI_DAX_Catalog.md) | Every DAX measure with formula and formatting |
| [Data_Dictionary.csv](Documentation/Data_Dictionary.csv) | All tables, columns, types, and grain definitions |
| [Mockup_Reference.md](Documentation/Mockup_Reference.md) | Expected KPI values for default date range |
| [Google_Stitch_Prompt.md](Documentation/Google_Stitch_Prompt.md) | Visual design brief for report pages |

---

## 📝 Notes & Conventions

- **Synthetic data:** All data is generated for portfolio purposes. No real customer identifiers, company affiliation, or API-extracted metrics.
- **Import mode:** All tables use Import mode for fast, self-contained analysis. No live connections required.
- **Key metric rules:**
  - Organic engagement = likes + comments + shares + saves (link clicks tracked separately).
  - Followers are semi-additive: use opening/closing balances, never sum across dates.
  - Audience is a mutually exclusive month-end snapshot, not a measure of unique individuals.
  - Paid ROAS = attributed revenue / spend; not profitability or ROI.
  - Video metrics are harmonized for this synthetic dataset; platform definitions may differ in production.
- **Stakeholders:** Head of Social, Content Lead, Community Manager, Paid Media Lead.

---

<div align="center">

_Built with ⚡ Power BI · Star-schema modelling · DAX · Synthetic Data_

</div>
