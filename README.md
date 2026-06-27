# 🛒 Amazon E-Commerce Sales Analysis

A comprehensive exploratory data analysis (EDA) of Amazon e-commerce transaction data using Python. This project uncovers actionable insights across revenue, customer behavior, seller performance, delivery patterns, and return trends.

---

## 📌 Project Overview

This project analyzes a dataset (`amazon_e.csv`) containing Amazon order records to answer key business questions around sales performance, customer purchasing behavior, and operational efficiency.

---

## 🧰 Tech Stack

| Tool | Purpose |
|------|---------|
| `pandas` | Data manipulation and aggregation |
| `numpy` | Numerical operations |
| `matplotlib` | Data visualization |
| `seaborn` | Statistical plots |
| `word2number` | Text-to-number conversion |

---

## 📂 Project Structure

```
amazon-eda/
│
├── amazon.ipynb        # Main Jupyter Notebook with full analysis
├── amazon_e.csv        # Dataset — download from Kaggle (link below)
└── README.md           # Project documentation
```

---

## 🔍 Key Business Questions Answered

### Q1 — Revenue by Category & Subcategory
Which category and subcategory generates the highest total revenue, and how does the average discount vary across them?

### Q2 — City-wise Purchase Behavior
How does purchase behavior differ across cities — which city buys the most expensive products, prefers which payment method, and uses which device most?

### Q3 — Seller Rating vs Return Rate
Is there a significant relationship between seller rating and return rate? Do poorly rated sellers have more returns?

### Q4 — Discount vs Product Rating
Does a higher discount percentage actually lead to better product ratings, or do heavily discounted products get rated lower?

### Q5 — Factors Behind Delayed/Returned Deliveries
What factors are most associated with delayed or returned deliveries — is it category, location, shipping time, or seller?

### Q6 — Return Rates by Brand, Category & Price
Which brands and categories have the highest return rates, and is there a price threshold beyond which returns spike?

### Q7 — Top & Worst Performing Sellers
Who are the top-performing sellers by revenue and rating, and which sellers have the worst combination of low rating and high return rate?

### Q8 — Payment Method Preferences & Returns
What is the most preferred payment method per category and city, and does payment method correlate with return rates?

---

## 📊 Sample Analyses

- **Bar charts** for revenue by category
- **Discount bucketing** (0–15%, 15–30%, ..., 80–100%) to study rating trends
- **Price bucketing** (₹0–1k, ₹1k–5k, ..., ₹40k–80k) to find return spike thresholds
- **Lambda aggregations** to extract mode values (most-used device, payment method)

---

## 🚀 Getting Started

### 1. Clone the repository
```bash
git clone https://github.com/your-username/amazon-eda.git
cd amazon-eda
```

### 2. Install dependencies
```bash
pip install pandas numpy matplotlib seaborn word2number
```

### 3. Add the dataset
Download `amazon_e.csv` from Kaggle and place it in the root of the project directory.

> 📦 **Dataset:** [Amazon E-Commerce Dataset on Kaggle](https://www.kaggle.com/datasets/sharmajicoder/amazon-e-commerce)

### 4. Run the notebook
```bash
jupyter notebook amazon.ipynb
```

---

## 📈 Key Insights (Highlights)

- Certain categories drive a disproportionately large share of total revenue.
- City-level behavior varies significantly in device preference and payment method.
- Higher discounts do not always translate to better product ratings.
- Return rates show a clear spike beyond specific price thresholds.
- Sellers with low ratings consistently exhibit higher return rates.

---

## 🤝 Contributing

Pull requests are welcome. For major changes, please open an issue first to discuss what you'd like to change.

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).

---

## 👤 Author

**Your Name**
- GitHub: [H4rshchilwal](https://github.com/h4rshchilwal)
- LinkedIn: [Harsh Chilwal](https://www.linkedin.com/in/harsh-chilwal-677a5b176/)
