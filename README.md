# 💄 Nykaa Marketing Campaign Analysis Dashboard | Microsoft Excel

## 📌 Project Overview

This project analyses Nykaa's marketing campaigns using **Microsoft Excel** to understand what drives revenue and return on investment (ROI), where money is being lost and where the marketing team should focus.

An interactive Excel dashboard was developed to turn raw campaign data into clear business insights. The analysis covers campaign types, channels, languages, the customer funnel and audience targeting, and helps the marketing team make better decisions about where to invest.

## 🎯 Project Objectives

- Find out which campaign types, channels and languages perform best.
- Identify which campaigns lose money, and why.
- Understand where customers drop off in the funnel, from impressions to conversions.
- Check whether targeting reaches the audience it is aimed at.
- Provide data-driven recommendations to improve marketing performance.

## 📂 Dataset Description

The project uses the **Nykaa Marketing dataset from Kaggle**, containing **55,555 campaign records**.

| Dataset Information           | Details                                  |
| ----------------------------- | ---------------------------------------- |
| Domain                        | Marketing Campaign Analytics             |
| Total Records                 | 55,555 campaigns                         |
| Original Columns              | 16                                       |
| Additional Calculated Columns | 8                                        |
| Total Columns After Preparation | 24                                     |
| Time Period                   | July 2024 – June 2025                    |
| Tool Used                     | Microsoft Excel                          |

### Important Dataset Columns

| Group              | Columns                                                                              | What they hold                                                    |
| ------------------ | ------------------------------------------------------------------------------------ | ----------------------------------------------------------------- |
| Campaign setup     | Campaign_ID, Campaign_Type, Target_Audience, Duration, Channel_Used, Language, Date | 5 types, 5 audiences, 4 languages, 6 channels; 5–30 day campaigns |
| Funnel             | Impressions, Clicks, Leads, Conversions                                              | 306.04 cr impressions down to 5.74 cr conversions                 |
| Financial          | Revenue, Acquisition_Cost, ROI                                                       | ROI = (Revenue − Cost) ÷ Cost                                     |
| Quality & response | Engagement_Score, Customer_Segment                                                   | Engagement rating and the segment that responded                  |

## 🛠️ Tools & Techniques Used

**Tool:** Microsoft Excel

**Techniques:**

- Data Cleaning and Preparation
- Calculated Columns (Excel Tables and Structured References)
- Excel Formulas and Functions
- Pivot Tables
- Pivot Charts
- Slicers and Interactive Filtering
- Dashboard Design
- Data Analysis and Visualization

## ⚙️ Methodology

1. **Data Collection:** Collected the Nykaa Marketing dataset from Kaggle.
2. **Data Cleaning:** Set the Date column to the Date type (dd-mm-yyyy). Split `Channel_Used` into separate rows in a second table, because one campaign can use 1–3 platforms.
3. **Data Engineering:** Created calculated columns: Year-Month, CTR, Lead Rate, Conversion Rate, Total Cost, Profit, ROI Category and Engagement class.
4. **Summarise:** Built pivot tables. Ratios such as ROI and CTR were calculated from totals instead of averaging row values. Revenue and profit are shown in ₹ crore.
5. **Visualise:** Built KPI cards, slicers (Campaign Type, Audience, Year-Month) and 8 charts linked to the pivot tables.

**Notes:**

- June 2025 is excluded from the trend chart because the data ends in early June, and including it would show a drop that is not real.
- The channel chart counts a campaign once for every channel it used, so the bars should not be added together.

### Calculated Columns

| Column          | Logic                                                                                   |
| --------------- | --------------------------------------------------------------------------------------- |
| CTR             | Clicks ÷ Impressions                                                                    |
| Lead Rate       | Leads ÷ Clicks                                                                          |
| Conversion Rate | Conversions ÷ Leads                                                                     |
| Total Cost      | Conversions × Acquisition Cost                                                          |
| Profit          | Revenue − Total Cost                                                                    |
| ROI Category    | Loss (ROI below 0), Low (0 to 1), Medium (1 to 3), High (3 and above)                   |
| Engagement      | Low (score below 8), Medium (8 to 14), High (14 to 19), Very High (19 and above)        |
| Year-Month      | Date converted to `yyyy-mm` for monthly trends                                          |

## 📊 Dashboard Overview

The Excel dashboard is organised into three analytical sections, with slicers for Campaign Type, Target Audience and Year-Month.

### 1. Trend & Mix

- Monthly revenue and profit trend
- Revenue by campaign type
- Share of campaigns by ROI category

### 2. Performance Drivers

- ROI by engagement class
- Channel by total campaigns and ROI
- ROI by language

### 3. Funnel & Audience

- Step conversion: impressions → clicks → leads → conversions
- Customer response: target audience vs responding segment

## 📈 Key Performance Indicators

| KPI                       | Result        |
| ------------------------- | ------------- |
| Total Campaigns           | 55,555        |
| Revenue                   | ₹2,865.64 cr  |
| Profit                    | ₹1,895.72 cr  |
| ROI                       | 195.5%        |
| Total Impressions         | 306.04 cr     |
| Total Conversions         | 5.74 cr       |
| Click-Through Rate (CTR)  | 8.51%         |
| Loss-Making Campaigns     | 13,220 (23.8%) |

*Note: Revenue and profit are shown in ₹ crore. ROI is calculated from total revenue and total cost, not by averaging campaign ROI values.*

## 🔍 Key Insights

**1. Engagement Drives Returns**

- ROI climbs from 11.1% for low-engagement campaigns to 423.2% for very high engagement, about **38 times higher**.
- Engagement is the one factor that clearly separates good campaigns from bad ones.

**2. The Average Hides the Risk**

- Overall ROI is 195.5%, yet almost 1 in 4 campaigns (13,220) loses money.

**3. No Easy Winners**

- Campaign type, language and channel all give almost the same ROI (about 193–197%).
- Instagram leads at 196.6% and Facebook trails at 194.0%.
- Revenue across all five campaign types is within about 1.5% of each other.

**4. Targeting Is Not Landing**

- Every target audience splits evenly (about 20% each) across all five responding customer segments.
- This means the intended audience does not predict who actually responds.

**5. Steady Monthly Performance**

- Monthly revenue and profit stay steady at about ₹250 cr a month.

**6. Funnel Opportunity**

- The click-through rate of 8.51% is the first big drop-off in the funnel, so the top of the funnel offers the largest room for gain.

## 💡 Business Recommendations

- **Raise Engagement Quality:** Invest in improving engagement, since it moves ROI the most.
- **Review Low-Engagement Campaigns First:** Their ROI is only about 11%.
- **Don't Rely on Channel or Language Alone:** Changing these will not improve returns much.
- **Revisit Audience Targeting:** Responders do not match the intended audience, so targeting needs to be reviewed.
- **Improve the Top of the Funnel:** Lifting the 8.5% CTR offers the largest gain.

## 🏁 Conclusion

This project demonstrates how Microsoft Excel can be used to turn marketing campaign data into actionable business insights.

The analysis shows that campaign performance depends on **engagement**, not on campaign type, channel or language. The overall ROI of 195.5% looks strong, but about 1 in 4 campaigns still loses money, and the targeting does not reach the intended audience. Focusing on engagement quality, targeting and the top of the funnel can improve returns across the board.

**The ultimate goal is to support smarter, data-driven marketing decisions.**

## 👨‍💻 Project By

**Aswanth P**

Aspiring Data Analyst | Microsoft Excel | Data Visualization

---

⭐ If you find this project useful, feel free to explore the repository and share your feedback.
