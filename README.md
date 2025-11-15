# 📱 Google Play Market Intelligence System
Data-driven analysis of Google Play Store applications using **Alteryx** for data preparation and **Power BI** for dashboard visualization.  
This project transforms raw app-store data into actionable insights for developers, marketers, and business strategists.

---

## 🧑‍💻 Project Role (My Contribution)
I contributed to the following key areas:

- **Data Preparation (Alteryx Workflows)**
- **Data Cleaning & Transformation**
- **Statistical Analysis & Insight Extraction**
- **Documentation of workflow, scenarios, and business impact**
- **Dashboard interpretation and validation**

---

## 📊 Project Overview
This project analyzes **1 million+ Google Play apps** to understand market performance, growth opportunities, and user behavior.

The analysis answers strategic business questions such as:

- Which app categories have the **highest market potential**?
- Do **frequent updates** correlate with better ratings?
- Do **paid apps** have higher average ratings than free apps?
- Which categories show **high engagement** and strong user retention?
- Which apps are **outliers** and perform significantly above category norms?

---

## 🏗️ Tools & Technologies
| Task | Tools Used |
|------|------------|
| Data Cleaning & Prep | **Alteryx Designer** |
| Statistical Analysis | Alteryx, Excel |
| Data Visualization | **Power BI** |
| Documentation | Word, PDF |
| Dataset Source | Kaggle (Google Play Store Apps) |

Dataset:  
https://www.kaggle.com/datasets/gauthamp10/google-playstore-apps

---

## 🔧 Alteryx Workflows (6 Scenarios)
We built **six workflow pipelines** to analyze different business questions.

### **1️⃣ Identifying Outlier Apps by Category**
- Detects apps with exceptionally high rating counts.
- Uses IQR thresholding and quartile scoring.
- Output: `Top_Outlier.csv`

### **2️⃣ Paid vs Free App Rating Analysis**
- Compares mean ratings of paid vs free apps.
- Includes full dataset and equal-sample t-test comparison.
- Output: `PaidFree_Comparison.csv`

### **3️⃣ Category Growth Potential**
- Finds categories with **high rating + low competition**.
- Computes custom “Opportunity Score”.
- Output: `Category_Opportunity.csv`

### **4️⃣ Rating vs Install Correlation**
- Determines whether higher ratings result in more installs.
- Output: `Rating_Install_Relationship.csv`

### **5️⃣ Engagement Score by Category**
- Combines installs/day and ratings/day.
- Outputs weighted engagement indexes.
- Output: `Engagement_Score.csv`

### **6️⃣ Update Frequency Impact**
- Compares apps updated recently vs rarely.
- Shows rating differences based on update recency.
- Output: `UpdateFrequency_Rating.csv`

---

## 📈 Power BI Dashboard (3 Pages)

### **📌 1. Market Overview**
- Total apps analyzed
- Category market size
- Average ratings by category
- Popular categories (Top 5)

### **📌 2. Product Insight**
- User engagement vs goal benchmarks
- Rating vs install relationship scatterplot
- Breakdown of frequently updated vs infrequently updated apps
- Top outlier apps table

### **📌 3. Business Opportunities**
- % Free apps per category
- Ad-supported vs in-app purchase share
- Engagement score comparison
- Growth opportunities for investment

---

## 🔍 Key Insights
- **Frequent updates → higher ratings**  
- **Paid apps** have slightly higher average ratings  
- **Education, Books & Reference, Arcade** = Top satisfaction categories  
- **Dating, Auto & Vehicles** = Underperforming categories  
- Over **95% of apps are free**, meaning freemium dominates the ecosystem  
- Engagement is highest in **Role-Playing, Simulation, Racing** apps  

---

## 📂 Project Structure
📦 Google-Play-Market-Intelligence-System
│

├── 🔹 data_source/

│      └── googleplaystore.csv (ถ้าแชร์ได้)

├── 🔹 Alteryx_Workflows/

│      ├── S1_OutlierDetection.yxmd

│      ├── S2_Paid_vs_Free_Rating.yxmd

│      ├── S3_GrowthPotential.yxmd

│      ├── S4_Rating_vs_Installs.yxmd

│      ├── S5_UserEngagement.yxmd

│      └── S6_UpdateFrequency.yxmd


├── 🔹 PowerBI_Dashboard/

│      └── Databid_PowerBI.pbix

├── 🔹 Output/

│      ├── Top_Outlier.csv

│      ├── Paid_vs_Free_Result.csv

│      ├── Growth_Potential.csv

│      ├── Rating_vs_Installs.csv

│      ├── Engagement_Score.csv

│      └── Update_Frequency.csv

├── 🔹 Documents/

│      ├── Databid_Report.pdf

│      ├── Databid_Slide.pptx

│      └── Databid_AI_Usage_Project.pdf

└── README.md   ← (ไฟล์นี้)

---

## 🚀 How to Run This Project

### **1. Load Alteryx Workflows**
Open each `.yxmd` file in Alteryx Designer  
Make sure your CSV dataset path matches the workflow Input tool.

### **2. Load Power BI Dashboard**
Open `Databid_Dashboard.pbix`  
Ensure CSV output files (S1–S6) are placed in the same relative directory.

---

## 📎 Useful Links
- Dataset: https://www.kaggle.com/datasets/gauthamp10/google-playstore-apps  
- Tools: Alteryx Designer, Microsoft Power BI

---

## 👨‍💻 Author
**Phakphop Phunphoem (Gong)**  
Data Analyst (SQL, Python, Power BI, Alteryx)  
📍 Mahidol University, ICT Faculty  
📧 gonglolpk@gmail.com  
