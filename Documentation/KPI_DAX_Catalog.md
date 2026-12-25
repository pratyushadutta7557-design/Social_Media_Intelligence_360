# KPI and DAX catalog

Create each measure separately under a measure table (or any fact home table), using the indicated format. Create the source measures before dependent measures; paid impressions is referenced by Total Impressions, so create paid base measures before that measure. Date filters must be contiguous for DATEADD and mature cohort metrics. DIVIDE returns BLANK for undefined rates. Currency is USD.

## Executive / organic

### Organic Impressions
Organic display events. Format: `#,0`.

```dax
Organic Impressions = SUM ( FactContentDaily[Impressions] )
```

### Likes
Organic likes/reactions. Format: `#,0`.

```dax
Likes = SUM ( FactContentDaily[Likes] )
```

### Comments
Organic comments. Format: `#,0`.

```dax
Comments = SUM ( FactContentDaily[Comments] )
```

### Shares
Organic shares. Format: `#,0`.

```dax
Shares = SUM ( FactContentDaily[Shares] )
```

### Saves
Organic saves on modeled platforms. Format: `#,0`.

```dax
Saves = SUM ( FactContentDaily[Saves] )
```

### Organic Link Clicks
Organic outbound clicks. Format: `#,0`.

```dax
Organic Link Clicks = SUM ( FactContentDaily[LinkClicks] )
```

### Video Views
Modeled video starts/views. Format: `#,0`.

```dax
Video Views = SUM ( FactContentDaily[VideoViews] )
```

### Video Completions
Completed video views. Format: `#,0`.

```dax
Video Completions = SUM ( FactContentDaily[VideoCompletions] )
```

### Watch Seconds
Total seconds watched. Format: `#,0`.

```dax
Watch Seconds = SUM ( FactContentDaily[WatchSeconds] )
```

### Organic Engagements
Sum of four organic engagement types; excludes link clicks. Format: `#,0`.

```dax
Organic Engagements = [Likes] + [Comments] + [Shares] + [Saves]
```

### Organic Engagement Rate
Weighted interactions per organic impression. Format: `0.0%`.

```dax
Organic Engagement Rate = DIVIDE ( [Organic Engagements], [Organic Impressions] )
```

### Organic CTR
Organic outbound click rate. Format: `0.00%`.

```dax
Organic CTR = DIVIDE ( [Organic Link Clicks], [Organic Impressions] )
```

### Video Completion Rate
Completed views / video views. Format: `0.0%`.

```dax
Video Completion Rate = DIVIDE ( [Video Completions], [Video Views] )
```

### Avg Watch Seconds
Weighted average watch duration in seconds. Format: `0.0`.

```dax
Avg Watch Seconds = DIVIDE ( [Watch Seconds], [Video Views] )
```

### Total Impressions
Display events across separate organic and paid sources, not unique reach. Format: `#,0`.

```dax
Total Impressions = [Organic Impressions] + [Paid Impressions]
```

### Paid Impression Share
Share of display events from paid social. Format: `0.0%`.

```dax
Paid Impression Share = DIVIDE ( [Paid Impressions], [Total Impressions] )
```

### Organic Impressions Target
Planned daily organic impressions; account/date only. Format: `#,0`.

```dax
Organic Impressions Target = SUM ( FactAccountDaily[OrganicImpressionsTarget] )
```

### Organic Target Attainment
Actual / target. Only use on account/date overview. Format: `0.0%`.

```dax
Organic Target Attainment = DIVIDE ( [Organic Impressions], [Organic Impressions Target] )
```

### Organic Impressions Variance
Actual less plan; account/date only. Format: `+#,0;-#,0;0`.

```dax
Organic Impressions Variance = [Organic Impressions] - [Organic Impressions Target]
```

## Content intelligence

### Posts Published
Posts published within selected activity dates. Format: `#,0`.

```dax
Posts Published = CALCULATE ( DISTINCTCOUNT ( FactContentDaily[ContentKey] ), FactContentDaily[PostAgeDays] = 0 )
```

### Active Posts
Distinct posts with activity during selected dates. Format: `#,0`.

