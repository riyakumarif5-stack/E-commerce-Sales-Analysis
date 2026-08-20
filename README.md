# E-commerce-Sales-Analysis
Python &amp; Pandas analysis of an e-commerce sales dataset — filtering, sorting, groupby, and aggregation to uncover trends by category, city, product, and payment method.
# 🛒 E-Commerce Sales Data Analysis

A Python & Pandas data analysis notebook exploring an e-commerce sales dataset — covering data selection, filtering, sorting, `groupby()`, and aggregation to uncover sales trends across categories, cities, products, and payment methods.

## 📁 Files

| File | Description |
|---|---|
| `Ecommerce_Sales_Analysis.ipynb` | Main analysis notebook (Google Colab / Jupyter) |
| `Day8_Ecommerce_Sales_Dataset.csv` | Raw dataset used for analysis |

## 📊 Dataset

The dataset contains 100 e-commerce orders with the following fields:

`Order_ID`, `Order_Date`, `Customer`, `City`, `Region`, `Category`, `Product`, `Quantity`, `Unit_Price`, `Discount_Percent`, `Total_Sales`, `Rating`, `Payment_Method`

## 🔍 What's Covered

- **Data Loading & Overview** — shape, data types, missing values, summary statistics
- **Selection & Filtering** — column/row selection, boolean filters, multi-condition filters
- **Sorting** — single and multi-column sorts (highest/lowest sales)
- **Groupby & Aggregation** — total sales, average sales, highest/lowest sale, total quantity sold, and order count broken down by:
  - Category
  - City
  - Product
  - Payment Method
- **Top Performers** — best-selling products, top revenue cities, highest/lowest individual orders
- **Key Observations** — written insights based on the analysis

## 🛠️ Tools Used

- Python
- Pandas
- NumPy
- Jupyter / Google Colab

## 🚀 How to Run

1. Open `Ecommerce_Sales_Analysis.ipynb` in [Google Colab](https://colab.research.google.com/) or Jupyter Notebook.
2. Upload `Day8_Ecommerce_Sales_Dataset.csv` to the same environment (or update the file path in the first code cell).
3. Run all cells (`Runtime > Run all` in Colab).

## 📌 Key Insights

- Identified the top-performing product category and city by total revenue.
- Compared best-sellers by quantity vs. by revenue — highlighting products with high volume but lower margins, and vice versa.
- Analyzed customer payment preferences across the dataset.
- Explored the relationship between discounts and customer ratings.
