# 📊 HR Analytics Dashboard — Power BI

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)

> A dark-themed, interactive Human Resources Analytics Dashboard built in Power BI to help organizations monitor, analyze, and reduce employee attrition through data-driven insights.

---

## 🖥️ Dashboard Preview

![HR Analytics Dashboard](screenshots/dashboard_preview.png)

> If the preview doesn’t render, save the dashboard screenshot as `screenshots/dashboard_preview.png`.

---

## 📌 Project Overview

This dashboard provides a full 360° view of employee attrition across a workforce of **1,470 employees**. It enables HR teams and business leaders to identify attrition patterns across departments, job roles, age groups, salary slabs, education fields, and years of service — all in one place.

The dashboard supports **department-level filtering** across:
- Human Resources
- Research & Development
- Sales

---

## 📈 Key KPI Metrics

| Metric | Value |
|---|---|
| 👥 Total Employees | 1,470 |
| 📉 Total Attrition | 237 |
| 📊 Attrition Rate | 16.1% |
| 🎂 Average Age | 37 |
| 💰 Average Salary | 6.5K |
| 📅 Average Tenure | 7 Years |
| 🔵 Male Attrition | 150 |
| 🩷 Female Attrition | 87 |

---

## 📊 Dashboard Visuals

### 1. 🔵 Attrition by Age Group *(Bar Chart)*
Highlights which age brackets are most vulnerable to attrition:

| Age Group | Attrition Count |
|---|---|
| 26–35 | 116 *(highest)* |
| 18–25 | 44 |
| 36–45 | 43 |
| 46–55 | 26 |
| 55+ | 8 |

### 2. 📋 Attrition by Job Role & Satisfaction Level *(Matrix Table)*
Cross-tabulates job roles against satisfaction scores (1–4), revealing which roles have the most disengaged employees leaving:

| Job Role | 1 | 2 | 3 | 4 | Total |
|---|---|---|---|---|---|
| Healthcare Representative | 2 | 2 | 1 | 4 | 9 |
| Human Resources | 5 | 2 | 3 | 2 | 12 |
| Laboratory Technician | 20 | 8 | 21 | 13 | **62** |
| Manager | 1 | 2 | 1 | 1 | 5 |
| Manufacturing Director | 2 | 2 | 4 | 2 | 10 |
| Research Director | 0 | 1 | 1 | 0 | 2 |
| Research Scientist | 13 | 10 | 15 | 9 | 47 |
| Sales Executive | 16 | 9 | 18 | 14 | **57** |
| Sales Representative | 7 | 10 | 9 | 7 | 33 |
| **Total** | **66** | **46** | **73** | **52** | **237** |

### 3. 🍩 Attrition by Education Field *(Donut Chart)*

| Education Field | Attrition % |
|---|---|
| Life Sciences | 38% |
| Medical | 27% |
| Marketing | 15% |
| Technical Degree | 14% |
| Other | 5% |
| Human Resources | 3% |

### 4. 📉 Attrition by Years at Company *(Line/Area Chart)*
Tracks attrition over years of service — reveals critical drop-off points:
- Year 0 → 16
- **Year 1 → 59 (peak)**
- Year 5 → 21
- Year 10 → 18
- Year 12 → 2

### 5. 💵 Attrition by Salary Slab *(Column Chart)*

| Salary Range | Attrition Count |
|---|---|
| Upto 5K | **163** |
| 5K – 10K | 49 |
| 10K – 15K | 20 |
| 15K+ | 5 |

### 6. 🏢 Attrition by Job Role *(Horizontal Bar Chart)*

| Job Role | Count |
|---|---|
| Laboratory Technician | 62 |
| Sales Executive | 57 |
| Research Scientist | 47 |
| Sales Representative | 33 |
| Human Resources | 12 |

---

## 💡 Key Insights

- **Year 1 is the danger zone** — 59 employees leave within their first year, signaling onboarding, expectation, or culture-fit issues.
- **Low earners leave most** — 69% of all attrition comes from employees earning under 5K. Compensation strategy needs urgent review.
- **Prime-age workforce at risk** — The 26–35 age group accounts for ~49% of total attrition, representing a significant loss of productive talent.
- **Laboratory Technicians and Sales Executives** are the two most affected roles and need targeted retention programs.
- **STEM-educated employees leave the most** — Life Sciences (38%) and Medical (27%) graduates dominate attrition, likely due to high external market demand.
- **Gender gap** — Male attrition (150) is nearly double female attrition (87), suggesting role or workplace experience differences worth exploring.
- **Satisfaction level 3 drives the most exits** — 73 out of 237 departures came from employees with satisfaction score 3, meaning even moderately satisfied employees leave.

---

## 🗂️ File Structure

```
HR-Analytics-Dashboard/
│
├── HR_Analytics.pbix            # Main Power BI dashboard file
├── HR_Analytics_Data.csv        # Source HR dataset
├── README.md                    # Project documentation
└── screenshots/
    └── dashboard_preview.png    # Dashboard screenshot
```

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Power BI Desktop | Dashboard design & publishing |
| DAX | Custom KPI measures & calculations |
| Power Query (M) | Data transformation & cleaning |
| CSV / Excel | Raw data source |

---

## 🚀 Getting Started

### Prerequisites
- [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free)

### Steps

1. Clone or download this repository:
   ```bash
   git clone https://github.com/your-username/hr-analytics-dashboard.git
   ```

2. Open `HR_Analytics.pbix` in **Power BI Desktop**.

3. If prompted, update the data source path to point to `HR_Analytics_Data.csv`:
   - Go to **Home → Transform Data → Data Source Settings**
   - Update the file path

4. Click **Refresh** to load the latest data.

5. Use the department buttons (**Human Resources**, **Research & Development**, **Sales**) to filter the dashboard.

---

## 📋 Dataset Columns

| Column | Description |
|---|---|
| `EmployeeID` | Unique employee identifier |
| `Age` | Employee age |
| `Gender` | Male / Female |
| `Department` | HR / R&D / Sales |
| `JobRole` | Specific job function |
| `JobLevel` | Seniority level (1–5) |
| `JobSatisfaction` | Satisfaction score (1–4) |
| `MonthlyIncome` | Monthly salary |
| `SalarySlab` | Salary bracket category |
| `YearsAtCompany` | Tenure in years |
| `Attrition` | Yes / No |
| `EducationField` | Field of education |
| `Education` | Education level (1–5) |
| `EnvironmentSatisfaction` | Workplace environment score |
| `WorkLifeBalance` | Work-life balance score |

---

## 🎯 Use Cases

- HR teams monitoring workforce health and flagging at-risk departments
- Management building retention strategies based on salary and role data
- Data analysts studying attrition patterns for predictive modeling
- Students and professionals building a Power BI portfolio project

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/new-chart`)
3. Commit your changes (`git commit -m 'Add new chart'`)
4. Push to the branch (`git push origin feature/new-chart`)
5. Open a Pull Request

---

## 📬 Contact

Feel free to raise an issue or reach out for collaboration.

---


> *Built with Power BI · Dark Theme · Data-Driven HR Decision Making*