```dax
Active Posts = DISTINCTCOUNT ( FactContentDaily[ContentKey] )
```

### Engagements per Active Post
Engagements divided by active posts, not published posts. Format: `#,0.0`.

```dax
Engagements per Active Post = DIVIDE ( [Organic Engagements], [Active Posts] )
```

### Mature Posts 7D
Posts with publication date in a continuous selected date range and full first seven days available. Format: `#,0`.

```dax
Mature Posts 7D = VAR FirstDay = MIN ( DimDate[Date] )
VAR LastEligible = MAX ( DimDate[Date] ) - 6
RETURN CALCULATE ( DISTINCTCOUNT ( FactContentDaily[ContentKey] ), FactContentDaily[PostAgeDays] = 0, KEEPFILTERS ( DimContent[PublishDate] >= FirstDay ), KEEPFILTERS ( DimContent[PublishDate] <= LastEligible ) )
```

### Organic Impressions 7D
First 7 days for eligible published posts in selected contiguous range. Format: `#,0`.

```dax
Organic Impressions 7D = VAR FirstDay = MIN ( DimDate[Date] )
VAR LastEligible = MAX ( DimDate[Date] ) - 6
RETURN CALCULATE ( [Organic Impressions], KEEPFILTERS ( FactContentDaily[PostAgeDays] <= 6 ), KEEPFILTERS ( DimContent[PublishDate] >= FirstDay ), KEEPFILTERS ( DimContent[PublishDate] <= LastEligible ) )
```

### Organic Engagements 7D
First 7 days for eligible published posts in selected contiguous range. Format: `#,0`.

```dax
Organic Engagements 7D = VAR FirstDay = MIN ( DimDate[Date] )
VAR LastEligible = MAX ( DimDate[Date] ) - 6
RETURN CALCULATE ( [Organic Engagements], KEEPFILTERS ( FactContentDaily[PostAgeDays] <= 6 ), KEEPFILTERS ( DimContent[PublishDate] >= FirstDay ), KEEPFILTERS ( DimContent[PublishDate] <= LastEligible ) )
```

### Engagement Rate 7D
Exposure-weighted engagement rate for mature 7-day cohorts. Format: `0.0%`.

```dax
Engagement Rate 7D = DIVIDE ( [Organic Engagements 7D], [Organic Impressions 7D] )
```

### Avg Impressions per Mature Post
Comparable first-7-day impressions per mature post. Format: `#,0`.

```dax
Avg Impressions per Mature Post = DIVIDE ( [Organic Impressions 7D], [Mature Posts 7D] )
```

### Post Rank 7D
Post ranking by first-seven-day interactions in selected population. Use ContentKey as visual grain. Format: `#,0`.

```dax
Post Rank 7D = IF ( NOT ISBLANK ( [Organic Engagements 7D] ), RANKX ( ALLSELECTED ( DimContent ), [Organic Engagements 7D], , DESC, DENSE ) )
```

## Audience and growth

### New Followers
Additive account daily new followers. Format: `#,0`.

```dax
New Followers = SUM ( FactAccountDaily[NewFollowers] )
```

### Unfollows
Additive account daily unfollows. Format: `#,0`.

```dax
Unfollows = SUM ( FactAccountDaily[Unfollows] )
```

### Profile Visits
Additive account daily profile visits. Format: `#,0`.

```dax
Profile Visits = SUM ( FactAccountDaily[ProfileVisits] )
```

### Net Followers Target
Additive account daily net followers target. Format: `#,0`.

```dax
Net Followers Target = SUM ( FactAccountDaily[NetFollowersTarget] )
```

### Opening Followers
Account snapshot at first/last selected day; never sum snapshots over time. Format: `#,0`.

```dax
Opening Followers = VAR SnapshotDate = MIN ( DimDate[DateKey] )
RETURN CALCULATE ( SUM ( FactAccountDaily[OpeningFollowers] ), KEEPFILTERS ( DimDate[DateKey] = SnapshotDate ) )
```

### Closing Followers
Account snapshot at first/last selected day; never sum snapshots over time. Format: `#,0`.

