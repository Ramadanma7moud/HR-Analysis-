# 📊 HR Analytics Dashboard Suite

An interactive **Power BI** dashboard for HR analytics, covering employee performance, turnover & retention, and salary & compensation analysis.

---

## 🖼️ Overview

The file is a Power BI report (`.pbix`) containing **3 main dashboard pages**:

### 1️⃣ HR Analytics & Performance Dashboard
A general overview of employee performance, including:
- KPI cards: Total Employees, Total Salary, Total Managers
- Employee distribution by Department (Column Chart)
- Distribution by Gender (Donut Chart)
- Detailed employee table
- Additional Clustered Column chart for comparison
- 
- <img width="1319" height="742" alt="Screenshot 2026-08-03 193912" src="https://github.com/user-attachments/assets/8916df11-3a75-4ce4-9fa3-75ba18d9e5af" />


### 2️⃣ Employee Turnover & Retention Dashboard
A dashboard for analyzing employee turnover and retention:
- KPI cards: Active Employees and Terminated Employees
- Time trend (Line Chart) of employee count over the years
- Department comparisons (Clustered Bar Chart)
- Distribution by termination type (Donut Chart)

<img width="1335" height="742" alt="Screenshot 2026-08-03 193938" src="https://github.com/user-attachments/assets/2c89a097-96a2-4f16-9459-8136f275f07c" />


### 3️⃣ Salary & Compensation Analysis Dashboard
A dashboard for analyzing salaries and compensation:
- KPI cards: Average Salary, Max Salary, Min Salary
- Scatter chart to analyze the relationship between salary and other variables (e.g., performance rating)
- Salary comparison by Department / Job Title (Clustered Bar Chart)
- Slicer for filtering data (by year/department)

<img width="1303" height="754" alt="Screenshot 2026-08-03 193955" src="https://github.com/user-attachments/assets/fedae0ff-00d5-4778-a08d-492613000796" />


---

## 🗂️ Data Model

The report is built on a single data table (`dataset`) with the following fields:

| Field | Description |
|---|---|
| `Employee_ID` | Employee identification number |
| `Full Name` | Employee name |
| `Department` | Department |
| `Job Title` | Job title |
| `Gender` | Gender |
| `City` | City |
| `Education Level` | Education level |
| `Salary` | Salary |
| `Performance Rating` | Performance rating |
| `YEAR` | Year |
| `Active Employees` / `Terminated Employees` | Employee status (active / terminated) |

---

## 🛠️ Tools Used

- **Power BI Desktop** (built with a Power BI Service release - July 2026)
- Theme: `Warm Clay` (custom color theme)
- Dynamic data source via Power Query

---

## 🚀 How to Use

1. Download [Power BI Desktop](https://www.microsoft.com/download/details.aspx?id=58494) (free).
2. Open the `HR_Analytics_Dashboard_Suite.pbix` file.
3. If prompted to update the data source, connect the file to your own data source (Excel/CSV/Database) using the same column names listed above.
4. Click **Refresh** to update the data.

---

## 📁 Repository Contents

```
├── HR_Analytics_Dashboard_Suite.pbix   # Main Power BI file
└── README.md                            # This file
```

---

