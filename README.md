# Retail Global Superstore – Sales & Profit Analysis Dashboard

This project presents a complete end-to-end analysis of the Retail Global Superstore dataset using Power BI for interactive dashboarding and Python for quantitative analysis.  
It uncovers insights related to sales performance, profit drivers, discount impact, and regional trends.

---

##  Dashboard Overview (Power BI)

The Power BI dashboard provides a comprehensive visual view of:

-  Total Sales, Total Profit, Total Discount (KPI cards)
-  Sales trends over multiple years
-  Profit contribution by region
-  Customer segment-wise product distribution
-  Country-level performance using a map visual
-  Category and subcategory profit insights
-  Interactive slicers for Region, Country, Category, and Segment

The dashboard helps business stakeholders quickly identify profitable regions, customer behavior, and product performance.

---

##  Quantitative Analysis (Python)

The Analysis Notebook.ipynb contains statistical analysis using Python (Pandas, SciPy, StatsModels, Seaborn).

###  Discount vs Profit Analysis  
- Pearson correlation shows a **strong negative relationship**  
- Higher discounts lead to lower profit

###  Linear Regression  
- Model built using **Sales** and **Discount** as predictors  
- Results show:  
  - Sales significantly increases profit  
  - Discount significantly decreases profit  

###  ANOVA (Region-wise Profit Variation)  
- Statistical evidence (p-value < 0.05) shows **profit differs significantly across regions**  

###  Visualizations  
- Scatter plots with regression line  
- Residual plots  
- Boxplots for regions  
- Trend and distribution charts  

---

##  Key Insights

- **Discount strongly reduces profit** (statistically significant)
- **Sales is the strongest positive driver of profit**
- **EMEA, APAC, and US regions show large profit variation**
- **Consumer segment purchases the highest variety of products**
- **Technology category generates the highest profit**
- **Some countries dominate overall revenue contributions**

These insights can help optimize pricing, improve targeting, and guide strategic decision-making.

---

##  Tools & Technologies Used

- **Power BI Desktop**  
- **Python (Pandas, NumPy, StatsModels, SciPy)**  
- **Jupyter Notebook**  
- **Matplotlib & Seaborn**  