```dax
Closing Followers = VAR SnapshotDate = MAX ( DimDate[DateKey] )
RETURN CALCULATE ( SUM ( FactAccountDaily[ClosingFollowers] ), KEEPFILTERS ( DimDate[DateKey] = SnapshotDate ) )
```

### Net Followers
Gross follows less unfollows. Format: `+#,0;-#,0;0`.

```dax
Net Followers = [New Followers] - [Unfollows]
```

### Follower Growth Rate
Net followers / opening balance for contiguous period. Format: `0.0%`.

```dax
Follower Growth Rate = DIVIDE ( [Net Followers], [Opening Followers] )
```

### Net Follower Target Attainment
Net growth / planned growth. Format: `0.0%`.

```dax
Net Follower Target Attainment = DIVIDE ( [Net Followers], [Net Followers Target] )
```

### Unfollow Rate
Period unfollows / opening follower balance (not churn of unique people). Format: `0.0%`.

```dax
Unfollow Rate = DIVIDE ( [Unfollows], [Opening Followers] )
```

### Audience Followers
Latest selected month-end demographic snapshot; blank if none in range. Format: `#,0`.

```dax
Audience Followers = VAR SnapshotDate = CALCULATE ( MAX ( FactAudienceMonthly[DateKey] ), REMOVEFILTERS ( DimAudience ) )
RETURN IF ( NOT ISBLANK ( SnapshotDate ), CALCULATE ( SUM ( FactAudienceMonthly[FollowerCount] ), KEEPFILTERS ( FactAudienceMonthly[DateKey] = SnapshotDate ) ) )
```

### Audience Share
Share of all age/gender/country buckets for selected account and latest selected month-end. Format: `0.0%`.

```dax
Audience Share = DIVIDE ( [Audience Followers], CALCULATE ( [Audience Followers], REMOVEFILTERS ( DimAudience ) ) )
```

### Audience Snapshot Label
Display audience snapshot date explicitly. Format: `Text`.

```dax
Audience Snapshot Label = VAR SnapshotDate = CALCULATE ( MAX ( FactAudienceMonthly[DateKey] ), REMOVEFILTERS ( DimAudience ) )
RETURN IF ( NOT ISBLANK ( SnapshotDate ), FORMAT ( DATE ( INT ( SnapshotDate / 10000 ), MOD ( INT ( SnapshotDate / 100 ), 100 ), MOD ( SnapshotDate, 100 ) ), "dd MMM yyyy" ), "No month-end in selection" )
```

## Paid social

### Paid Impressions
Synthetic paid campaign paid impressions. Format: `#,0`.

```dax
Paid Impressions = SUM ( FactPaidSocialDaily[PaidImpressions] )
```

### Paid Link Clicks
Synthetic paid campaign paid link clicks. Format: `#,0`.

```dax
Paid Link Clicks = SUM ( FactPaidSocialDaily[PaidLinkClicks] )
```

### Landing Page Views
Synthetic paid campaign landing page views. Format: `#,0`.

```dax
Landing Page Views = SUM ( FactPaidSocialDaily[LandingPageViews] )
```

### Add to Cart
Synthetic paid campaign add to cart. Format: `#,0`.

```dax
Add to Cart = SUM ( FactPaidSocialDaily[AddToCart] )
```

### Paid Purchases
Synthetic paid campaign paid purchases. Format: `#,0`.

```dax
Paid Purchases = SUM ( FactPaidSocialDaily[Purchases] )
```

### Paid Spend
Actual media cost USD. Format: `$#,0.00`.

```dax
Paid Spend = SUM ( FactPaidSocialDaily[SpendUSD] )
```

### Paid Budget
Planned media spend USD. Format: `$#,0.00`.

```dax
Paid Budget = SUM ( FactPaidSocialDaily[BudgetUSD] )
```

### Paid Revenue
Paid-attributed purchase revenue USD. Format: `$#,0.00`.

```dax
Paid Revenue = SUM ( FactPaidSocialDaily[AttributedRevenueUSD] )
```

