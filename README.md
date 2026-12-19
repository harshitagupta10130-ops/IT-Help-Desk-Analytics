# IT Help Desk Analytics

**An End-to-End Data Analytics Project Using Python, MySQL & Power BI**

## 1. Project Overview

IT Help Desk Analytics is a data analytics project designed to evaluate IT support operations by analyzing 5,000 support tickets.

The project focuses on identifying ticket trends, measuring resolution efficiency, monitoring SLA compliance, and understanding employee satisfaction.

The objective is to transform raw support ticket data into meaningful business insights that can help organizations improve IT service delivery.

## 2. Dashboard Preview

![IT Help Desk Analytics Dashboard](assets/dashboard.png)

## 3. Key Performance Indicators (KPIs)

| Metric | Result |
|---|---:|
| Total Tickets | 5,000 |
| Closed Tickets | 3,877 |
| Average Resolution Time | 12.30 Hours |
| Average Satisfaction | 4.48 / 5 |
| SLA Compliance | 61.52% |
| Reopen Rate | 4.30% |
| Escalation Rate | 8.02% |

## 4. Tools & Technologies

- **Python:** Data cleaning and exploratory data analysis.
- **Pandas:** Data manipulation and processing.
- **MySQL:** Database management and SQL queries.
- **Power BI:** Interactive dashboard development and visualization.
- **GitHub:** Version control and project documentation.

## 5. Project Workflow

### Phase 1: Data Preparation
- Worked with a dataset containing 5,000 IT support tickets.
- Examined dataset structure and data types.
- Identified missing values and inconsistencies.

### Phase 2: Data Cleaning Using Python
- Handled missing values.
- Checked duplicate records.
- Identified invalid numerical values.
- Checked date inconsistencies.
- Standardized categorical values.
- Exported the cleaned dataset.

### Phase 3: Exploratory Data Analysis (EDA)
Analyzed:
- Ticket distribution by category.
- Monthly ticket trends.
- Average resolution time.
- Customer satisfaction.
- SLA compliance.
- Ticket escalation and reopening patterns.

### Phase 4: SQL Analysis
- Created the `IT_HelpDesk` database.
- Created the `helpdesk_tickets` table.
- Prepared the cleaned CSV for database import.
- SQL data import and analytical queries are being finalized.

### Phase 5: Power BI Dashboard
Developed an interactive dashboard containing:
- KPI cards.
- Monthly ticket volume.
- Tickets by category.
- Average resolution time by category.
- SLA compliance by priority.
- Tickets by support level.
- Customer satisfaction by category.

Interactive filters:
- Department.
- Category.
- Priority.
- Support Level.

## 6. Key Business Insights

1. Network issues represent the largest ticket category, with 897 tickets.
2. Security-related tickets have an average resolution time of approximately 15.37 hours.
3. Critical-priority tickets have the lowest SLA compliance at 48.62%.
4. Overall SLA compliance is 61.52%.

These findings highlight opportunities to improve ticket prioritization, resolution efficiency, and service-level management.

## 7. Project Structure

```text
IT-Help-Desk-Analytics/
│
├── assets/
│   └── dashboard.png
│
├── data/
│   ├── raw/
│   └── processed/
│
├── power bi/
│
├── sql/
│
├── src/
│
├── README.md
└── .gitignore
```

## 8. Project Objective

The main objective is to demonstrate an end-to-end data analytics workflow, starting with raw data preparation and cleaning and progressing through exploratory analysis, database management, and interactive business intelligence reporting.

## 9. Future Improvements

- Complete SQL analysis and database validation.
- Expand agent performance analysis.
- Add more detailed SLA monitoring.
- Develop additional business-focused dashboard insights.

## 10. Author

**Harshita Gupta**

GitHub: [harshitagupta10130-ops](https://github.com/harshitagupta10130-ops)

---

*Developed as a practical Data Analytics portfolio project.*
