# 🏥 Healthcare Analytics & Demographic Study Dashboard (Excel)

An end-to-end exploratory data analysis and visualization project built in **Microsoft Excel**, analyzing **10,000 adult patient records (2018–2023)** to uncover how medical conditions vary across age groups, gender, admission types, and billing segments.

![Dashboard Preview](assets/dashboard_preview.png)

## 🚀 Project Objective
To transform raw hospital admission records into a structured, insight-driven demographic study—identifying high-risk patient segments, cleaning inconsistent date and categorical formats, and presenting actionable healthcare patterns through an executive Excel dashboard.

## 📊 Key Insights Discovered
* **Age & Gender Segmentation:** Created 6 distinct demographic segments (`Young <35`, `Middle <60`, `Senior <=85` split by `Male` and `Female`) to evaluate condition prevalence across life stages.
* **Asthma in Younger Cohorts:** Asthma is disproportionately prevalent among young adults (`Young-Male` and `Young-Female`) compared to middle-aged and senior groups.
* **Hypertension Peak in Middle Age:** Hypertension is the most common condition overall (2,155 cases) and spikes sharply among middle-aged patients—particularly `Middle-Male`—before tapering in senior years.
* **Obesity Trends:** Obesity peaks in `Middle-Female` patients and declines in senior age buckets.
* **Age-Progressive Conditions:** Both **Arthritis** and **Cancer** show a steady upward trend with age, peaking in the senior demographic (`Senior-Female` and `Senior-Male`).
* **Blood Group Independence:** Cross-tabulation confirmed that blood type has no significant impact on medical condition distribution and was excluded from the final demographic model.

## 🛠️ Data Processing & Workbook Architecture
* **`Raw Data` & `Main Data`:** Standardized admission/discharge dates, cleaned blood group and admission type labels (`Emergency`, `Urgent`, `Elective`), calculated length of stay (`Days of admission`), and engineered `Age_Bucket` and `Demographic Segment` features.
* **Analytical Pivot Sheets (`Data Analysis`, `Admission Type Analysis`, `Billing_Amount_Admission_Type`, `Medical_Condition_Analysis`, `Medical_Condition_Gender`, `Medical_Condition_BG`):** Multi-dimensional breakdowns of patient counts, average billing amounts (~$23,389 mean across valid records), and condition distributions.
* **`Dashboard`:** Executive summary combining demographic comparison tables, visual charts, and segment-level takeaways.

## 💻 Tools Used
* **Microsoft Excel** (Data Cleaning, Date & Text Formulas, Feature Engineering, Pivot Tables, Cross-Tabulation, Dashboard Design)

