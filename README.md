# Financial Consumer Complaints Dashboard

**SQL and Google Looker Studio analysis of 555,957 US consumer financial complaints**

[View Live Dashboard](https://datastudio.google.com/reporting/d87dd69a-cdf4-4906-b71b-9a6919139574) · [Data Source (Google Sheets)](https://docs.google.com/spreadsheets/d/1VPGT66RaCOeEtF8SpzJMBIe3YiwZYt1JdlFeCwS0Z_o/edit?usp=sharing)

---

## Business Problem

Financial regulators and consumer protection bodies receive hundreds of thousands of complaints each year about banking and financial products. Without structured analysis, it is difficult to identify which products generate the most consumer harm, which companies have the worst resolution records, or how complaint volumes are trending over time.

This project answers four core questions:
- Which financial products generate the most consumer complaints?
- Which companies receive the highest complaint volumes?
- How effectively are companies resolving complaints in a timely manner?
- How have complaint volumes changed from 2011 to 2016?

---

## Dashboard

![Financial Consumer Complaints Dashboard](<img width="826" height="625" alt="dashboard" src="https://github.com/user-attachments/assets/cb0d8bda-aca6-4528-8057-28e1aef3ae3d" />)

### Filters Available
- **Year** — filter complaint data by year (2011–2016)
- **Product** — isolate a specific financial product category
- **Company** — focus on a specific financial institution

---

## Key Findings

| Finding | Detail |
|---|---|
| **Top complaint product** | Mortgage (190,000+ complaints) — nearly double the next highest category |
| **Highest complaint company** | Bank of America (~50,000 complaints), ahead of Wells Fargo and JPMorgan Chase |
| **Timely response rate** | 97.5% of complaints received a timely company response |
| **Complaint trend** | Volumes grew from 2011, peaked in 2015, then declined in 2016 |
| **Highest dispute rate** | Mortgage and Consumer Loan products show the highest consumer dispute rates (~20–22%) |

---

## Skills Demonstrated

| Skill | Applied |
|---|---|
| **SQL** | Wrote 5 queries using GROUP BY, COUNT, CASE WHEN, SUBSTR, subqueries, and ROUND to aggregate 555,957 rows into summary tables |
| **Data Cleaning** | Identified and resolved column name mismatches during CSV import; handled NULL values in date fields |
| **Data Analysis** | Identified complaint volume drivers, response rate patterns, and dispute trends across products and companies |
| **Data Visualisation** | Built a 5-chart dashboard in Google Looker Studio with KPI cards, bar charts, line chart, and interactive filters |
| **Data Storytelling** | Structured findings to answer a clear business question with source attribution |
| **GitHub** | Version-controlled project documentation and assets |

---

## Tools & Technologies

- **SQL** — DB Browser for SQLite
- **Data Storage** — Google Sheets
- **Visualisation** — Google Looker Studio
- **Version Control** — GitHub

---

## Dataset

**Source:** Consumer Financial Protection Bureau (CFPB) Consumer Complaint Database  
**Rows:** 555,957 complaints  
**Period:** 2011–2016  
**Available via:** [Kaggle](https://www.kaggle.com/datasets/cfpb/us-consumer-finance-complaints) · [consumerfinance.gov](https://www.consumerfinance.gov/data-research/consumer-complaints/)

---

*Analysis by Kgomotso Chauke · November 2026*
