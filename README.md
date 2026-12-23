# Bengaluru Commute Reliability Logger

A web-based tool that helps Bengaluru commuters log daily trips and measure how reliable their routes, transport modes, and departure windows actually are—not just what a map predicts right now.

🔗 **Live Demo:** `https://<your-username>.github.io/commute-reliability-logger/`

---

## 📌 Problem Statement
Navigation apps show estimated travel time for *right now*, but daily commuters need to know which route, mode (BMTC Bus, Namma Metro, Auto/Cab, or Bike), and departure window consistently gets them to work or college on time.

## ✨ Core Features
- **Quick Trip Logger:** Log transport mode, Bengaluru corridor, departure slot, expected vs. actual travel time, and delay reason.
- **Automatic Delay Classification:** Calculates `Delay = Actual - Expected` and classifies each trip as:
  - **On Time:** `<= 5 mins`
  - **Moderate:** `6–15 mins`
  - **Severe:** `> 15 mins`
- **Reliability Insights:** Automatically identifies the **Best Departure Window**, **Most Reliable Mode**, and **Overall Average Delay**.
- **Interactive Chart:** Displays a live bar chart (using Chart.js) of average delay by departure slot.
- **Data Persistence:** Uses `localStorage` so logged trips stay saved across browser refreshes, pre-loaded with 12 realistic Bengaluru sample trips.

---

## 📂 Project Structure
```text
commute-reliability-logger/
├── index.html          # Main web app + Chart.js dashboard
├── database/
│   ├── schema.sql      # Normalized MySQL schema + sample Bengaluru logs
│   └── queries.sql     # Analytics queries (GROUP BY, CASE WHEN, AVG, Subqueries)
├── testing/
│   └── test_cases.csv  # Positive, negative & boundary test cases
└── README.md           # Project overview + Live Demo link
