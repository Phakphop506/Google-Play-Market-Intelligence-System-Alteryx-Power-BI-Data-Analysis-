# 📱 Google Play Market Intelligence System  
**Data Analytics Project using Alteryx + Power BI**

This project analyzes over **1,000,000+ Google Play Store applications** to uncover insights about market performance, category potential, monetization strategies, and user engagement.  
The analysis supports decisions for **developers, marketers, investors, and product managers.**

---

## 🚀 Project Objectives
- Identify **top-performing & underperforming app categories**
- Compare **Paid vs Free** app rating patterns using statistical tests  
- Detect **outlier apps** using quartile and IQR thresholds  
- Evaluate **engagement metrics** to identify high-retention categories  
- Analyze correlations between **ratings & installs**
- Measure how **update frequency affects user satisfaction**

---

## 🧑‍💻 My Role
- **Data Preparation & Cleaning (Alteryx)**
- **Data Transformation (numeric, text, date)**
- **Statistical Analysis**
- **Workflow Documentation**
- **Collaboration on dashboard design (Power BI)**

---

## 🛠 Tools & Technologies
- **Alteryx Designer** – ETL workflows (S1–S6)
- **Power BI** – Multi-page interactive dashboards
- **Excel** – Opportunity score formulas & QA checks
- **DAX** – Dynamic measures in dashboards
- **Python** (auxiliary cleaning)

---

## 📂 Project Structure
Databid/

│── data_source/

│── Alteryx Workflow/ (S1–S6)

│── output/ (CSV results for dashboard)

│── Databid_Slide.pptx

│── Databid_Report.pdf

│── dashboard/ (Power BI visualization .pbix)

---

## 🔍 Key Analyses (S1–S6 Workflows)

### **S1 – Outlier Detection (IQR Method)**
- Detects top apps in each category using:
  - Q1, Q3 quartiles  
  - Interquartile Range (IQR)
  - Upper threshold for Rating Count  
- Output: *Top_Outlier.csv*

### **S2 – Paid vs Free Rating Significance Test**
- Statistical comparison using:
  - Mean difference  
  - Pooled Standard Error  
  - t-value  
- Output: *Paid_vs_Free_Stats.csv*

### **S3 – Category Opportunity Score**
- Measures future potential using:
  - Avg Rating  
  - Install count  
  - Category Score = Rating / Installs  
- Identified high-potential categories (Arcade, Books & Reference)

### **S4 – Correlation: Rating vs Installs**
- Cleaned and converted text installs (100,000+) → numeric  
- Found strong **positive correlation**

### **S5 – Engagement Score**
- Engagement Score = 0.6 × log(installs/day) + 0.4 × log(ratings/day)  
- Highlighted categories with the highest retention

### **S6 – Update Frequency Analysis**
- Regular updates → Higher ratings  
- Used DaysSinceLastUpdate to classify:
  - Frequent  
  - Infrequent  
- Output supports product maintenance strategy

---

## 📊 Power BI Dashboards
The project contains **3 interactive dashboards**:

### 1. Market Overview Dashboard
- Category market size  
- Average ratings  
- Total app distribution  
- Top-performing categories  

### 2. Product Insight Dashboard
- Engagement vs Target  
- Outlier apps  
- Correlation between rating & installs  
- Update frequency impact  

### 3. Business Opportunities Dashboard
- Free app share  
- Monetization model insights  
- Engagement score overview  
- Category potential ranking

---

## 🧠 Key Insights
- **Frequent updates** strongly correlate with **higher ratings**
- Ratings are a **strong driver of install growth**
- **Free apps dominate the market (95%+)**
- Categories with **high ratings & low competition** provide strategic opportunities
- Engagement-heavy categories include:
  - Simulation  
  - Racing  
  - Role Playing  

---

## 📌 Conclusion
This project demonstrates the full data analytics lifecycle:
- Data collection  
- ETL workflow  
- Statistical testing  
- Visualization  
- Insight communication  

It serves as a decision-making tool for key stakeholders in the mobile app ecosystem.

---

## 🔗 Project Files
| File | Description |
|------|-------------|
| `Databid_Report.pdf` | Full report and methodology |
| `Databid_Slide.pptx` | Presentation slides |
| `*.csv` | Workflow outputs |
| `*.pbix` | Power BI dashboard |

---

## 📬 Contact
**Phakphop Phunphoem**  
Email: gonglolpk@gmail.com  
GitHub: https://github.com/Phakphop506  