### Paid Target Revenue
Actual spend times campaign ROAS goal USD. Format: `$#,0.00`.

```dax
Paid Target Revenue = SUM ( FactPaidSocialDaily[TargetRevenueUSD] )
```

### Paid CTR
Paid click-through rate. Format: `0.00%`.

```dax
Paid CTR = DIVIDE ( [Paid Link Clicks], [Paid Impressions] )
```

### CPC
Cost per paid click. Format: `$0.00`.

```dax
CPC = DIVIDE ( [Paid Spend], [Paid Link Clicks] )
```

### CPM
Cost per thousand paid impressions. Format: `$0.00`.

```dax
CPM = DIVIDE ( [Paid Spend] * 1000, [Paid Impressions] )
```

### CPA
Cost per attributed purchase. Format: `$0.00`.

```dax
CPA = DIVIDE ( [Paid Spend], [Paid Purchases] )
```

### Paid Conversion Rate
Purchases / paid outbound clicks. Format: `0.00%`.

```dax
Paid Conversion Rate = DIVIDE ( [Paid Purchases], [Paid Link Clicks] )
```

### Landing Rate
Landing page views / paid clicks. Format: `0.0%`.

```dax
Landing Rate = DIVIDE ( [Landing Page Views], [Paid Link Clicks] )
```

### Cart Rate
Add to cart / landing page views. Format: `0.0%`.

```dax
Cart Rate = DIVIDE ( [Add to Cart], [Landing Page Views] )
```

### Cart to Purchase Rate
Purchases / add to carts. Format: `0.0%`.

```dax
Cart to Purchase Rate = DIVIDE ( [Paid Purchases], [Add to Cart] )
```

### ROAS
Paid-attributed revenue / spend; not profit or ROI. Format: `0.00"x"`.

```dax
ROAS = DIVIDE ( [Paid Revenue], [Paid Spend] )
```

### Target ROAS
Actual-spend-weighted campaign ROAS target. Format: `0.00"x"`.

```dax
Target ROAS = DIVIDE ( [Paid Target Revenue], [Paid Spend] )
```

### ROAS Variance
ROAS minus target, in multiples. Format: `+0.00"x";-0.00"x";0.00"x"`.

```dax
ROAS Variance = [ROAS] - [Target ROAS]
```

### Budget Utilization
Actual spend / planned budget. Format: `0.0%`.

```dax
Budget Utilization = DIVIDE ( [Paid Spend], [Paid Budget] )
```

### Spend Variance
Positive variance means over budget. Format: `+$#,0;-$#,0;$0`.

```dax
Spend Variance = [Paid Spend] - [Paid Budget]
```

### Paid AOV
Paid-attributed average purchase value. Format: `$0.00`.

```dax
Paid AOV = DIVIDE ( [Paid Revenue], [Paid Purchases] )
```

### Revenue vs Target
Revenue variance against spend-weighted goal. Format: `+$#,0;-$#,0;$0`.

```dax
Revenue vs Target = [Paid Revenue] - [Paid Target Revenue]
```

### Active Campaigns
Campaigns with rows during selected activity dates. Format: `#,0`.

```dax
Active Campaigns = DISTINCTCOUNT ( FactPaidSocialDaily[CampaignKey] )
```

## Period comparisons

### Total Impressions PY
Same contiguous dates one year earlier; may be blank at start of dataset. Format: `#,0`.

```dax
Total Impressions PY = CALCULATE ( [Total Impressions], DATEADD ( DimDate[Date], -1, YEAR ) )
```

### Total Impressions YoY %
Relative change vs matched prior-year period. Format: `+0.0%;-0.0%;0.0%`.

```dax
Total Impressions YoY % = DIVIDE ( [Total Impressions] - [Total Impressions PY], [Total Impressions PY] )
```

### Organic Impressions PY
Same contiguous dates one year earlier; may be blank at start of dataset. Format: `#,0`.

```dax
Organic Impressions PY = CALCULATE ( [Organic Impressions], DATEADD ( DimDate[Date], -1, YEAR ) )
```

