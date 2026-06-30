# FPI-vs-BSE-Sensex-Analysis
Analysis and quantification of the relationship between Foreign Portfolio Investment (FPI) inflows and BSE Sensex performance (2016-Present).
# Foreign Portfolio Investment (FPI) and Performance of BSE Sensex (2016-Present)

This project is created to analyze and find the statistical relationship between FPI flows (Equity, Debt, Hybrid) and the movements of the Indian stock market benchmark index, the BSE Sensex.

## Project Overview
The study focuses on how foreign investments act as "hot money" and drive market liquidity and volatility. It also examines how the market and foreign investors reacted to major macroeconomic events and shocks in India.

### Key Disruptions Covered:
* **Demonetisation (2016):** Short-term sentiment uncertainty but no long lasting damage on market trends.
* **GST Implementation (2017):** Brought neutral-to-positive structural response from investors.
* **COVID-19 Pandemic (2020):** Sharpest market crash due to sudden massive foreign capital outflows, followed by a historic liquidity-driven V-shaped recovery.

---

## Project Structure
The repository contains the following important files:
* `bse.csv` - Historical dataset containing BSE Sensex daily/monthly prices.
* `fpi.csv` - Net foreign portfolio investment inflows data for Equity, Debt, and Hybrid segments.
* `eda.ipynb` - Jupyter Notebook containing data cleaning, merging, and complete Exploratory Data Analysis (EDA).
* `EDA-LAB PROJECT.pdf` - Final presentation slide deck of the project.
* `Report.docx` - Detailed formal academic report explaining methodology, shocks, and findings.

---

## Methodology & Tools Used
* **Language:** Python
* **Libraries:** pandas, matplotlib, seaborn
* **Analysis:** Time Series Decomposition, Correlation Analysis, and Event-based Volatility Analysis.

---

## Key Findings
* **Positive Correlation:** There is a strong positive correlation (around `0.53` to `0.58`) between Monthly FPI Equity Inflows and Sensex Change.
* **Market Driver:** Statistical findings clearly confirm that foreign capital flows are a crucial driver for short-to-medium-term market movements in India, though long-term trends depend on domestic economic fundamentals.
