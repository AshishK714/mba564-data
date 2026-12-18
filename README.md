# MBA 564A data (Spring 2027)

Data files for MBA 564A, Applying Data Analytics in Marketing (Gies College of Business, University of Illinois Urbana-Champaign).

## shoppers.csv (Weeks 2 and 4)

4,232 US Amazon shoppers who shared their purchase histories for research. One row per shopper. The past year runs from July 2021 to June 2022; the next 90 days run from July to September 2022. No names or account IDs are included; `customer_id` is a renumbered ID.

| Column | Meaning |
|---|---|
| customer_id | Shopper number, 1 to 4,232 |
| total_spend | Dollars spent in the past year |
| items | Items bought in the past year |
| order_days | Days with at least one order in the past year |
| days_since_last_order | Days from the last order to the end of the year |
| spend_last_90_days | Dollars spent in the last 90 days of the year |
| toy_items_past_year | Toy or baby items bought in the past year |
| share_apparel ... share_toys_kids | Share of the year's spending in each product group (the rest went to other products) |
| bought_toys_next_90_days | 1 if the shopper bought a toy or baby item in the next 90 days (Week 2 target) |

Read it in Python:

```python
import pandas as pd
df = pd.read_csv("https://raw.githubusercontent.com/AshishK714/mba564-data/main/shoppers.csv")
```

## Source and licence

Built from Open E-Commerce 1.0 (Harvard Dataverse, doi:10.7910/DVN/YGLYDY), released under CC0 1.0. Please cite: Berke, A., Calacci, D., Mahari, R., Yabe, T., Larson, K., and Pentland, A. (2024), "Open e-commerce 1.0, five years of crowdsourced U.S. Amazon purchase histories with user demographics," Scientific Data, 11, 491.

The columns were built by the course team from the raw purchase records.
