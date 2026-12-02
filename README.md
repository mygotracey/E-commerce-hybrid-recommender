# E-commerce-hybrid-recommender
End-to-end e-commerce recommendation system combining collaborative filtering, SVD, and content-based signals with a popularity cold-start fallback and Streamlit app.
# E-Commerce Hybrid Recommendation System

An end-to-end retail recommendation engine combining **Collaborative Filtering (CF)**, **Matrix Factorization (SVD)**, and **Content-Based Filtering**, deployed with an interactive **Streamlit** dashboard. The system handles both returning shoppers and cold-start users through a popularity-based fallback.

---

## Key Results

| Metric | Value | Scope |
| :--- | :---: | :--- |
| **Active Shoppers** | `3,042` | Filtered training catalog |
| **Catalog Products** | `2,923` | Unique retail SKUs |
| **Tuned Hybrid NDCG@10** | **`0.2094`** | Final tuned blend (CF + SVD + Content) |
| **Tuned Hybrid Recall@10** | **`0.1990`** | Final tuned blend (CF + SVD + Content) |
| **Best Standalone SVD NDCG@10** | `0.1728` | `80` latent factors |

> **Note on Evaluation Figures:** The saved baseline comparison chart (`figures/1_model_comparison.png`) reflects the pre-tuning Hybrid benchmark (`0.201` NDCG@10). Subsequent hyperparameter and blend-weight tuning raised final Hybrid performance to **`0.2094` NDCG@10** and **`0.1990` Recall@10**.

---

## Dataset

This project is built on retail e-commerce transaction records (such as the UCI / Kaggle *Online Retail* dataset), containing customer IDs, product stock codes, item descriptions, purchase quantities, unit prices, and transaction timestamps.

### Preprocessing & Filtered Scope
* **Data Cleaning:** Removed missing customer IDs, canceled/negative transactions, duplicate rows, and non-product service codes.
* **Interaction Matrix:** Aggregated historical shopper-item interactions alongside normalized product text descriptions for content-based similarity.
* **Final Catalog Scope:** `3,042` active shoppers and `2,923` unique catalog products.

> **Note:** Raw transaction files are omitted from this repository to keep the repo lightweight and respect source hosting. Download the source retail dataset from [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/352/online+retail) or [Kaggle](https://www.kaggle.com/) and run `notebooks/recommender_pipeline.ipynb` to regenerate the processed artifacts in `data/processed/`.

---

## Interactive Streamlit Dashboard

### 1. Tuned Hybrid Recommendations
Personalized top-10 product rankings for returning shoppers (shown below for Customer `12347`), displaying model scores, recommendation rationale, and top-level evaluation KPIs.

![Hybrid Dashboard](assets/dashboard_hybrid.png)

### 2. Shopper Purchase History Verification
Side-by-side inspection of a shopper's historical transactions. For Customer `12347` (`66` training items), past purchases such as *60 TEATIME FAIRY CAKE CASES*, *72 SWEETHEART FAIRY CAKE CASES*, and *PACK OF 60 DINOSAUR CAKE CASES* directly align with the top recommended items.

![Shopper History](assets/shopper_history.png)

### 3. Cold-Start Fallback
Simulating a new visitor (`NEW_SHOPPER_001`) with zero purchase history automatically triggers the popularity fallback (`Cold-start: popular item`), surfacing high-velocity catalog staples such as *WHITE HANGING HEART T-LIGHT HOLDER*.

![Cold-Start Fallback](assets/cold_start.png)

### 4. Built-In Evaluation & EDA Charts
Stakeholders can inspect offline model comparisons and dataset distributions directly inside the app without opening a notebook.

![Evaluation & EDA Tab](assets/model_comparison_tab.png)

---

## Modeling & Tuning Summary

### Algorithms Evaluated
* **Collaborative Filtering (CF):** Captures co-purchase patterns across shoppers.
* **Matrix Factorization (SVD):** Learns latent user-item preferences from the interaction matrix.
* **Content-Based Filtering:** Matches product descriptions to each shopper's historical basket profile.
* **Hybrid Model (CF + SVD + Content):** Blends normalized scores from all three signals to balance precision, discovery, and catalog coverage.
* **Popularity Baseline (Cold-Start):** Serves top-selling items to unseen shoppers.

### SVD Latent Factor Tuning (`NDCG@10`)

| Latent Factors | NDCG@10 |
| :---: | :---: |
| 10 | 0.1093 |
| 20 | 0.1366 |
| 40 | 0.1579 |
| 60 | 0.1591 |
| **80** | **0.1728** |

---

## Exploratory Data Analysis & Evaluation Figures

| Visual | Purpose |
| :--- | :--- |
| `figures/1_model_comparison.png` | Baseline comparison across CF, SVD, Content-Based, and Hybrid models at `@K = 10` |
| `figures/2_hyperparameter_tuning.png` | Performance impact of SVD latent dimensions and hybrid blend weights |
| `figures/3_top_products.png` | Highest-volume products driving catalog concentration |
| `figures/4_user_purchase_distribution.png` | Long-tail distribution of purchases per customer |

---

## Tech Stack
* **Language:** Python 3
* **Data & Modeling:** `pandas`, `numpy`, `scikit-learn`, `scipy`
* **Visualization:** `matplotlib`, `seaborn`
* **App & Deployment:** `streamlit`

---

## Run Locally

1. **Clone the repository**
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/ecommerce-hybrid-recommender.git
   cd ecommerce-hybrid-recommender
