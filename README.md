# Advertising Performance Analysis — MAZ Data Challenge 2

## Overview
A Power BI dashboard analyzing advertising campaign performance across 20 companies, 4 social media channels, and multiple audience segments. Built as part of MAZ Data Challenge 2, this project explores what drives ROI, conversion rate, and profitability across different campaign configurations.

---

## Dashboard Preview

### Overview
![Overview](Dash1.PNG)
*High-level KPIs: 8,047 campaigns across 20 companies — Average ROI of 3.16, 146M total clicks, 450M total impressions. Majority of campaigns are profitable (5.86K) vs loss (2.19K). Cumulative spend grew steadily throughout 2022.*

### ROI Analysis
![ROI Analysis](Dash2.PNG)
*Average ROI of 3.16 with $16.61K average profit. Top 5 campaigns by ROI all target Women 18–44. ROI decreases slightly as campaign duration increases. Instagram and Facebook lead in average profit per channel.*

### Conversion Rate Analysis
![Conversion Rate Analysis](Dash3.PNG)
*Average conversion rate of 7.99% with $9.03 average cost per conversion. Twitter leads in conversion rate across channels. Conversion rate declines as duration increases, suggesting diminishing returns for longer campaigns.*

### Channel & Audience Analysis
![Channel & Audience Analysis](Dash4.PNG)
*Instagram, Twitter, and Facebook deliver significantly higher profit than Pinterest despite similar spend levels. Facebook dominates Product Launch campaigns. Women 35–44 show the highest campaign count concentration across channels.*

---

## Dataset
- **Source:** MAZ Data Challenge 2
- **Scale:** 8,047 campaigns · 20 companies · Jan–Dec 2022
- **Key fields:**

| Field | Description |
|---|---|
| Campaign_ID | Unique campaign identifier |
| Company | Advertiser company |
| Channel_Used | Instagram, Twitter, Facebook, Pinterest |
| Campaign_Goal | Product Launch, Increase Sales, Brand Awareness, Market Expansion |
| Target_Audience | Gender + age group (Men/Women 18–44) |
| Customer_Segment | Audience segment type |
| Location | Geographic market |
| Language | Campaign language |
| Date | Campaign date |
| Duration(Days) | Campaign length in days |
| Spend | Total ad spend |
| Clicks | Total clicks |
| Impressions | Total impressions |
| Conversion_Rate(%) | Conversion rate in percentage |
| Cost_Per_Conversion | Cost per converted user |
| Profit | Campaign profit |
| ROI | Return on investment |

---

## Data Preparation
- **Conversion_Rate:** Converted from decimal to percentage format (e.g. 0.12 → 12) for readability and DAX calculation consistency; renamed to `Conversion_Rate(%)`
- **Duration:** Removed "Days" suffix and converted to `int64` for numerical analysis — confirmed single unit (Days) across entire dataset; renamed to `Duration(Days)`
- **Profit_Label:** Calculated column classifying campaigns as Profit or Loss

---

## Dashboard Structure

| Tab | Focus |
|---|---|
| Overview | High-level KPIs, geographic distribution, profit breakdown, spend trend |
| ROI Analysis | ROI by duration and channel, top campaigns, spend vs profit vs ROI by channel |
| Conversion Rate | Conversion rate by duration and channel, cost per conversion, top campaigns |
| Channel & Audience | Spend/profit by channel, campaign goal breakdown, audience segment distribution |

All tabs include slicers for: Date, Location, Target Audience, Language, Campaign Goal, Customer Segment, Channel Used.

---

## Key Findings
- **73% of campaigns are profitable** (5.86K profit vs 2.19K loss)
- **Longer campaigns yield lower ROI and conversion rates** — shorter durations tend to perform better
- **Pinterest underperforms significantly** — similar spend levels to other channels but near-zero profit
- **Top ROI campaigns target Women 18–44** across all age groups
- **Twitter leads in conversion rate**; Instagram and Facebook lead in total profit generation
- **Cumulative spend grew ~3x** from January to December 2022

---

## Tools Used
- **Power BI** — dashboard design, DAX measures, interactive slicers
- **Power Query** — data type conversion, column renaming, data cleaning
- **Custom Visuals** — Box & Whisker, Violin Plot, Ridge Line Chart, Radar Chart
