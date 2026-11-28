\# E-commerce Customer Behavior Analysis



\## Project Overview



This project explores customer behavior in a multi-category e-commerce store using real-world event data from October 2019.



The objective is to analyze customer interactions, product performance, purchasing patterns, and conversion behavior to identify potential business opportunities.



\## Business Objectives



\- Understand customer interaction patterns.

\- Analyze the customer conversion funnel.

\- Identify popular product categories and brands.

\- Investigate the relationship between product views and purchase events.

\- Identify hourly and weekly activity patterns.

\- Provide data-driven business recommendations.



\## Dataset



\*\*Source:\*\* \[REES46 E-commerce Behavior Data — Kaggle](https://www.kaggle.com/datasets/mkechinov/ecommerce-behavior-data-from-multi-category-store)



\*\*Period:\*\* October 2019



\*\*Total Events:\*\* 42,448,764



The dataset contains customer interaction events related to products and user sessions.



\### Dataset Features



| Column | Description |

|---|---|

| event\_time | Event timestamp |

| event\_type | Type of customer interaction |

| product\_id | Product identifier |

| category\_id | Category identifier |

| category\_code | Product category |

| brand | Product brand |

| price | Product price |

| user\_id | Customer identifier |

| user\_session | Session identifier |



\## Tools \& Technologies



\- Python

\- PostgreSQL / SQL concepts

\- DuckDB

\- Pandas

\- NumPy

\- Matplotlib

\- Seaborn

\- Jupyter Notebook

\- Git \& GitHub



\## Project Structure



```text

ecommerce-sales-eda/

│

├── data/

│   ├── raw/

│   └── processed/

│

├── notebooks/

│   └── 01\_exploratory\_data\_analysis.ipynb

│

├── visualizations/

│   ├── 01\_event\_distribution.png

│   ├── 02\_conversion\_funnel.png

│   ├── 03\_top\_categories.png

│   ├── 04\_top\_brands.png

│   ├── 05\_category\_ratio.png

│   ├── 06\_hourly\_activity.png

│   └── 07\_weekly\_activity.png

│

├── README.md

├── requirements.txt

└── .gitignore

```



\## Key Findings



\### 1. Event Distribution



\- Product views account for 96.07% of recorded events.

\- Cart additions account for 2.18%.

\- Purchase events account for 1.75%.



\### 2. Customer Conversion Funnel



\- View sessions: 9,242,653

\- Cart sessions: 569,144

\- Purchase sessions: 278,727

\- View-to-cart rate: 6.16%

\- Cart-to-purchase rate: 48.97%

\- Overall sequential session conversion: 3.02%



The largest drop-off occurs between product views and cart additions.



\### 3. Product Performance



\- Smartphones are the most viewed identified product category.

\- Samsung leads the analyzed brands with 172,896 purchase events.

\- Apple ranks second with 142,873 purchase events.

\- Smartphones have the highest purchase-to-view event ratio among the analyzed top 10 categories (3.18%).



\### 4. Time-Based Analysis



\- Product views peak at 16:00.

\- Purchase events peak at 08:00.

\- Friday has the highest average daily purchase activity (25,761).

\- Thursday has the lowest average daily purchase activity (22,733).



\## Visualizations



\### Event Distribution



!\[Event Distribution](visualizations/01\_event\_distribution.png)



\### Customer Conversion Funnel



!\[Conversion Funnel](visualizations/02\_conversion\_funnel.png)



\### Top 10 Product Categories



!\[Top Categories](visualizations/03\_top\_categories.png)



\### Top 10 Brands



!\[Top Brands](visualizations/04\_top\_brands.png)



\### Purchase-to-View Ratio



!\[Category Ratio](visualizations/05\_category\_ratio.png)



\### Hourly Purchase Activity



!\[Hourly Activity](visualizations/06\_hourly\_activity.png)



\### Weekly Purchase Activity



!\[Weekly Activity](visualizations/07\_weekly\_activity.png)



\## Data Quality Observations



\- Approximately 14.4% of all event records have missing brand information.

\- Approximately 32.46% of product view events have missing category information.



These missing values require further investigation before more detailed product-level analysis.



\## Business Recommendations



1\. Investigate product categories with high viewing activity but relatively low purchase activity.

2\. Improve product catalog completeness by reviewing missing brand and category information.

3\. Investigate the purchasing patterns of leading brands.

4\. Test marketing campaigns during periods of higher purchasing activity.

5\. Study customer drop-off throughout the conversion funnel.



\## Methodological Limitations



\- The analysis covers October 2019 only.

\- Approximate distinct counts are estimates.

\- Purchase events are not equivalent to revenue or unique orders.

\- Purchase-to-view ratios are event-level metrics, not true user conversion rates.

\- Funnel conversion is based on a strict chronological sequence of first events within a session.

\- Timestamp timezone interpretation should be verified before applying local-time recommendations.

\- Business hypotheses require further validation.



\## How to Run the Project



1\. Clone this repository.

2\. Download the October 2019 dataset from Kaggle.

3\. Place `2019-Oct.csv` inside `data/raw/`.

4\. Install the required dependencies:



```bash

pip install -r requirements.txt

```



5\. Launch Jupyter Notebook:



```bash

jupyter notebook

```



6\. Open `notebooks/01\_exploratory\_data\_analysis.ipynb`.



\## Conclusion



This project demonstrates an exploratory analysis of large-scale e-commerce behavioral data using Python, SQL and data visualization.



The analysis identifies patterns in customer engagement, product performance, purchasing activity and conversion behavior.



The findings provide a starting point for further investigation and data-driven business improvements.



\---



\*\*Dataset acknowledgment:\*\* REES46 Marketing Platform. Original dataset distributed through Kaggle.

