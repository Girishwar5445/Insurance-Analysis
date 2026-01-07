# Insurance Analysis & Customer Sentiment Dashboard

## 📊 Dashboard Preview
<img width="1318" height="809" alt="Insurance Dashboard Preview" src="https://github.com/user-attachments/assets/1f8a42f2-d7c8-4a63-9ef2-6d306ef5f4d4" />

---

## 📝 Project Overview
This project provides a comprehensive analysis of insurance data, focusing on financial performance and customer feedback. By merging policy metrics with raw customer sentiment, the dashboard identifies key service gaps and opportunities for premium optimization across different insurance types (Travel, Health, Auto, Life, and Home).

## 🔍 Key Insights
* **Financial Summary**: The portfolio manages **$5.88M in total Premiums** with a high concentration in **Travel insurance ($2.5M)**.
* **Claims Overview**: Total claims amount to **$16.91M**, with detailed tracking across "Pending," "Rejected," and "Settled" statuses.
* **Demographics**: Claims activity is highest among the **Adult** age group, followed by a significant drop-off for "Young Adults".
* **Customer Sentiment**: Based on the analysis of `Insurance+Customer+Feedback.csv`:
    * [cite_start]**Strengths**: Positive feedback regarding "friendly and knowledgeable staff" and "smooth renewal processes"[cite: 1, 2].
    * [cite_start]**Pain Points**: Specific complaints regarding "long wait times on the phone" and "unclear policy terms"[cite: 1, 2].

## 🛠️ Technical Skills Demonstrated
* [cite_start]**Data Cleaning & Transformation**: Handled raw CSV feedback data, including removing duplicates and standardizing text for sentiment analysis[cite: 2].
* **Advanced Visualization**: Developed interactive charts including a **Premium by Type** bar chart, **Active/Inactive** status donut chart, and a **Claim Amount by Age Group** area chart.
* **Version Control**: Utilized the **Power BI Project (.pbip)** format to maintain clean, professional file structures for GitHub hosting.

## 📂 Repository Structure
* [cite_start]**/Data**: Contains the raw `Insurance+Customer+Feedback.xlsx - Sheet1.csv` file[cite: 2].
* **Insurance Project.Report/**: Contains the visual layout and report metadata.
* **Insurance Project.SemanticModel/**: Contains the data transformation logic, relationships, and DAX measures.
* **Insurance Project.pbip**: The project header file to open the report in Power BI Desktop.
