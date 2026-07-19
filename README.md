# Financial Fraud Detection using Benford's Law

## Overview
This project implements a forensic accounting algorithm based on **Benford's Law** for detecting anomalies and potential fraud within financial datasets.

By analyzing the frequency distribution of leading digits in numerical data, this tool can flag fabricated or manipulated entries that deviate from the natural occurrence patterns. The system was validated against a large-scale dataset of **568,630 credit card transactions**.

## Key Results & Impact
The analysis performed a statistical validation of the dataset against the theoretical Benford distribution. The results indicated strong evidence of irregularities:

*   **Significant Divergence:** The dataset triggered a "Red Flag" warning based on statistical thresholds.
*   **High Deviation (MAPE):** Calculated a **Mean Absolute Percentage Error of 32.63%**, indicating a substantial drift from expected natural numbers.
*   **Statistical Significance:** A **Chi-Square goodness-of-fit test** yielded a **p-value of 0.0000** with a test statistic of 109,679, confirming that the distribution difference is statistically significant and not due to random chance.
*   **Universal Deviations:** All digits 1 through 9 showed significant deviations from Benford's expected proportions.

## Methodology
1.  **Data Ingestion:** Processed a dataset of 568,630 financial transaction records, handling missing values and type conversion.
2.  **Digit Extraction:** Isolated leading digits (1-9) from transaction amounts using string operations.
3.  **Statistical Testing:**
    *   Calculated observed frequencies vs. Benford's theoretical frequencies (log10(1 + 1/digit)).
    *   Applied the **Chi-Square goodness-of-fit test** to quantify the deviation.
    *   Calculated **MAPE** and identified which specific digits deviated significantly.
4.  **Visualization:** Generated comparative bar charts using Matplotlib to visually highlight the overrepresentation of digit 1 (46.2% vs 30.1%) and underrepresentation of digits 3-9.

## Tech Stack
*   **Python:** Core logic and statistical computation.
*   **Pandas & NumPy:** High-performance data manipulation and vectorization.
*   **Matplotlib:** Data visualization for observed vs. theoretical frequency comparison.
*   **SciPy:** Used for the Chi-Square statistical significance test.

## Usage
To run this analysis on your own data:

1.  Clone the repository using git clone.
2.  Install dependencies:
    ```bash
    pip install pandas numpy matplotlib scipy
    ```
3.  Load your CSV file in the notebook.
4.  Run the analysis to view the MAPE score and Chi-Square test results.

## Conclusion
The credit card transaction data does not follow Benford's Law, with digit 1 heavily overrepresented (46.2%) and all other digits underrepresented. This pattern is consistent with synthetic or simulated data, where the distribution was not designed to follow natural numerical patterns.

## Contact
**adesina0202@gmail.com**
