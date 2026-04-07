# 🦠 Covid-19 Global Analytics Dashboard

An interactive **Excel-based dashboard** providing comprehensive global analytics on Covid-19 cases, deaths, recoveries, and vaccinations across 5 countries from 2020–2021.

![Covid-19 Dashboard Preview](dashboard.png)

---

## 📊 Overview

This dashboard was built entirely in **Microsoft Excel** using Pivot Tables, slicers, and charts to deliver a dynamic, filterable view of Covid-19 data. It tracks pandemic trends across **Brazil, Germany, India, UK, and USA** at country, state, and city level granularity.

---

## ✨ Features

- **KPI Summary Cards** — Instant view of Total Cases, Deaths, Recoveries, Vaccinations, Death Rate, and Recovery Rate
- **Country Death Rate Donut Chart** — Visual breakdown of mortality share per country
- **New Cases Over Time** — Monthly trend line chart per country across 2020–2021
- **Vaccination Trend** — Monthly vaccine dose distribution by country
- **Cases by Country** — Comparative bar chart of Total Cases, Deaths, and Recoveries
- **Recovery Comparison** — Ranked horizontal bar chart by total recoveries
- **Interactive Filters** — Slicers for Country, State, City, Year, and Month

---

## 🗂️ File Structure

```
Covid_19_dashboard.xlsx
├── Covid19          # Raw dataset (10,000 records)
├── Pivot Tables     # Aggregation and calculation layer
└── Dashboard        # Interactive visual dashboard
```

---

## 📁 Dataset

| Column | Description |
|---|---|
| `RecordID` | Unique record identifier |
| `Country` | Country name (Brazil, Germany, India, UK, USA) |
| `State` | Sub-national region / state |
| `City` | City-level location |
| `ReportDate` | Date of the report (Jan 2020 – Dec 2021) |
| `NewCases` | New Covid-19 cases reported on that date |
| `NewDeaths` | New deaths reported on that date |
| `NewRecoveries` | New recoveries reported on that date |
| `TotalCases` | Cumulative total cases |
| `TotalDeaths` | Cumulative total deaths |
| `TotalRecovered` | Cumulative total recoveries |
| `TestConducted` | Number of tests conducted |
| `VaccineDoses` | Number of vaccine doses administered |
| `Population` | Country population |

**Total Records:** 10,000 rows across 5 countries, 2020–2021

---

## 📈 Key Metrics (All-time)

| Metric | Value |
|---|---|
| Total Cases | 4,985,313,625 |
| Total Deaths | 248,618,583 |
| Total Recovered | 4,484,542,148 |
| Vaccinated | 100,578,720 |
| Death Rate | 4.99% |
| Recovery Rate | 89.96% |

---

## 🌍 Countries Covered

| Country | Death Rate Share |
|---|---|
| India | 20.39% |
| Germany | 20.17% |
| Brazil | 20.09% |
| USA | 20.07% |
| UK | 19.28% |

---

## 🚀 Getting Started

### Prerequisites

- Microsoft Excel 2016 or later (recommended for full slicer and Pivot Table support)
- Excel for Mac or Excel Online may have limited slicer functionality

### Usage

1. **Download** `Covid_19_dashboard.xlsx`
2. **Open** the file in Microsoft Excel
3. Navigate to the **Dashboard** sheet
4. Use the **Country**, **State**, **City**, **Year**, and **Month** slicers on the left and top to filter the data
5. All charts and KPI cards will update dynamically based on your selections

---

## 🛠️ Built With

- **Microsoft Excel** — Pivot Tables, Pivot Charts, Slicers, Conditional Formatting
- **Data Visualization** — Line charts, Donut chart, Bar charts, KPI cards
- **Dashboard Design** — Dark-themed UI with color-coded metrics

---

## 📌 Notes

- The dataset is synthetic/simulated for analytical and portfolio demonstration purposes
- Dates span **January 2020 to December 2021**
- Filtering by Year (2020 / 2021) and individual months is supported via slicers

---

## 📄 License

This project is open for personal and educational use. Feel free to fork, modify, and build upon it.

---

## 🙋 Author

Built with ❤️ using Excel. Contributions and feedback are welcome!