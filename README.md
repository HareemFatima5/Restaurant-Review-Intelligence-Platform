# Restaurant Review Intelligence Platform

An end-to-end pipeline on Databricks that turns Yelp reviews into restaurant-level insights. It asks three questions:
* why are ratings dropping
*  what are customers complaining about
*  and which restaurants need improvement?

## Architecture

```mermaid
flowchart LR
    A[Yelp JSON] --> B[Bronze]
    B --> C[Silver]
    C --> D[NLP: sentiment and aspects]
    C --> E[Gold]
    D --> E
    E --> F[SQL analytics]
    E --> G[AI/BI dashboard]
```

## Detailed Architecture Diagram:
<img width="2400" height="1695" alt="image" src="https://github.com/user-attachments/assets/e97c87d8-5ee4-4769-a080-e2dcd5a56a39" />


**Stack:** Databricks, PySpark, Delta Lake, Spark SQL, VADER, Hugging Face Transformers, scikit-learn, MLflow, AI/BI Dashboards.

## Repository contents

| Notebook | Stage |
|---|---|
| `PNDS_Project` | Ingestion, Bronze and Silver layers, data quality |
| `Student2_NLP_Notebook_Final` | Sentiment, aspect extraction, evaluation, MLflow, batch inference |
| `Gold_Analytics` | Gold tables and SQL analysis |

## Data

The project uses `business.json` and `review.json` from the [Yelp Open Dataset](https://business.yelp.com/data/resources/open-dataset/). The data is not included in this repository. Download it from Yelp and follow its terms of use.

| Layer | Table (`workspace.yelp`) | Rows |
|---|---|---|
| Bronze | `bronze_business` | 150,346 |
| Bronze | `bronze_review` | 6,990,280 |
| Silver | `silver_businesses` (restaurants only) | 52,268 |
| Silver | `silver_reviews` | 4,724,471 |
| NLP | `review_predictions` | 4,724,128 |
| Gold | `gold_restaurant_metrics` | 52,268 |
| Gold | `gold_monthly_trends` | 1,824,943 |
| Gold | `gold_aspect_metrics` | 4,580,330 |

Reviews run from February 2005 to 19 January 2022.

## How to run

1. Create the schema `workspace.yelp` and the volume `raw`.
2. Upload the files to `/Volumes/workspace/yelp/raw/business/` and `/Volumes/workspace/yelp/raw/review/`.
3. Run `PNDS_Project`. Before the Silver reviews step, make sure the cleaned review DataFrame `rev` is defined.
4. Run `Student2_NLP_Notebook_Final`. Full inference covers millions of reviews, so check your compute quota first.
5. Run `Gold_Analytics`.
6. Build the dashboard on the Gold tables.

Team members need `USE CATALOG` on `workspace`, plus `USE SCHEMA`, `SELECT` and `CREATE TABLE` on `workspace.yelp`.

## NLP approach

Overall sentiment is scored with **VADER**, with a RoBERTa model (`cardiffnlp/twitter-roberta-base-sentiment-latest`) as a benchmark. On the same 2,000 reviews, macro F1 was **0.623 for RoBERTa** and **0.500 for VADER**, using star ratings as weak labels. VADER was used for full-scale inference because RoBERTa was too slow on CPU.

Aspects (food, service, price, ambiance) are found with keyword matching, and each matching sentence is scored with VADER. Agreement with RoBERTa sentence labels (macro F1):

| Food | Service | Price | Ambiance |
|---|---|---|---|
| 0.650 | 0.705 | 0.641 | 0.631 |

## Key findings

- Service received the most negative mentions (about 436,000), followed by food (about 383,000).
- Price had the highest complaint rate (15.2%), just above service (14.5%).
- Among 471 open restaurants with a drop of at least 0.5 stars from 2020 to 2021 and a matching rise in complaints, service worsened most in 253, food in 160, price in 33 and ambiance in 25.

These are associations, not proof of cause.

## Dashboard design

| Page | Content |
|---|---|
| Overview | Rating, review count, negative share, rating by state, sentiment split |
| Trends | Review volume and rating, sentiment over time, restaurant comparison |
| Root Causes | Complaint rate by aspect and year, declining restaurants |
| Voice and Actions | Recent low-rated reviews, recommended actions |

## Limitations

- VADER leans positive: it labels about 87% of reviews positive, while 68% have 4 or 5 stars. Its recall on negative reviews was 0.48 and on neutral reviews 0.02, so negative shares are likely undercounts.
- There is no human-labelled evaluation set.
- Keyword matching misses implicit aspects, and VADER struggles with sarcasm.
- January 2022 is a partial month, and COVID-19 may affect the 2020 to 2021 comparison.

## Team

| Role | Member |
|---|---|
| Data engineering |[Hareem Fatima] (https://github.com/HareemFatima5)|
| NLP and machine learning | [Misbah Shaheen] (https://github.com/Misbah-shaheen) |
| Gold layer, analytics and dashboard | [Fizza Kashif] (https://github.com/fizza49) |
