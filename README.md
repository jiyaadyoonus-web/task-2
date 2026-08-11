

This project analyzes retail sales data using **Python, Pandas, Matplotlib, and Seaborn** to discover important business insights related to **sales, profit, discounts, and numerical relationships**.

The analysis uses visualizations such as **bar plots, box plots, scatter plots, and correlation heatmaps** to understand sales performance and identify discount levels that negatively affect profitability.



* Visualize sales and profit distributions.
* Compare sales and profit across different categories.
* Analyze the relationship between **discount levels and profit margins**.
* Identify discount thresholds where profitability decreases.
* Generate a correlation heatmap for numerical attributes.
* Extract useful business insights from the retail dataset.
* Prepare a concise **1-page survey report** summarizing the findings.



* **Python**
* **Pandas** – Data manipulation and analysis
* **NumPy** – Numerical operations
* **Matplotlib** – Data visualization
* **Seaborn** – Statistical visualization
* **Jupyter Notebook / Google Colab**



```text
Retail-Sales-Visualization/
│
├── dataset/
│   └── retail_sales.csv
│
├── Retail_Sales_Analysis.ipynb
├── README.md
└── report/
    └── Retail_Sales_Survey_Report.pdf
```

## 📊 Analysis Performed

### 1. Sales and Profit Visualization

Bar plots are used to compare sales and profit across different categories or segments.

Box plots are used to understand:

* Median sales
* Median profit
* Data spread
* Outliers
* Variability in sales and profit



A scatter plot is created to study the relationship between **discount percentage and profit**.

The analysis helps identify whether increasing discounts results in:

* Higher sales
* Lower profit
* Negative profit margins
* Reduced business profitability

A discount threshold can be identified where additional discounts begin to significantly reduce profitability.


A correlation heatmap is generated for all numerical attributes.

It helps identify relationships between variables such as:

* Sales
* Profit
* Discount
* Quantity
* Shipping Cost
* Other numerical attributes available in the dataset

Correlation values range from **-1 to +1**:

* **+1** → Strong positive relationship
* **0** → Little or no linear relationship
* **-1** → Strong negative relationship


The analysis focuses on answering questions such as:

1. Which categories generate the highest sales?
2. Which categories generate the highest profit?
3. Which categories have large variations in profit?
4. How does discounting affect profitability?
5. At what discount level does profit start decreasing significantly?
6. Which numerical variables have strong correlations?
7. Are high sales always associated with high profits?

> **Note:** Actual findings and discount thresholds should be updated based on the results obtained from the dataset.




**Retail Sales Visualization, Relationship Analysis & Business Insights**

### Introduction

The objective of this study is to analyze retail sales data and identify important relationships between sales, profit, discount, and other numerical variables. Data visualization techniques were used to understand business performance and profitability.



The dataset was analyzed using Python libraries including Pandas, Matplotlib, and Seaborn. Bar plots and box plots were used to examine sales and profit distributions. A scatter plot was used to investigate the relationship between discounts and profit margins. A correlation heatmap was generated to identify relationships among numerical attributes.



The visual analysis provides insights into sales and profit performance across different business categories. The discount-profit analysis helps identify discount levels at which profitability begins to decline. The correlation heatmap highlights numerical variables that have strong positive or negative relationships.



* Discounts should be carefully controlled because excessive discounts can reduce profitability.
* High sales do not necessarily guarantee high profit.
* Categories with consistent positive profit can be prioritized.
* Outliers should be investigated because they may represent unusual transactions.
* Correlation analysis can help identify important factors influencing business performance.


The analysis demonstrates how data visualization and relationship analysis can support better retail business decisions. By understanding sales distribution, profit variation, discount impact, and correlations between numerical variables, businesses can develop more effective pricing and discount strategies.



```bash
git clone https://github.com/your-username/Retail-Sales-Visualization.git
```



```bash
pip install pandas numpy matplotlib seaborn jupyter
```

```bash
jupyter notebook
```


```text
Retail_Sales_Analysis.ipynb
```


Make sure the dataset is placed inside the `dataset` folder before running the notebook.


B.YOONUS ARAFAATH

BCA Student

## 📄 License

This project is created for **educational and academic purposes**.
