# Sales Data Analysis Project

## 📌 Project Objective
The goal of this project is to analyze a company's sales data to identify the most profitable products and seasonal trends. This analysis helps the business optimize inventory and focus marketing efforts on high-performing products.

## 📊 Dataset
The dataset used in this project is a mock dataset (`raw_sales.csv`) containing the following columns:
- `date`: The date of the sale.
- `product`: The name of the product sold.
- `sales`: The total revenue generated from the sale.

## 🛠️ Technologies Used
- **Python** (Data Analysis)
- **Pandas** (Data Manipulation)
- **NumPy** (Numerical Computing)
- **Matplotlib** (Data Visualization)

## 📁 Project Structure
```text
├── data/               # Raw and cleaned datasets (raw_sales.csv)
├── notebooks/          # Jupyter notebooks for exploration (empty for this demo)
├── src/                # Python scripts for preprocessing (data_preprocessing.py)
├── images/             # Visualizations for the README (visual1.png, visual2.png)
├── requirements.txt    # Required Python libraries
└── README.md           # Project documentation
```

## 🔍 Analysis & Key Findings

### 1. Sales Trend Over Time
![Sales Trend](images/visual1.png)
**Insight:** The sales data shows a clear upward trend in Q4, indicating a strong seasonal spike likely due to holiday shopping. 

### 2. Top Performing Products
![Top Products](images/visual2.png)
**Insight:** Product Category A accounts for 45% of total revenue, making it the most critical product line for the business to keep in stock.

## 🚀 How to Run the Project
1. Clone this repository:
   ```bash
   git clone https://github.com/DilipCodeGeek/sales-data-analysis.git
   ```
2. Navigate into the project folder:
   ```bash
   cd sales-data-analysis
   ```
3. Install the required dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Run the data preprocessing script:
   ```bash
   python src/data_preprocessing.py
   ```

## 💡 Conclusion
By analyzing the sales data, we discovered that the business experiences significant seasonal spikes and relies heavily on Category A. Focusing marketing budgets during Q4 and ensuring stock levels for Category A can maximize overall revenue.

## 🔮 Future Scope
- Build a machine learning model to forecast sales for the next quarter.
- Create an interactive dashboard using Streamlit or Plotly for non-technical stakeholders.
- Automate the data ingestion pipeline.
```
