# Grocery Order Analysis

Exploratory analysis of about 3.4 million online grocery orders: when people shop, how often they come back, and what they buy.

Made by Preyash Shah for Stratify ("Grocery Gurus"), Analytics Club, IIT Bombay, 2025.

## What it shows

- **Time of day:** most orders are placed between 10:00 and 16:00.
- **Day of week:** days 0 and 1 are the busiest, with close to 600,000 orders each. The other days have roughly 425,000 to 470,000.
- **Repeat orders:** gaps between orders peak at 7 days, which suggests weekly shopping. The other peak, at 30 days, is probably a cap that groups all longer gaps.
- **Basket size:** 10.6 items per order on average.
- **Catalogue:** 49,688 products in 134 aisles and 21 departments.

| | |
|---|---|
| ![Orders by hour](figures/orders_by_hour.png) | ![Days since prior order](figures/days_since_prior_order.png) |

The order totals are read from the charts. Basket size, top products, aisles and departments use the smaller `order_items__train.csv`, not all 3.4 million orders.

## Known limits

- The "most reordered products" list has no minimum order count. All 20 products show a 100% reorder rate, so the list says little.
- The data has only IDs for departments and aisles in the charts; names were not joined in.
- The event's second task, finding products bought together, is not included because it was not finished in this notebook.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook grocery_order_analysis.ipynb
```

The data files came from the event and are not included. Put these next to the notebook:

| File | Columns used |
|---|---|
| `order_metadata.csv` | `order_id`, `user_id`, `order_hour_of_day`, `order_dow`, `days_since_prior_order` |
| `product_catalog.csv` | `product_id`, `aisle_id`, `department_id` |
| `aisle_info.csv` | `aisle_id` |
| `department_info.csv` | `department_id` |
| `order_items__train.csv` | `order_id`, `product_id`, `reordered` |

The catalogue size and column names match the public Instacart Market Basket dataset, so that data should work after renaming the files. This has not been tested.
