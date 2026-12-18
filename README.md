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
| days_since_last_order | Days from the last order to July 1, 2022 (1 means the last order was on June 30) |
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

## reviews.csv (Week 3)

4,000 Amazon reviews of grocery products, written between 2018 and 2022. One row per review. No reviewer names or IDs are included. About 24% of the reviews gave 1 or 2 stars.

| Column | Meaning |
|---|---|
| review_id | Review number, 1 to 4,000 |
| stars | Star rating the customer gave, 1 to 5 |
| text | The review text |
| review_length | Number of characters in the review |
| vader_score | VADER score, from -1 (negative) to 1 (positive) |
| distilbert_label | DistilBERT's answer (distilbert-base-uncased-finetuned-sst-2-english): positive or negative |
| distilbert_confidence | How sure DistilBERT is of its answer, from 0.5 to 1 |

Read it in Python:

```python
import pandas as pd
df = pd.read_csv("https://raw.githubusercontent.com/AshishK714/mba564-data/main/reviews.csv")
```

Source: Amazon Reviews 2023 (McAuley Lab, UC San Diego), Grocery and Gourmet Food category. Please cite: Hou, Y., Li, J., He, Z., Yan, A., Chen, X., and McAuley, J. (2024), "Bridging language and items for retrieval and recommendation," arXiv:2403.03952. The sample and the two score columns were built by the course team.

## Notebooks

Open a notebook in Google Colab with the links below; no sign-in is needed to view it. To keep your work, choose File > Save a copy in Drive. To use Jupyter instead, open the notebook file in the notebooks folder and download it (Download raw file). Each notebook reads its data from this page, so you do not need to download the data.

| Week | Notebook | Open in Colab |
|---|---|---|
| 2 | notebooks/MBA564_Week2_Notebook.ipynb | https://colab.research.google.com/github/AshishK714/mba564-data/blob/main/notebooks/MBA564_Week2_Notebook.ipynb |
| 3 | notebooks/MBA564_Week3_Notebook.ipynb | https://colab.research.google.com/github/AshishK714/mba564-data/blob/main/notebooks/MBA564_Week3_Notebook.ipynb |
| 4 | notebooks/MBA564_Week4_Notebook.ipynb | https://colab.research.google.com/github/AshishK714/mba564-data/blob/main/notebooks/MBA564_Week4_Notebook.ipynb |