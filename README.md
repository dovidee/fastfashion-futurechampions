<p align="center">
  <img alt="Fast Fashion, Future Champions" src="images/fast-fashion-future-champions.png" width="480">
</p>

# H&M customer segmentation and churn

H&M is a global clothing retailer selling online and in physical stores. resonansIT has been tasked with cleaning H&M's transaction data in KNIME, segmenting customers, predicting churn, and building a Power BI dashboard for the loyalty program. IS-216, autumn 2026.

Not affiliated with or endorsed by H&M Group.

## Try it

Open `powerbi/LoyaltyDashboard_MVP.pbip` in Power BI Desktop. If the visuals are empty, press **Refresh**. The data is embedded, so no download is needed.

Rows labelled "Example customer" or "Example product" are invented, and do not add up to the totals. Everything else is from the real analysis.

## What we found

From a sample of 84,780 customers, September 2018 to September 2020.

**Customers who use both channels matter most.** They are 35% of customers but 68% of spend. 36% of them became inactive, against 83% of online-only and 80% of store-only customers.

**Churn risk differs sharply by segment.** In the test set, 34% of Champions became inactive, against 75% of Occasional buyers and 93% of Lapsed customers.

**The churn model beats the baseline.** A decision tree reached 77.8% accuracy against a 65.2% baseline, with 86% recall on inactive customers and an AUC of 0.81.

**One-time buyers are the group to win back.** 86% of those in the Occasional segment did not buy again within 90 days. The dashboard proposes a win-back campaign, measured against a control group that is not contacted.

Inactive means no purchase in the 90 days after 24 June 2020. That is not the same as permanent churn, and the period overlaps COVID-19 store closures. The channel differences are associations, not proof that using both channels causes loyalty.

## What is inside

- **The dashboard:** three pages, The Business, The Collection and The Customers.
- **`00_check` and `01_extract`:** count the raw files, draw the customer sample and join the tables.
- **`02_mice`:** fills missing values with multiple imputation (MICE, 5 datasets).
- **`03_clean`:** builds orders, handles outliers and prepares the churn cutoff.
- **`04_Segmentation`:** groups customers by recency, frequency and spend (RFM).
- **`05_churn`:** trains and evaluates a decision tree for 90-day inactivity.
- **`06_channel`:** compares online and store behaviour.

## For developers

<details>
<summary>Run the workflows</summary>

1. Download the data from [H&M Personalized Fashion Recommendations](https://www.kaggle.com/competitions/h-and-m-personalized-fashion-recommendations) on Kaggle. You need to accept the competition rules.
2. Put the CSVs in `workflows/data/`. This folder is not in git.
3. Set your KNIME workspace to the `workflows` folder and import the `.knwf` files. Paths are relative: `knime://knime.space/data/<file>.csv`.
4. Run the workflows in the order shown in the [workflow diagram](WORKFLOW.md).

The dashboard does not read the KNIME output directly, so running the workflows does not update it.

</details>

<details>
<summary>Column types for the CSV Reader</summary>

In the CSV Reader's Transformation tab, set these types. Read as numbers, codes lose their leading zero (0655347002 becomes 655347002).

| Column | File | Type |
|---|---|---|
| t_dat | transactions_train.csv, sample_b0.csv | Date |
| article_id | transactions_train.csv, articles.csv, sample_b0.csv | String |
| product_code | articles.csv, sample_b0.csv | String |
| product_type_no | articles.csv, sample_b0.csv | String |
| graphical_appearance_no | articles.csv, sample_b0.csv | String |
| colour_group_code | articles.csv, sample_b0.csv | String |
| perceived_colour_value_id | articles.csv, sample_b0.csv | String |
| perceived_colour_master_id | articles.csv, sample_b0.csv | String |
| department_no | articles.csv, sample_b0.csv | String |
| index_group_no | articles.csv, sample_b0.csv | String |
| section_no | articles.csv, sample_b0.csv | String |
| garment_group_no | articles.csv, sample_b0.csv | String |

</details>

<details>
<summary>Assumptions</summary>

- **Orders:** one row in the transaction file is one item. An order is the same customer, date and channel.
- **NOK:** `price` is scaled in the dataset. We use price × 5900 = NOK.
- **Churn cutoff:** 90 days before the dataset's last date (2020-06-24). Features come from before the cutoff, the churn label from after.
- **Recency:** counted from the dataset's last date, not today.
- **Signup date:** not in the dataset. First purchase date is used as a proxy for active club members.

</details>

<details>
<summary>Invented rows in the dashboard</summary>

To avoid republishing the dataset, three tables hold made-up examples in the original format:

- `top_articles`: products, sales figures and placeholder images
- `customer_profiles`: the customer directory
- `imputed_customers`: customers with estimated values

</details>

<details>
<summary>Resources and credits</summary>

- **Imputation:** `02_mice` builds on a KNIME example workflow, "Multiple Imputation for Missing Values", by kathrinmelcher.
- **Avatars:** the dashboard's customer avatars are fictional (DiceBear Jonna, CC0 1.0).

</details>

## About this repo

This is a public copy of a private group project from autumn 2026. The original commit history isn't included because it contains data from the H&M Kaggle dataset. In this copy, the customer and product rows in the dashboard are invented examples. The totals, segments and model results are from the real analysis.

## Read more

[Workflow diagram](WORKFLOW.md), [workflow screenshots](workflows/pictures), [node labels](docs/KNIME-LABELS.md) and [box colours](docs/KNIME-COLOR.md).
