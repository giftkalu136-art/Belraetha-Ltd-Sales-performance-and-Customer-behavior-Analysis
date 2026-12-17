# Belraetha-Ltd-Sales-performance-and-Customer-behavior-Analysis

## 📋 Project Overview

This repository contains a sales analysis for **Tech Properties**, a real estate company that sells land and property across Nigeria. The project looks at lead-to-sale conversion in August 2023 after a reported drop in sales, and tries to find the patterns and anomalies behind it.

* **Objective:** Find the factors that drive conversion rate (CR) and recommend ways to grow sales.
* **Dataset:** `sales_dataset.xlsx`, covering leads and paid sales from August 1 to August 31, 2023.
* **Key Focus Areas:** Conversion by week, location, product type, client gender, inspection attendance and salesperson.

**Headline result:** 225 leads produced 100 paid sales, a **44.44% conversion rate**. Conversion is strong but volume is low, so the main challenge looks like lead generation, not closing deals.

---

## 🛠️ Tools & Technologies

* **Analysis:** Microsoft Excel (PivotTables, correlation analysis)
* **Data Cleaning:** Power Query
* **Visualization:** Excel dashboard screenshots
* **Version Control:** Git & GitHub

---

## 🧹 Data Preparation

* Added the missing **sales status** and **week of month** columns.
* Removed the client phone number column because it was incorrect and not relevant.
* Corrected `PH` to `Port Harcourt` in the state column.

![Data cleaning 1](images/data_cleaning_1.png)
![Data cleaning 2](images/data_cleaning_2.png)

---

## 🔍 Analysis & Key Findings

### Finding 1: Overall Conversion

Of 225 leads in August, 100 became paid sales, a conversion rate of **44.44%**. This is higher than the real estate industry average. The total sales volume is still low.

![Lead funnel](images/01_lead_funnel.png)
![Conversion rate](images/01_conversion_rate.png)

---

### Finding 2: Salesperson Performance

Conversion rates vary widely across the sales team. This points to a need for peer learning and coaching.

| Salesperson | Paid Clients | Total Leads | Conversion Rate |
|---|---|---|---|
| Ngozi | 15 | 21 | 71.4% |
| Funmi | 28 | 49 | 57.1% |
| Chukwudi | 18 | 43 | 41.9% |
| Chioma | 20 | 48 | 41.7% |
| Olumide | 14 | 42 | 33.3% |
| Ahmed | 5 | 22 | 22.7% |

---

### Finding 3: Client Gender

Male clients converted at **72.3%** (73 paid from 101 leads) and female clients at **21.8%** (27 paid from 124 leads). The current sales approach may resonate more with male prospects.

![Gender conversion](images/03_gender.png)

---

### Finding 4: Inspections

Clients who attended an inspection converted at **54.97%**, compared with **11.11%** for those who did not.

| Inspection Status | Total Leads | Paid Sales | Conversion Rate |
|---|---|---|---|
| No | 54 | 6 | 11.11% |
| Yes | 171 | 94 | 54.97% |

![Inspection conversion](images/04_inspection.png)

---

### Finding 5: Location

| State | Paid Clients | Total Leads | Conversion Rate |
|---|---|---|---|
| Lagos | 67 | 132 | 50.76% |
| Port Harcourt | 33 | 93 | 35.48% |

---

### Finding 6: Product Type

| Product | Clients | Paid Sales | Conversion Rate |
|---|---|---|---|
| Residential | 99 | 64 | 64.65% |
| Commercial | 104 | 36 | 34.62% |
| Industrial | 22 | 0 | 0% |

Residential has the best product-market fit. Industrial had no conversions.

---

### Finding 7: Weekly Trend

Week 1 had the highest conversion rate (51.7%), and later weeks were lower. The report also flags a **0% conversion rate for every salesperson in Week 4**, which needs investigation.

![Weekly performance](images/07_weekly_performance.png)

---

### Secondary Analysis: Correlation with Conversion Rate

| Factor | Correlation with CR |
|---|---|
| Inspection attended | +0.88 |
| Male clients | +0.89 |
| Female clients | -0.89 |
| Residential | +0.77 |
| Commercial | -0.60 |
| Industrial | -0.67 |

---

## 💡 Recommendations

1. **Confirm the data.** Verify June and July data with the Senior Business Analyst and set sales benchmarks.
2. **Grow lead volume** through digital marketing, partnerships and referrals.
3. **Push inspections** with flexible scheduling, pre-inspection materials and virtual tours.
4. **Tailor the approach for female clients,** and have strong performers share what works.
5. **Replicate Lagos's practices** in Port Harcourt.
6. **Focus on residential,** improve commercial, and review whether industrial is viable.
7. **Coach lower performers** (Ahmed, Olumide) and have top performers (Funmi, Ngozi) mentor the team.
8. **Investigate the Week 4 anomaly** for operational or data-recording issues.

---

## ⚠️ Limitations

* Only August 2023 data was available, so no true month-over-month comparison is possible.
* The dataset has no marketing, economic or competitor context.
* There is no price column, so revenue is assumed to be one unit per paid sale.

---

## 🚀 How to Explore the Analysis

1. Clone this repository:
   ```bash
   git clone https://github.com/your-username/your-repo-name.git
   ```

2. Open `sales_dataset.xlsx` in Excel.

3. Review the Power Query steps and PivotTables, or read the full write-up in `report_for_tech_properties.docx`.

---

## 📂 Repository Structure

```text
├── images/
│   ├── data_cleaning_1.png
│   ├── data_cleaning_2.png
│   ├── 01_lead_funnel.png
│   ├── 01_conversion_rate.png
│   ├── 03_gender.png
│   ├── 04_inspection.png
│   └── 07_weekly_performance.png
├── sales_dataset.xlsx
├── report_for_tech_properties.docx
└── README.md
```
