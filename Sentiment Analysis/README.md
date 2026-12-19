# 🍕 Pizza Sales Analysis

Exploratory data analysis (EDA) of a full year (2015) of transaction-level sales data from a pizza restaurant. The project calculates core business KPIs, explores sales trends over time, and identifies best- and worst-performing products to support decisions on menu, marketing, inventory, and staffing.

Built with Python (pandas, matplotlib, seaborn, plotly) in a Jupyter / Google Colab notebook.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Repository Contents](#repository-contents)
- [Dataset](#dataset)
- [KPIs](#kpis)
- [Analysis Performed](#analysis-performed)
- [Key Findings](#key-findings)
- [Getting Started](#getting-started)
- [Tech Stack](#tech-stack)
- [Author](#author)

---

## Project Overview

The goal, as defined in the Business Requirements Document (BRD), is to turn raw sales transactions into insights that help management:

- Understand overall revenue, volume, and order behaviour
- See how sales vary by pizza category, size, and individual product
- Spot daily, hourly, and monthly demand patterns
- Identify top and bottom performers for menu and promotion decisions

## Repository Contents

```
pizza_analysis/
├── Pizza_Sales_Analysis.ipynb          # Main analysis notebook (Python)
├── pizza_sales.csv                     # Raw dataset (48,620 rows)
├── pizza_sales_excel_file.xlsx         # Same dataset in Excel format
└── Business Requirements Document.docx # Project objectives, KPIs, and deliverables
```

## Dataset

**Source file:** `pizza_sales.csv` | **Rows:** 48,620 | **Columns:** 12 | **Period:** 1 Jan 2015 – 31 Dec 2015

| Column | Description |
|---|---|
| `pizza_id` | Unique ID of each line item |
| `order_id` | Order identifier (an order can contain multiple pizzas) |
| `pizza_name_id` | Short code for the pizza and size (e.g. `hawaiian_m`) |
| `quantity` | Number of pizzas in the line item |
| `order_date` | Date of the order (`DD-MM-YYYY`) |
| `order_time` | Time of the order (`HH:MM:SS`) |
| `unit_price` | Price of a single pizza |
| `total_price` | `unit_price × quantity` |
| `pizza_size` | S, M, L, XL, or XXL |
| `pizza_category` | Classic, Supreme, Veggie, or Chicken |
| `pizza_ingredients` | Comma-separated list of ingredients |
| `pizza_name` | Full pizza name (32 distinct pizzas) |

## KPIs

| KPI | Definition | Value |
|---|---|---|
| Total Revenue | Sum of `total_price` | 817,860.05 |
| Total Pizzas Sold | Sum of `quantity` | 49,574 |
| Total Orders | Count of unique `order_id` | 21,350 |
| Average Order Value | Total revenue ÷ total orders | 38.31 |
| Avg. Pizzas per Order | Total pizzas ÷ total orders | 2.32 |

> Currency is shown as ₹ in the notebook output; the dataset itself stores plain numeric prices.

## Analysis Performed

1. **Data inspection**: shape, columns, data types, and summary statistics
2. **KPI calculation**: revenue, volume, orders, AOV, and pizzas per order
3. **Ingredient analysis**: splits the multi-value `pizza_ingredients` column to rank the most-used ingredients
4. **Time-based trends**: orders and revenue by day of week, orders by hour of day, and orders by month
5. **Category and size breakdown**: share of revenue by category, plus a category × size heatmap
6. **Product performance**: top 5 and bottom 5 pizzas by quantity, number of orders, and revenue

## Key Findings

- **Busiest day:** Friday (3,538 orders); Sunday is the quietest (2,624).
- **Peak hours:** lunch (12:00–13:59) and early evening (17:00–18:59).
- **Monthly trend:** July is the busiest month (1,935 orders); October is the slowest (1,646).
- **Category mix is balanced:** Classic 26.9%, Supreme 25.5%, Chicken 24.0%, Veggie 23.7% of revenue.
- **Size matters:** Large pizzas generate the most revenue (45.9%), followed by Medium (30.5%) and Small (21.8%). XL and XXL together contribute under 2%.
- **Top sellers by units:** The Classic Deluxe, The Barbecue Chicken, The Hawaiian, The Pepperoni, and The Thai Chicken pizzas.
- **Top earner by revenue:** The Thai Chicken Pizza.
- **Lowest revenue:** The Brie Carre Pizza, a candidate for menu review.
- **Most-used ingredients:** Garlic, Tomatoes, Red Onions, Red Peppers, and Mozzarella Cheese.

## Getting Started

### Prerequisites

- Python 3.8+
- Jupyter Notebook / JupyterLab, or a Google account to use Google Colab

### Installation

```bash
# Clone the repository
git clone https://github.com/Arvind-432/Data-Analysis-Projects.git
cd Data-Analysis-Projects/pizza_analysis

# Install dependencies
pip install pandas numpy matplotlib seaborn plotly jupyter
```

### Running the notebook

**Locally**

1. Launch Jupyter: `jupyter notebook`
2. Open `Pizza_Sales_Analysis.ipynb`.
3. The notebook was written for Google Colab and mounts Google Drive. Remove the `google.colab` cells and change the data path to the local file:

   ```python
   df = pd.read_csv('pizza_sales.csv')
   ```

4. Run all cells.

**On Google Colab**

1. Upload `pizza_sales.csv` to `MyDrive/pizza_analysis/` in your Google Drive.
2. Open the notebook in Colab and run all cells. It will ask permission to mount your Drive.

## Tech Stack

- **Language:** Python
- **Libraries:** pandas, NumPy, Matplotlib, Seaborn, Plotly
- **Environment:** Jupyter Notebook / Google Colab
- **Documentation:** Word (BRD), Excel (dataset copy)

## Author

**Arvind Kumar**
GitHub: [@Arvind-432](https://github.com/Arvind-432)