### Organic Impressions YoY %
Relative change vs matched prior-year period. Format: `+0.0%;-0.0%;0.0%`.

```dax
Organic Impressions YoY % = DIVIDE ( [Organic Impressions] - [Organic Impressions PY], [Organic Impressions PY] )
```

### Organic Engagements PY
Same contiguous dates one year earlier; may be blank at start of dataset. Format: `#,0`.

```dax
Organic Engagements PY = CALCULATE ( [Organic Engagements], DATEADD ( DimDate[Date], -1, YEAR ) )
```

### Organic Engagements YoY %
Relative change vs matched prior-year period. Format: `+0.0%;-0.0%;0.0%`.

```dax
Organic Engagements YoY % = DIVIDE ( [Organic Engagements] - [Organic Engagements PY], [Organic Engagements PY] )
```

### Closing Followers PY
Same contiguous dates one year earlier; may be blank at start of dataset. Format: `#,0`.

```dax
Closing Followers PY = CALCULATE ( [Closing Followers], DATEADD ( DimDate[Date], -1, YEAR ) )
```

### Closing Followers YoY %
Relative change vs matched prior-year period. Format: `+0.0%;-0.0%;0.0%`.

```dax
Closing Followers YoY % = DIVIDE ( [Closing Followers] - [Closing Followers PY], [Closing Followers PY] )
```

### Net Followers PY
Same contiguous dates one year earlier; may be blank at start of dataset. Format: `#,0`.

```dax
Net Followers PY = CALCULATE ( [Net Followers], DATEADD ( DimDate[Date], -1, YEAR ) )
```

### Net Followers YoY %
Relative change vs matched prior-year period. Format: `+0.0%;-0.0%;0.0%`.

```dax
Net Followers YoY % = DIVIDE ( [Net Followers] - [Net Followers PY], [Net Followers PY] )
```

### Paid Spend PY
Same contiguous dates one year earlier; may be blank at start of dataset. Format: `$#,0.00`.

```dax
Paid Spend PY = CALCULATE ( [Paid Spend], DATEADD ( DimDate[Date], -1, YEAR ) )
```

### Paid Spend YoY %
Relative change vs matched prior-year period. Format: `+0.0%;-0.0%;0.0%`.

```dax
Paid Spend YoY % = DIVIDE ( [Paid Spend] - [Paid Spend PY], [Paid Spend PY] )
```

### Paid Revenue PY
Same contiguous dates one year earlier; may be blank at start of dataset. Format: `$#,0.00`.

```dax
Paid Revenue PY = CALCULATE ( [Paid Revenue], DATEADD ( DimDate[Date], -1, YEAR ) )
```

### Paid Revenue YoY %
Relative change vs matched prior-year period. Format: `+0.0%;-0.0%;0.0%`.

```dax
Paid Revenue YoY % = DIVIDE ( [Paid Revenue] - [Paid Revenue PY], [Paid Revenue PY] )
```

### ROAS PY
Same contiguous dates one year earlier; may be blank at start of dataset. Format: `0.00"x"`.

```dax
ROAS PY = CALCULATE ( [ROAS], DATEADD ( DimDate[Date], -1, YEAR ) )
```

### ROAS YoY x
Difference in ROAS multiples vs prior-year period. Format: `+0.00"x";-0.00"x";0.00"x"`.

```dax
ROAS YoY x = IF ( NOT ISBLANK ( [ROAS PY] ), [ROAS] - [ROAS PY] )
```

### Organic Engagement Rate PY
Same contiguous dates one year earlier; may be blank at start of dataset. Format: `0.0%`.

```dax
Organic Engagement Rate PY = CALCULATE ( [Organic Engagement Rate], DATEADD ( DimDate[Date], -1, YEAR ) )
```

### Organic ER YoY pp
Percentage-point change (not percentage growth). Format: `+0.00" pp";-0.00" pp";0.00" pp"`.

```dax
Organic ER YoY pp = IF ( NOT ISBLANK ( [Organic Engagement Rate PY] ), ( [Organic Engagement Rate] - [Organic Engagement Rate PY] ) * 100 )
```

