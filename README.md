📊 Client Dataset Dashboard — Tableau Project

An interactive, multi-page Tableau dashboard built on a comprehensive client dataset covering sales, marketing, customer behavior, delivery, risk, and AI-driven performance metrics. The workbook uses button-based navigation to move seamlessly between an executive overview, trend pages, and analytical deep-dives.

---

## 🗂️ Project Overview

| | |
|---|---|
| **Tool** | Tableau Desktop (`.twb`) |
| **Data Source** | `ClientDataset.csv` |
| **Dashboards** | 5 (Overview, Month wise Sales, Month wise Profit, RCA, S.W.O.T) |
| **Worksheets** | Cat-wise Sales & Profit, Gender-wise Sales & Profit, State-wise Sales & Profit, Marketing Channel vs Spend, KPIs & Slicers |
| **Navigation** | Custom button-based navigation between all dashboards |

---

## 🧭 Dashboard & Navigation Structure

The workbook is designed like a mini web-app — every page has clearly labeled navigation buttons so users never get lost.

```
                     ┌───────────────────┐
                     │      OVERVIEW      │  ← Home / landing page
                     └─────────┬─────────┘
             ┌─────────────────┼─────────────────┐
             ▼                 ▼                 ▼
   ┌──────────────────┐  ┌───────────┐   ┌─────────────┐
   │ Month wise Sales   │  │   S.W.O.T  │   │     RCA      │
   └────────┬──────────┘  └─────┬─────┘   └──────┬──────┘
             │                  │                 │
             ▼                  ▼                 ▼
   ┌──────────────────┐   [Back to Overview]  [Back to Overview]
   │ Month wise Profit  │
   └────────┬──────────┘
             │
      [Back to Overview]
```

**Navigation buttons found in the workbook:**

| Dashboard | Buttons available |
|---|---|
| **Overview** | → Month wise Sales · → S.W.O.T · → RCA |
| **Month wise Sales** | → Month wise Profit · → Overview |
| **Month wise Profit** | → Overview |
| **RCA** | → Overview |
| **S.W.O.T** | → Overview |

This hub-and-spoke design keeps **Overview** as the central home screen, with every other page offering a one-click way back.

---

## 📄 Page-by-Page Breakdown

### 1. Overview (Home)
<img width="300" height="270" alt="Screenshot 2026-07-16 185111" src="https://github.com/user-attachments/assets/a790e245-d2bc-45cd-91c4-2c612fc1a41e" />



The main landing dashboard, combining KPIs with drill-down visuals.
- **Filters/Slicers:** City, State, Region, Subscription Plan, Financial Year (cascading)
- **Visuals included:**
  - State-wise Sales & Profit
  - Category-wise Sales & Profit
  - Gender-wise Sales & Profit (pie chart)
  - Marketing Channel vs Marketing Spend
- **Navigation:** Links out to Month-wise Sales, S.W.O.T, and RCA

### 2. Month wise Sales
<img width="300" height="270" alt="Screenshot 2026-07-16 185118" src="https://github.com/user-attachments/assets/7fa56626-7d71-4579-acf6-3a0ebc684543" />


Trend view of sales performance over time, with a Forecast Indicator color legend.
- **Navigation:** Jump to Month-wise Profit or back to Overview

### 3. Month wise Profit
<img width="300" height="270" alt="Screenshot 2026-07-16 185125" src="https://github.com/user-attachments/assets/2098a029-04c1-4883-8a48-05f7b929b367" />


Trend view of profit performance over time, with a Forecast Indicator color legend.
- **Navigation:** Back to Overview

### 4. RCA (Root Cause Analysis)
<img width="300" height="270" alt="Screenshot 2026-07-16 185140" src="https://github.com/user-attachments/assets/1e9ad398-f381-4967-b6cc-6087623a613a" />


Diagnostic page for investigating performance drivers/anomalies.
- **Navigation:** Back to Overview

### 5. S.W.O.T
<img width="300" height="270" alt="Screenshot 2026-07-16 185132" src="https://github.com/user-attachments/assets/41cf57fd-e319-474d-9885-946177023bc5" />

Strategic summary page (Strengths, Weaknesses, Opportunities, Threats) for business insight.
- **Navigation:** Back to Overview

---

## 🧮 Key Dataset Fields

The underlying `ClientDataset.csv` is a rich, wide dataset spanning multiple business domains:

**Sales & Financials**
`Sales`, `Profit`, `Profit margin`, `Quantity`, `Discount Percent`, `Forecasted Revenue`, `Forecast Accuracy`, `Refund Amount`

**Customer**
`Customer Id`, `Customer Name`, `Customer Age`, `Gender`, `Customer Type`, `Customer Satisfaction Score`, `Customer Lifetime Value`, `Churn Probability`, `NPS Score`, `Sentiment Score`, `Retention Score`

**Product & Inventory**
`Product Id`, `Product Name`, `Category`, `Sub Category`, `Brand`, `Inventory Level`, `Supplier Name`, `Supplier Rating`, `Warehouse Id`, `Warehouse Capacity`

**Marketing & Engagement**
`Marketing Channel`, `Marketing Spend`, `Campaign ROI`, `App Sessions`, `Session Duration Minutes`, `Bounce Rate`, `Conversion Rate`, `Feature Adoption Rate`, `Social Media Mentions`, `Cart Abandonment Rate`

**Operations & Risk**
`Order Date`, `Delivery Date`, `Delivery Status`, `Delivery Delay Days`, `Return Status`, `Support Ticket Count`, `Bug Reports`, `Risk Level`, `Fraud Risk Score`

**Strategic / Executive**
`Business Unit`, `Strategic Priority`, `Board Meeting Flag`, `Executive Review Flag`, `Decision Recommendation`, `KPI Achievement Percent`, `Operational Efficiency Score`, `ESG Score`, `Carbon Emission Kg`

**AI-Driven Metrics**
`Ai Prediction Confidence`, `Ai Usage Score`, `Forecast Indicator`

**Geography**
`City`, `State`, `Region`, `Pincode`

---

## 🎯 Purpose

This dashboard was built to give both **executives** and **analysts** a single source of truth for client performance — combining a quick-glance overview with dedicated pages for trend analysis, root-cause investigation, and strategic (SWOT) review, all connected through intuitive one-click navigation.

---

## 🚀 How to Use

1. Open `1783959866229_tableau_projectg.twb` in Tableau Desktop (or Tableau Public/Reader).
2. Start on the **Overview** dashboard — use the slicers (City, State, Region, Subscription Plan, Financial Year) to filter the whole view.
3. Use the on-screen navigation buttons to move between Overview → Month-wise Sales → Month-wise Profit, or to jump straight to RCA / S.W.O.T.
4. Click **Overview** on any page to return to the home screen.
5. 

---

## 🛠️ Tech Stack

- **Tableau Desktop** — dashboard design & interactivity
- **CSV** — flat-file client dataset as the data source

---
## 👤 Author ManojKushwaha
 [GitHub](https://github.com/ManojK1104)
