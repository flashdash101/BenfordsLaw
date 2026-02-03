# Financial Fraud Detection using Benford's Law

## 📌 Overview
This project implements a forensic accounting algorithm based on **Benford's Law** detecting anomalies and potential fraud within financial datasets.

By analyzing the frequency distribution of leading digits in numerical data, this tool can flag fabricated or manipulated entries that deviate from the natural occurrence patterns. The system was validated against a large-scale dataset of **50,000 credit card transactions**.

## 📊 Key Results & Impact
The analysis performed a statistical validation of the dataset against the theoretical Benford distribution. The results indicated strong evidence of irregularities:

*   **Significant Divergence:** The dataset triggered a "Red Flag" warning based on statistical thresholds.
*   **High Deviation (MAPE):** Calculated a **Mean Absolute Percentage Error of 32.20%**, indicating a substantial drift from expected natural numbers.
*   **Statistical Significance:** A **Kolmogorov-Smirnov test** yielded a **p-value of 0.0329**, confirming that the distribution difference is statistically significant and not due to random chance.

## ⚙️ Methodology
1.  **Data Ingestion:** Processed a dataset of 50,000 financial transaction records.
2.  **Digit Extraction:** Isolated leading digits (1-9) from transaction amounts.
3.  **Statistical Testing:**
    *   Calculated observed frequencies vs. Benford's theoretical frequencies.
    *   Applied the **Kolmogorov-Smirnov (KS) test** to quantify the "goodness of fit."
4.  **Visualization:** Generated comparative charts using Matplotlib to visually highlight spikes in specific digits (often a sign of cut-and-paste fraud or threshold avoidance).

## 🛠 Tech Stack
*   **Python:** Core logic and statistical computation.
*   **Pandas & NumPy:** High-performance data manipulation and vectorization.
*   **Matplotlib:** Data visualization for observed vs. theoretical frequency comparison.
*   **SciPy:** Used for the Kolmogorov-Smirnov statistical significance test.

## 🚀 Usage
To run this analysis on your own data:

1.  Clone the repository using git clone.
2.  Install dependencies:
    ```bash
    pip install pandas numpy matplotlib scipy
    ```
3.  Load your CSV file in the notebook/script.
4.  Run the analysis script to view the MAPE score and KS test results.

## 📧 Contact
**adesina0202@gmail.com**
