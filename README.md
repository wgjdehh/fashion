## PIPELINE

![pipeline](pipeline.png)

# H&M Fashion Trend Detection and Product Lifecycle Analysis

----------------------------------------------------

**Business question:** how can a fashion retailer use past purchases to find new trends early, notice products that are fading, and decide what to check first?

**Tools:** Python (Pandas, Matplotlib, Seaborn), MySQL 8, SQLAlchemy, Power BI / HTML dashboard.

| File | What it is |
|---|---|
| `research.ipynb` | The whole analysis: load, clean, charts, MySQL, trends, lifecycle, testing |
| `quest.sql` | 7 setup steps and 25 business questions, written for MySQL 8 |
| `sample_transactions.csv`, `sample_articles.csv`, `sample_customers.csv` | Generated sample data with the same columns as the Kaggle files |
| `fashion_clean_data.csv`, `dashboard_*.csv` | Clean results, made by the notebook. Both dashboards read them |
| `dashboard.pbix` | The Power BI dashboard, with three pages |
| `dashboard.html` | A browser version. No installation needed |

# Dataset

----------------------------------------------------

[H&M Personalized Fashion Recommendations](https://www.kaggle.com/competitions/h-and-m-personalized-fashion-recommendations/data) from Kaggle: 31,788,324 purchases, 1,371,980 customers and 105,542 products, from September 2018 to September 2020.

The competition rules do not allow sharing the files, and the purchases file is too big for GitHub. So this repository holds a small **generated** sample instead. The notebook uses the real files as soon as they are in the folder.

# Data Cleaning

----------------------------------------------------

Objective: prepare the dataset for reliable analysis.

Actions:

- Checked the structure with `.head()`, `.info()` and `.describe()`.
- Kept `article_id` as text, because Pandas would remove the zero at the start.
- Kept repeated purchase rows. Two equal rows mean the customer bought two pieces, so `.drop_duplicates()` would delete real sales.
- Checked products and customers for duplicate ids, and removed purchases without a date or a known product.
- Put customers without an age in the group "Unknown" instead of guessing.
- Counted weeks back from the last day, so that the last week is complete.

# Load Data into Databases (MySQL)

----------------------------------------------------

Objective: store the clean data in MySQL and solve the business problems there.

Actions:

- Connected with SQLAlchemy and PyMySQL. The notebook asks for the password, so it is never saved in a file.
- Created three tables: `articles`, `customers` and `sales`.
- Loaded the small tables with `.to_sql()` and the purchases with `LOAD DATA`, which is much faster.
- Compared the number of rows in MySQL and Pandas.

# SQL Analysis – Business Problem Solving

----------------------------------------------------

`quest.sql` answers 25 questions with joins, CTEs, window functions and `CASE`:

- **Sales:** monthly growth, year on year growth, running total, 4-week moving average
- **Products:** best categories, top 3 products in each category, colours, price groups
- **Customers:** age groups, repeat customers, top 10% of customers, cohort retention
- **Seasons:** categories by season, busiest day of the week
- **Trends:** emerging trends and hidden declines
- **Lifecycle:** the stage of every product and the time to its peak
- **Action:** which products need attention first

**How a trend is found.** Growth alone is misleading: in summer all dresses grow. A colour in a category is an *emerging trend* only if all three are true in the latest 4 weeks:

1. it sold at least 20% more than in the 4 weeks before,
2. its share of the category rose by at least 1 percentage point,
3. it sold at least 50 items in both periods.

A *hidden decline* is the opposite: sales go up, but the share of the category falls.

# Results

----------------------------------------------------

<!-- RESULTS -->
> **These results come from generated sample data, not from H&M.** Run the notebook with the Kaggle files to replace them.

- **170,214 purchases** by 11,414 customers, 2018-09-20 to 2020-09-22.
- **Trousers** is the biggest category with 19.2% of purchases.
- **Shorts** grew most year on year (+160%) and **Bikini top** least (-13%).
- The most active 10% of customers make **42%** of all purchases.
- **3 emerging trends** in the latest 4 weeks, led by Beige Bra (+33% growth, +3.9 points of share).
- **4 hidden declines**, such as White Sweater: sales +11%, but its share fell from 11.6% to 10.2%.
- **Test of the trend rule:** Our rule was right 41% of the time and the simple growth ranking 44%, on 39 picks each. The gap of -3 points is smaller than the margin of error (about 22 points), so this test does not prove that one is better.
- **20 high-risk products** need a check first.
<!-- END -->

# Power BI Dashboard

----------------------------------------------------

`dashboard.pbix` has three pages. Click any bar, dot or row and the other charts on the page follow.

- **Overview:** total purchases, latest 4 weeks, change on the previous 4 weeks and on last year. This year against last year by week, sales channels, categories, year on year growth and colours. Filters for channel, category and colour.
- **Fashion Trends:** emerging trends and hidden declines, growth against share gained, and a heatmap of categories and colours.
- **Products:** products by lifecycle stage, high-risk products and the suggested action for each product.

The data model has five tables linked by category, and all numbers are DAX measures.

# Browser Dashboard

![dashboard](dashboard.png)

Open `dashboard.html` in any browser. It works offline and needs no installation.

- **Filters:** choose any 4-week period, a category and a sales channel. Every sales chart and the summary sentence at the top update. Kaggle does not say which channel is online, so they are called channel 1 and channel 2.
- **Key numbers:** purchases in the 4 weeks, change on the previous 4 weeks, change on last year, emerging trends and hidden declines.
- **Which colours are really winning?** Growth against change in category share. The blue area is where a trend must be. Click a dot to see its history.
- **Trends to act on:** the emerging trends and hidden declines by name.
- **Purchases against the year before:** shows if a rise is real growth or only the season.
- **Categories:** size and change on last year. Click one to filter the page.
- **Where each colour gains and loses share:** a heatmap of categories and colours.
- **Products by lifecycle stage:** new, growing, near peak, stable, declining or resumed.
- **Products to check first:** a searchable list with two years of sales, risk level and suggested action. It always shows the latest 4 weeks.
- **Can the trend rule be trusted?** The result of testing the rule on past data, also when it is not better than a simple ranking.
- **How often do customers come back?** One-time buyers against regular customers.

# How to Run

----------------------------------------------------

1. Install [Python 3.10+](https://www.python.org/downloads/) and [MySQL 8](https://dev.mysql.com/downloads/installer/), and start MySQL.
2. Download this repository and open a terminal in its folder.
3. Run:

```
pip install -r requirements.txt
jupyter notebook research.ipynb
```

4. Choose **Run > Run All Cells** and type your MySQL password when asked. The notebook creates the database `fashion_db`.
5. Open `dashboard.html`.

**With the real data:** join the competition on Kaggle and accept its rules, download `transactions_train.csv`, `articles.csv` and `customers.csv`, put them in this folder, and run all cells again. A test with 31.8 million generated rows took about 30 minutes and 5 GB of memory on a 2-core computer with 16 GB, so close other programs first.

**Power BI:** open `dashboard.pbix` in Power BI Desktop. The data is stored inside the file. After you run the notebook with new data:

1. Choose **Transform data > Edit parameters** and set `DataFolder` to the path of this folder, with `\` at the end.
2. Click **Refresh**, then save.

# Limits

----------------------------------------------------

- The data has no stock, returns, cost or profit. Falling sales can mean low demand or an empty shelf.
- Prices are scaled, so this project counts items and does not show revenue.
- There are only two years of data, and 2020 includes store closures.
