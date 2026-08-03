# Sanitoral Project Dashboard (Tableau)

## Project Overview

The **Sanitoral Project Dashboard** is an interactive business-intelligence solution built with **Tableau Desktop** and **Tableau Prep Builder** as an academic group project. It transforms raw project-management data into insights that let stakeholders monitor project performance, track progress, spot cost variances, and support data-driven decisions.

The project integrates multiple datasets through Tableau Prep, cleans and transforms them, and presents key metrics using interactive visualisations.

---

## Business Objective

Provide management with a centralised dashboard to:

- Monitor project performance across regions
- Compare planned vs. actual project costs
- Track project timelines and milestones
- Analyse project progress by phase
- Identify regions requiring immediate attention
- Support informed project-management decisions

---

## Dashboard Features

- **KPI Dashboard** — high-level overview of project performance
- **Planned vs. Actual Cost Analysis** — budgets against actual spend
- **Regional Cost Variance Analysis** — cost differences across regions
- **Regional Alert Dashboard** — flags regions exceeding performance thresholds
- **Project Timeline (Gantt Chart)** — schedules, durations, and milestones
- **Project Phase Heatmap** — activity across project phases
- **Geographical Map** — project distribution and regional performance

---

## Tools & Technologies

- Tableau Desktop
- Tableau Prep Builder
- Microsoft Excel / CSV
- Git & GitHub

---

## Workflow

```
Raw Project Data
        ↓
Tableau Prep Builder (cleaning & transformation)
        ↓
Prepared Dataset
        ↓
Tableau Desktop
        ↓
Interactive Dashboard
```

---

## Repository Structure

```
Sanitoral_Tableau/
├── Data/
│   ├── Donnees_Sanitoral.xlsx        # original dataset
│   └── Donnees_Sanitoral.csv         # CSV version
│
├── dashboard.twb/
│   ├── Sanitoral_Dashboard_&_worksheets_Harshitharam_&_Saiteja.twbx
│   └── Sanitoral_clean.tfl           # Tableau Prep cleaning flow
│
├── images/
│   ├── Dashboard-1.png
│   ├── Dashboard-2.png
│   └── Dashboard-3.png
│
└── README.md
```

---

## Dashboard Preview

![Dashboard Overview](images/Dashboard-1.png)

![Cost Analysis](images/Dashboard-2.png)

![Project Timeline](images/Dashboard-3.png)

---

## Key Business Insights

The dashboard lets stakeholders:

- Monitor project performance through interactive KPIs
- Compare planned and actual project costs
- Identify cost overruns and regional performance gaps
- Track project timelines and completion progress
- Analyse activity across project phases
- Visualise project distribution geographically

---

## How to Use

1. Clone or download this repository:

```bash
git clone https://github.com/Harshitharam25/Sanitoral_Tableau.git
```

2. Open the `.twbx` file in `dashboard.twb/` using Tableau Desktop or Tableau Public.
3. If prompted, reconnect the workbook to the dataset in the `Data/` folder.
4. Explore the dashboards using the filters and visualisations.

---

## Authors

- **Harshitha Ram**
- **Chiramani Saiteja**

Developed for the Data Visualisation & Business Intelligence course, EDC Paris Business School.
