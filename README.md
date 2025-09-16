# 📊 Data Analysis and Visualization with Pandas & Matplotlib

## 📌 Objective

The purpose of this assignment is to:

* Load and analyze a dataset using **pandas**.
* Perform basic data exploration and statistical analysis.
* Visualize the dataset using **matplotlib** (and optionally seaborn).
* Draw insights and observations from the analysis.

---

## 📂 Dataset

* **Dataset Used:** `bank.csv` (Bank Marketing dataset from UCI Machine Learning Repository).
* **Format:** CSV file with `;` as a delimiter.
* **Description:** The dataset contains customer information such as age, job, marital status, education, balance, and loan status.

---

## 🛠️ Steps Performed

### 1. Data Loading and Exploration

* Loaded dataset using `pd.read_csv()`.
* Displayed first rows with `.head()`.
* Checked dataset structure, data types, and missing values.
* Cleaned and prepared the data for analysis.

### 2. Basic Analysis

* Computed descriptive statistics with `.describe()`.
* Grouped by **job** to calculate mean balance.
* Grouped by **education** to analyze loan distribution.
* Identified patterns, e.g.:

  * Retired customers tend to have the highest average balance.
  * Customers with secondary education have the highest loan counts.

### 3. Data Visualization

Created multiple charts for insights:

1. **Scatter Plot** → Age vs Balance.
2. **Pie Chart** → Distribution of marital status.
3. **Bar Chart** → Average balance by job category.
4. **Line Chart** → Mean balance by education level.

Each chart was customized with:

* Titles, axis labels, and legends.
* Grid lines for better readability.
* Color maps and styling for clarity.

### 4. Error Handling

* Implemented `try/except` blocks to handle file-loading errors (e.g., file not found).

---

## 📈 Findings & Observations

* Customers with **retired** jobs generally hold higher balances.
* Customers with **blue-collar** jobs tend to have lower balances.
* **Married** customers form the majority compared to single or divorced.
* **Secondary-educated** customers are more likely to take loans.
* Age distribution shows most customers are in the **30–40 age range**.

---

## ⚙️ Requirements

To run the project, ensure the following Python libraries are installed:

```bash
pip install pandas matplotlib seaborn
```

---

## ▶️ How to Run

1. Place `bank.csv` in the same folder as the script/notebook.
2. Run the Python script:

   ```bash
   python analysis.py
   ```

   or open the Jupyter notebook and run the cells in order.
3. The program will display dataset insights and show plots sequentially.

---

## 📜 Submission

* **Files Submitted:**

  * `analysis.ipynb`
  * `README.md`
