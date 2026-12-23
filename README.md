# Customer Behaviour Analysis

An exploratory analysis of customer shopping behaviour using Python, PostgreSQL, and Power BI.

## Project files

- `data/customer_shopping_behavior.csv` — customer purchase dataset (3,900 rows).
- `notebooks/customer_shopping_analysis.ipynb` — data exploration, cleaning, feature creation, and PostgreSQL import.
- `sql/customer_behaviour_postgresql.sql` — SQL queries for revenue, product ratings, discounts, shipping, subscriptions, and customer segments.
- `dashboards/customer_behavior_dashboard.pbix` — Power BI dashboard.

## Run the notebook

Install the notebook dependencies:

```bash
python -m pip install pandas sqlalchemy psycopg2-binary
```

Open `notebooks/customer_shopping_analysis.ipynb` in Jupyter. The notebook reads the CSV from `data/` relative to the notebook.

To load the cleaned data into PostgreSQL, set the connection variables in your environment before running the database cell:

```bash
export PGUSER=your_username
export PGPASSWORD=your_password
export PGDATABASE=your_database
# Optional; defaults to localhost and port 5432
export PGHOST=localhost
export PGPORT=5432
```

The notebook writes the data to a table named `Customer`. Run the queries in `sql/customer_behaviour_postgresql.sql` against that table.
