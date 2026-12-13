**Where does the advertising budget really pay off?** A 5-page Power BI report, plus an interactive HTML version, analysing **$12.6M of ad spend across 6 platforms, 12 countries and 3 years (2023–2025)**.

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Measures-0B2545)
![HTML](https://img.shields.io/badge/HTML%20%2B%20Chart.js-Interactive-E34F26?logo=html5&logoColor=white)
![Claude AI](https://img.shields.io/badge/Claude-D97757?style=for-the-interactive&logo=claude&logoColor=white)

---

## 🎯 Project summary

| | |
|---|---|
| **Goal** | Evaluate the performance and profitability of digital advertising across platforms, campaigns and funnel stages, and identify where to reallocate budget |
| **Dataset** | 30,000 ad records · 35 columns · Jan 2023 – Dec 2025 |
| **Scope** | 6 platforms · 12 countries · 6 objectives · 8 creative themes · 56 campaign names · 25,548 campaign IDs |
| **Tools** | Power BI Desktop, DAX, HTML / JavaScript, Chart.js |
| **Deliverables** | standalone interactive HTML dashboard · insights PDF |
| **Link 0f the Dataset** | kaggle . https://www.kaggle.com/datasets/alinaboulsi/digital-marketing-performance-dataset?select=README_DATASET.md |

### Business questions answered
1. How much do we spend, earn and return overall?
2. Which platforms and campaigns generate profit, and which lose money?
3. Where do conversions happen in the funnel, and at what cost?
4. Is reach (impressions) translating into results?
5. What is the real financial return (ROI, ROAS, net return)?

---

## 🔑 Key findings

| Finding | Evidence |
|---|---|
| **Overall return is thin** | $12.64M spend → $14.27M revenue · **ROAS 1.13** · net return **+$1.63M** (ROI 12.94%) |
| **One platform carries the portfolio** | **Google Search** earns **72.6%** of revenue on **21.7%** of spend (ROAS **3.78**, CPA **$12.66**) |
| **Five of six platforms lose money** | Meta 0.62 · TikTok 0.48 · Snapchat 0.46 · Google Display 0.28 · LinkedIn 0.11. Together: **$9.9M spent, $3.9M returned** |
| **LinkedIn is the weakest** | CPA **$457** (36× Google Search) · net loss **−$2.28M** |
| **Reach ≠ results** | TikTok has 23.8% of impressions but 8.8% of conversions |
| **Conversions are bottom-funnel** | The *Conversion* stage produces **95.7%** of conversions; CPA is **$12** there vs **$1,392** for *Awareness* |
| **Objectives matter** | *Leads* (4.48%) and *Sales* (2.49%) convert far better than Engagement, Traffic, Video Views and Reach (≤ 0.13%) |
| **Strong seasonality** | **Oct–Dec = 46.5%** of yearly revenue (Nov peak $2.47M vs Aug low $0.60M) |
| **Efficiency is slipping** | ROAS 1.18 in 2024 → **1.08 in 2025** |
| **Platform beats creative theme** | Campaign ROAS ranges 0.70–1.90, platform ROAS ranges 0.11–3.78 |

### 💡 Recommendations
- **Rebalance budget** toward Google Search (test increments to find the saturation point) and cap LinkedIn and Google Display.
- **Judge Meta, TikTok and Snapchat on awareness KPIs** (reach, CPM, assisted conversions), not on last-click ROAS, or fix their funnel.
- **Prioritise Leads and Sales objectives** for conversion goals.
- **Plan budget around Q4** and protect margin in the weak months.
- Watch **CPA**: revenue per conversion ($44.21) is only $5 above the average CPA ($39.15).

---

## 🖥️ Dashboards

### Power BI report (5 pages)

**1 · Executive Overview** — global KPIs, spend by platform, conversions by funnel stage, ROAS by platform, spend vs revenue trend, campaign table.
--
<img width="1600" height="1231" alt="01-executive-overview" src="https://github.com/user-attachments/assets/4fb9a4c1-d640-4f6f-b7ba-22773138eb75" />


> **Summary:** The big picture in one screen: **$12.64M spent → $14.27M revenue (ROAS 1.13)** from 25.6M clicks and 323K conversions. Budget is spread almost evenly across Google Search (21.7%), Meta (20.9%) and LinkedIn (20.2%), but returns are not: only Google Search is above break-even (**ROAS 3.78**). Almost all conversions (95.7%) come from the Conversion stage, and revenue spikes every autumn.


**2 · Campaign Performance** — revenue vs spend by campaign, campaigns by objective, spend/revenue scatter, campaign detail.
--
<img width="1600" height="1322" alt="02-campaign-performance" src="https://github.com/user-attachments/assets/4ab61a6a-be22-4ff6-a488-a21cafebc514" />


> **Summary:** Looks at **25,548 campaigns** and 56 campaign names. Campaigns are split almost evenly across objectives (Reach 5,837 → Video Views 3,981). The best campaign is **Ecom_FashionCo_Influencer (ROAS 1.90)** and the weakest **Education_Academy_Educational (0.70)**; **18 of 56 campaigns are below break-even**. Most campaigns cluster around the spend = revenue line, so campaign choice changes results far less than platform choice.


**3 · Platform Performance** — spend, revenue and impressions by platform, scorecard (CTR, CPC, CPA, ROAS), CTR trend.
--
<img width="1600" height="1498" alt="03-platform-performance" src="https://github.com/user-attachments/assets/d1d6d342-b6a0-4b75-9fd8-e64ce916a86a" />


> **Summary:** Compares the 6 platforms side by side. **Google Search** has a CTR of 5.65% and a CPA of $12.66, while the others sit at 0.66–1.18% CTR and $63–$457 CPA (LinkedIn is the most expensive). TikTok, Meta and Snapchat deliver **66% of impressions but only 28% of conversions**: reach is not results.


**4 · Conversion Funnel** — conversion rate by platform and objective, CPA by funnel stage, conversions by theme.
--
<img width="1600" height="1161" alt="04-conversion-funnel" src="https://github.com/user-attachments/assets/3a1a5c36-5943-40dd-823b-7c6299a8b4bf" />


> **Summary:** Follows impressions → clicks → conversions (**CTR 1.51%, conversion rate 1.26%**). *Leads* (4.48%) and *Sales* (2.49%) convert far better than the other objectives (≤ 0.13%). Cost per conversion falls sharply down the funnel: **$1,392 (Awareness) → $352 (Consideration) → $12 (Conversion)**. *Promo* is the top theme (59.3K conversions) and *Influencer* the lowest (26.9K).


**5 · Financial Performance & ROI** — net return, ROI and ROAS by platform and campaign, waterfall, monthly revenue.
--
<img width="1600" height="1315" alt="05-financial-performance-roi" src="https://github.com/user-attachments/assets/7a24adae-f8c0-4d11-a4cf-9e7a36e2833b" />


> **Summary:** Turns performance into money: **net return +$1.63M, ROI 12.94%**. Google Search generates **+$7.62M**, while the five other platforms lose **$5.98M** combined (LinkedIn alone −$2.28M). Revenue is highly seasonal: **October–December bring 46.5%** of yearly revenue (November peak $2.47M vs $0.60M in August).


### ✨ Interactive HTML version (open `dashboard/index.html`)

A redesigned, standalone version with **synced slicers** (Year, Month, Platform, Country, Objective) that filter all 5 pages, click-to-filter charts, break-even lines, red/green performance colouring, sortable tables, and an auto-updating insight line on each page. No installation, no internet needed.

| **Executive Overview** | **Campaign Performance** |
|---|---|
| ![](images/html/01-executive-overview.png) | ![](images/html/02-campaign-performance.png) |
| Headline KPIs, budget vs ROAS by platform and a spend-vs-revenue trend on a shared axis. | Top campaigns, unique campaigns per objective and a spend-vs-revenue scatter with a break-even line. |
| **Platform Performance** | **Conversion Funnel** |
| ![](images/html/03-platform-performance.png) | ![](images/html/04-conversion-funnel.png) |
| Colour-coded scorecard with a SCALE / MAINTAIN / FIX verdict and share of conversions per platform. | Funnel volumes and rates, conversion rate by platform and objective, and cost per conversion by stage. |
| **Financial Performance & ROI** | **Slicers in action** (2024 · Meta) |
| ![](images/html/05-financial-performance-roi.png) | ![](images/html/06-slicers-in-action.png) |
| Net-return waterfall by platform, ROI by campaign and platform, and revenue seasonality. | Filtering Year = 2024 and Platform = Meta updates every KPI, chart and table instantly. |

---

## 🧮 Data model & DAX measures

Main fact table: `digital_marketing_dataset` (date, platform, country, objective, funnel stage, theme, campaign, spend, impressions, reach, clicks, conversions, revenue, video views…), with a `DimDate` calendar table and measure tables.

```DAX
Total Spend       = SUM(digital_marketing_dataset[spend])
Total Revenue     = SUM(digital_marketing_dataset[revenue])
Total Campaigns   = DISTINCTCOUNT(digital_marketing_dataset[campaign_id])

CTR               = DIVIDE([Total Clicks], [Total Impressions], 0)
Conversion Rate   = DIVIDE([Total Conversions], [Total Clicks], 0)
CPC               = DIVIDE([Total Spend], [Total Clicks], 0)
CPA               = DIVIDE([Total Spend], [Total Conversions], 0)
ROAS              = DIVIDE([Total Revenue], [Total Spend], 0)
ROI               = DIVIDE([Total Revenue] - [Total Spend], [Total Spend], 0)
Net Return        = [Total Revenue] - [Total Spend]

Sales Advertising Spend =
CALCULATE([Total Spend], digital_marketing_dataset[objective] = "Sales")
```

Also included: year-over-year growth, campaign ranking (`RANKX`), weekend vs weekday and holiday analysis, and a performance classification (ROAS-based, illustrative thresholds).

---

## 🛠️ Skills demonstrated
Business Intelligence · Data modelling · DAX · KPI design · Marketing analytics (ROAS, ROI, CPA, CTR) · Data storytelling · Dashboard UX · HTML/JavaScript data visualisation.

## 👤 Author
**Awono Jean Rodrigue** — Business Intelligence & Data Analyst, moving toward Data Engineering · Douala, Cameroon
🔗 [LinkedIn](https://www.linkedin.com/)·

*Built with Power BI; the HTML dashboard and insight analysis were developed with the help of Claude (Anthropic).*

