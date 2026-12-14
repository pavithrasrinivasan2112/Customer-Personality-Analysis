# Customer-Personality-Analysis
Our stakeholder is an imaginary stakeholder (ICA).

🛒 Customer Personality Analysis: Meat & Fish Spend at ICA 
Who spends the most on meat and fish at ICA, and which channel reaches them? 

A marketing analytics group project that looks at how annual household income relates to meat and fish spending, and which sales channel (store, web or catalogue) each income group uses most. Built with Python and Power BI for the Marketing Manager of ICA, a food retailer. 

📌 Business Problem 
The Marketing Manager at ICA sells meat, fish, fruit and sweets through three channels: website, printed catalogue and physical stores. 

Question of interest: How does annual household income influence spending on meat and fish, and which purchasing channels do customers at each income level use most? 

The decision: which income groups target meat and fish, and which channel to focus on. 

📊 Dataset 

Source: Marketing Campaign customer dataset (2,240 rows, 29 original columns covering demographics, income, family, spending and purchasing behaviour) 

Columns used:  

Income: annual household income 

MntMeatProducts + MntFishProducts: amount spent on meat and fish 

NumWebPurchases, NumCatalogPurchases, NumStorePurchases: purchase counts per channel 

Excluded: wine and gold products, because ICA does not sell them 


Data cleaning :

Step: Rows - Raw data : 2,240 

Missing Income values removed : −24 

Extreme income outlier (666,666) removed: −1 

Clean rows for analysis : 2,215 

🛠️ Approach 

Clean: remove missing and extreme values 

Engineer: create Meat_Fish_Spend (meat + fish) and Income_Group 

Analyse: averages, medians, channel shares, Spearman correlation 

Visualise: box plot, scatter plot, stacked bar chart 

Dashboard: Power BI view for the Marketing Manager 

🔍 Key Findings 

Pattern 1: Meat and fish spend rises sharply with income 

 - Correlation between income and meat & fish spend is strong: 0.80 (Spearman, Python) and 0.71 (Power BI) 

 - Spend stays small below 50K kr, then jumps in the 50K–85K band 

Pattern 2: Store leads in every group, catalogue grows with income 

 - Store is the top channel in every income group (39%–54% of purchases) 

 - Catalogue climbs with income, from 9% of purchases (Low) to 34% (High) 

 - Web is strongest at lower incomes (37%–38% for Low and Lower-Mid, 27% for High) 

Where the spend comes from 

 - 76% of meat and fish spend comes from the Upper-Mid group (48% of customers) 

 - 14% comes from just 96 High-income customers (4% of customers) 

 - 11% comes from Low and Lower-Mid combined, despite being 48% of customers 

💡 Recommendations 

  - Prioritise Upper-Mid customers. Run meat and fish campaigns through store and web, where most of their purchases happen. 

  - Use the catalogue for High earners. It is 34% of their purchases, the highest of any group. Test premium offers. 

  - Keep Low and Lower-Mid low priority. Test light web promotions (38% web share) before spending more. 

⚠️ Limitations 

 - Channels are compared by purchase counts, not kr spent 

 - The High-income group has only 96 customers 

 - Correlation shows a link, not cause 

📈 Power BI Dashboard 

Customer Spending & Channel Behaviour includes: 

 - KPIs: 2,215 customers, 51.97K kr average income, 204.71 kr average meat & fish spend, 0.71 correlation 

 - Income-group donut chart 

 - Income vs spend scatter plot with trend line 

 - Purchases by channel and income group 

🧰 Tools 

Python: pandas, NumPy, matplotlib, seaborn (Colab / Jupyter notebook) 

Power BI: interactive dashboard 

Microsoft Word & PowerPoint: problem brief and final presentation 

📂 Repository Structure 

├── data/ 
│   └── customer_personality_data.xlsx 
├── notebook/ 
│   └── Customer_personality_analysis_project.ipynb 
├── dashboard/ 
│   ├── PowerBI_customer_analysis.pbix 
│   └── dashboard-preview.png 
├── reports/ 
│   └── Customer_Personality_Analysis_Phase2.docx 
├── presentation/ 
│   └── Customer_Personality_Analysis_ICA.pptx 
└── README.md

Dashboard preview: ![Alt text](https://github.com/pavithrasrinivasan2112/Customer-Personality-Analysis/blob/10375fe02d673371af0f9e0434a75de3b62d859c/Screenshot%20of%20customer%20personality%20analysis%20dashboard.png)

 
