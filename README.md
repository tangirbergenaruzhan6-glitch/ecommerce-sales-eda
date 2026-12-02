# E-commerce Sales Analysis

Exploratory data analysis of customer behavior, product performance, and purchasing activity using e-commerce event data from October 2019.

## Project Overview

This project analyzes customer interactions in an online store to understand how users browse products, add items to their carts, and complete purchases.

The analysis uses SQL with DuckDB and Python to explore event distribution, session conversion, product categories, brands, time-based activity, and data quality.

## Dataset

**Source:** [E-commerce Behavior Data from Multi-Category Store](https://www.kaggle.com/datasets/mkechinov/ecommerce-behavior-data-from-multi-category-store)

**Period:** October 2019

**File:** `2019-Oct.csv`

**Records:** 42,448,764

The dataset contains event-level information about customer interactions with products.

|Column|Description|
|-|-|
|`event\\\_time`|Timestamp of the event|
|`event\\\_type`|Interaction type: view, cart, or purchase|
|`product\\\_id`|Product identifier|
|`category\\\_id`|Category identifier|
|`category\\\_code`|Product category|
|`brand`|Product brand|
|`price`|Product price|
|`user\\\_id`|Customer identifier|
|`user\\\_session`|Session identifier|

The raw CSV file is not included in this repository because of its large size. It must be downloaded separately from Kaggle.

## Tools

* Python
* SQL
* DuckDB
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook
* Git and GitHub

## Repository Structure

```text
ecommerce-sales-eda/
├── data/
│   └── raw/
│       └── 2019-Oct.csv
├── notebooks/
│   └── 01\\\_exploratory\\\_data\\\_analysis.ipynb
├── visualizations/
│   ├── 01\\\_event\\\_distribution.png
│   ├── 02\\\_conversion\\\_funnel.png
│   ├── 03\\\_top\\\_categories.png
│   ├── 04\\\_top\\\_brands.png
│   ├── 05\\\_category\\\_ratio.png
│   ├── 06\\\_hourly\\\_activity.png
│   ├── 07\\\_weekly\\\_activity.png
│   └── 08\\\_data\\\_quality\\\_by\\\_event\\\_type.png
├── .gitignore
├── README.md
└── requirements.txt
```

## Analysis and Results

### 1\. Event Distribution

The dataset contains three main customer interaction types.

|Event Type|Events|Share|
|-|-:|-:|
|View|40,779,399|96.07%|
|Cart|926,516|2.18%|
|Purchase|742,849|1.75%|

Product views represent the largest share of activity, while purchase events account for 1.75% of all recorded events.

!\[Event Distribution](visualizations/01\_event\_distribution.png)

### 2\. Session Conversion Funnel

A sequential session funnel was built using the timestamps of the first view, cart addition, and purchase within each session.

|Funnel Stage|Sessions|
|-|-:|
|View|9,242,653|
|Cart after view|569,144|
|Purchase after cart|278,727|

|Conversion Metric|Rate|
|-|-:|
|View to cart|6.16%|
|Cart to purchase|48.97%|
|View to purchase|3.02%|

The largest drop-off occurs between product viewing and cart addition.

!\[Conversion Funnel](visualizations/02\_conversion\_funnel.png)

### 3\. Product Category Performance

* Smartphones are the most viewed identified product category.
* Electronics clocks rank second.
* Computer notebooks and video TVs also receive substantial viewing activity.

The analysis of the top 10 categories shows differences between viewing activity and purchase activity.

!\[Top Product Categories](visualizations/03\_top\_categories.png)

### 4\. Brand Performance

Samsung and Apple lead the analyzed brands by purchase event count.

|Brand|Purchase Events|
|-|-:|
|Samsung|172,896|
|Apple|142,873|

Xiaomi ranks third among the analyzed brands.

!\[Top Brands](visualizations/04\_top\_brands.png)

### 5\. Purchase-to-View Event Ratio

The purchase-to-view event ratio was calculated to compare purchase activity with viewing activity across the analyzed categories.

* Smartphones have the highest ratio at 3.18%.
* Apparel shoes have the lowest ratio at 0.56%.

This is an event-level comparison, not a customer-level conversion rate.

!\[Purchase to View Ratio](visualizations/05\_category\_ratio.png)

### 6\. Hourly Activity

Customer activity varies throughout the day.

* Product views peak at 16:00.
* Cart additions peak at 09:00.
* Purchase events peak at 08:00.

The difference between viewing and purchasing peaks suggests that browsing activity and purchase activity follow different daily patterns.

!\[Hourly Activity](visualizations/06\_hourly\_activity.png)

### 7\. Day-of-Week Activity

Average daily purchase activity differs across weekdays.

|Day|Average Daily Purchase Events|
|-|-:|
|Friday|25,761|
|Sunday|25,058|
|Thursday|22,733|

Friday has the highest average daily purchase activity, while Thursday has the lowest.

!\[Weekly Activity](visualizations/07\_weekly\_activity.png)

### 8\. Data Quality Analysis

Missing category and brand values were examined across the dataset.

Overall data quality:

|Metric|Count|Percentage|
|-|-:|-:|
|Missing categories|13,515,609|31.84%|
|Missing brands|6,113,008|14.40%|

Missing values by event type:

|Event Type|Missing Categories|Category Missing %|Missing Brands|Brand Missing %|
|-|-:|-:|-:|-:|
|View|13,236,458|32.46%|6,035,988|14.80%|
|Cart|105,726|11.41%|18,806|2.03%|
|Purchase|173,425|23.35%|58,214|7.84%|

Category information is missing most frequently in view events. Purchase events also contain a considerable proportion of missing category values.

Brand information is more complete than category information across all event types.

!\[Missing Data by Event Type](visualizations/08\_data\_quality\_by\_event\_type.png)

## Business Recommendations

Based on the analysis, the following areas deserve further investigation:

1. **Product discovery:** Investigate why some highly viewed categories have relatively low purchase-to-view event ratios.
2. **Product catalog quality:** Review missing category and brand information, especially for viewed and purchased products.
3. **Brand performance:** Examine the purchasing patterns of leading brands such as Samsung and Apple.
4. **Marketing timing:** Test campaign timing around observed periods of higher purchase activity.
5. **Conversion funnel:** Investigate the drop-off between product views and cart additions.

These recommendations are analytical hypotheses and require further testing before implementation.

## Limitations

* The analysis covers October 2019 only.
* Event counts do not represent unique customers.
* Purchase events do not directly measure revenue.
* Purchase-to-view ratios are based on events, not individual customers.
* Missing category and brand values may affect product-level comparisons.
* The timezone of event timestamps has not been verified.
* Observed weekday and hourly patterns may not represent other months.

## How to Run

### 1\. Clone the repository

```bash
git clone https://github.com/tangirbergenaruzhan6-glitch/ecommerce-sales-eda.git
cd ecommerce-sales-eda
```

### 2\. Create a virtual environment

Windows:

```bash
python -m venv .venv
.venv\\\\Scripts\\\\activate
```

macOS and Linux:

```bash
python -m venv .venv
source .venv/bin/activate
```

### 3\. Install dependencies

```bash
pip install -r requirements.txt
```

### 4\. Download the dataset

Download `2019-Oct.csv` from Kaggle and place it in:

```text
data/raw/2019-Oct.csv
```

### 5\. Open the notebook

From the project root, run:

```bash
cd notebooks
jupyter notebook
```

Open `01\\\_exploratory\\\_data\\\_analysis.ipynb` and run the cells from top to bottom.

## Project Scope

This project demonstrates the use of SQL, Python, exploratory data analysis, and data visualization to investigate customer behavior in an e-commerce environment.

