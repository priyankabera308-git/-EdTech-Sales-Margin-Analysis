<div align="center">

# 📊 EdTech Sales & Margin Analysis

### An Excel dashboard that shows which courses, centers and learner segments earn the most after marketing cost

![Excel](https://img.shields.io/badge/Tool-Microsoft%20Excel-217346?logo=microsoftexcel&logoColor=white)
![Records](https://img.shields.io/badge/Dataset-150%20enrollments-blue)
![Period](https://img.shields.io/badge/Period-Jan%20to%20Oct%202026-informational)
![Data](https://img.shields.io/badge/Data-Simulated-lightgrey)

</div>

---

## 📑 Contents

1. [Business problem](#-business-problem)
2. [Results at a glance](#-results-at-a-glance)
3. [Dashboard preview](#-dashboard-preview)
4. [Key insights](#-key-insights)
5. [Dataset and metric definitions](#-dataset-and-metric-definitions)
6. [Workbook structure](#-workbook-structure)
7. [Skills demonstrated](#-skills-demonstrated)
8. [How to open the project](#-how-to-open-the-project)
9. [Limitations](#-limitations)
10. [About the author](#-about-the-author)

---

## 🎯 Business problem

An IT and vocational training institute can look healthy when enrollment counts rise. Enrollment counts alone do not show what each admission earns after the cost of winning it.

Management needs to know:

- Which **course track** brings in the most net revenue, and which keeps the highest margin?
- How do the **Behala**, **Satgram**, **Corporate** and **Online** channels compare?
- Which **learner segments** (Student, Professional, Alumni) are the most expensive to acquire?
- How does net revenue move **month by month**?

This project answers those questions with a single-page Excel dashboard built on a 150-record enrollment dataset.

---

## 🚀 Results at a glance

| KPI | Value |
|---|---|
| Total enrollments | **150** |
| Gross revenue (course fees) | **₹3,228,566** |
| Marketing cost | **₹340,083** |
| Net revenue | **₹2,888,484** |
| Average margin (mean of per-enrollment margins, as shown on the dashboard) | **87.5%** |
| Overall margin (total net revenue ÷ total gross revenue) | **89.5%** |
| Marketing cost as a share of gross revenue | **10.5%** |

> Figures come from the simulated dataset in the `Raw Data` sheet. Currency is shown as ₹ for readability.

---

## 🖼️ Dashboard preview

**Executive dashboard**

<img width="943" height="374" alt="Executive dashboard showing four KPI cards, net revenue by course track and a monthly revenue trend" src="https://github.com/user-attachments/assets/2136ac1a-7480-4ea5-bc20-9638d27ad06a" />

**Raw data**

<img width="959" height="398" alt="Raw enrollment data with course, center, segment, fee, marketing cost, net revenue and margin" src="https://github.com/user-attachments/assets/64a8901c-40d9-4131-9269-f2a95fa44173" />

---

## 💡 Key insights

These findings are calculated from the `Raw Data` sheet.

| # | Finding | Evidence |
|---|---|---|
| 1 | **GST & Tally is the largest revenue driver.** | ₹940,499 net revenue from 51 enrollments, about 33% of all net revenue. |
| 2 | **Data Analytics has the highest average fee but the lowest net revenue.** | Average fee ₹22,825 against ₹610,707 net revenue, because it has only 30 enrollments. |
| 3 | **Margins are tight across course tracks.** | Track margins range from 89.1% to 90.5%. UI/UX Design is highest at 90.5%. |
| 4 | **Satgram is the most efficient center.** | Highest margin (91.5%) and lowest marketing cost per enrollment (₹1,846). |
| 5 | **Corporate and Online cost the most to acquire.** | Marketing is 12.5% of gross revenue for Corporate and 11.7% for Online, against 8.5% to 9.7% for Behala and Satgram. |
| 6 | **Behala earns the most net revenue.** | ₹798,171 from 39 enrollments. |
| 7 | **Alumni enrollments cost the most to acquire.** | Marketing is 12.2% of gross revenue, against 9.5% for Professionals. |
| 8 | **Revenue is uneven through the year.** | August peaks at ₹398,699 net revenue (22 enrollments). April is lowest at ₹171,794 (11 enrollments). October covers data only up to 23 Oct. |

**Suggested business actions from the data**

- Review marketing spend on the Corporate and Online channels, where acquisition cost takes the largest share of fees.
- Study what Satgram does differently, since it combines the lowest acquisition cost with the highest margin.
- Look at why April and June have the weakest margins (85.6% and 85.3%) and the lowest average fees.

---

## 🗂️ Dataset and metric definitions

The dataset is **simulated** and has **150 enrollment records** from 2 Jan 2026 to 23 Oct 2026.

| Column | Type | Description |
|---|---|---|
| `Enrollment_ID` | Text | Unique enrollment code (for example `ENR-1048`) |
| `Date` | Date | Enrollment date |
| `Course_Track` | Category | Data Analytics, UI/UX Design, Web Dev Courses, GST & Tally |
| `Center` | Category | Behala, Satgram, Corporate, Online |
| `Segment` | Category | Student, Professional, Alumni |
| `Course_Fee` | Number | Gross fee for the enrollment |
| `Marketing_Cost` | Number | Marketing cost attributed to the enrollment |
| `Net_Revenue` | Number | `Course_Fee − Marketing_Cost` |
| `Margin` | Ratio | `Net_Revenue ÷ Course_Fee` |
| `Month` | Text | Enrollment month in `YYYY-MM` form |

**Note on "margin":** it measures how much of each fee is left after marketing cost. It does not include delivery, staff, rent or other operating costs, so it is not a full profit margin.

---

## 🧱 Workbook structure

`Data_Analytics_Portfolio_Dashboard.xlsx` has three sheets:

| Sheet | Purpose |
|---|---|
| `Dashboard` | Four KPI cards (enrollments, gross revenue, net revenue, average margin), a bar chart of net revenue by course track and a line chart of monthly net revenue |
| `Analysis_Hidden` | Supporting summary tables that feed the two charts |
| `Raw Data` | The 150-row enrollment dataset described above |

---

## 🛠️ Skills demonstrated

| Skill | How it appears in this project |
|---|---|
| Business problem framing | Turned management questions about growth quality into measurable metrics |
| Metric design | Defined net revenue, margin and marketing share, and kept the definitions documented |
| Data structuring | Organized a 150-row transactional dataset with consistent categories and derived fields |
| Aggregation | Built summary tables by course track and by month to feed the visuals |
| Data visualization | Created KPI cards, a bar chart and a line chart on a single dashboard sheet |
| Insight communication | Turned the numbers into findings and recommended actions for management |
| Tool | Microsoft Excel |

---

## ▶️ How to open the project

1. Clone this repository or download `Data_Analytics_Portfolio_Dashboard.xlsx`.
2. Open the file in Microsoft Excel (2016 or newer).
3. Start on the **Dashboard** sheet for the KPIs and charts.
4. Open **Raw Data** to see the full dataset and **Analysis_Hidden** to see the summary tables behind the charts.

---

## ⚠️ Limitations

- The data is **simulated** for portfolio purposes. It does not describe the real results of any institute.
- Margin excludes delivery and operating costs, as explained above.
- The dataset has no discount column, so the effect of discounting on margin is not analyzed.
- The summary tables and KPI cards hold fixed values. They do not update if the raw data changes.

---

## 👤 About the author

**Priyanka Bera** is a Data Analytics student in Kolkata who builds industry-ready projects with Python, SQL and Power BI. He turns raw data into clear business insights and is **open to Data Analyst and Business Intelligence roles**.



---

<div align="center">

If you found this project useful, consider giving it a ⭐

</div>
