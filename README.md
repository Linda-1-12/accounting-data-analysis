# Patent Quantity vs. Patent Influence: Delayed Market Pricing and Industry Heterogeneity in Corporate Innovation

## 1. The Question
Does the stock market efficiently price the economic quality of corporate innovation upon patent grant, or does investor underreaction generate a multi-year return premium for high-impact patents, particularly in patent-dependent industries such as pharmaceuticals and biotechnology?

## 2. Data Source
The dataset integrates three main databases from WRDS: 
* **US Patent Data** (2011-2019) to capture patent grants and forward citations.
* **Compustat** (FY2010-2019) to obtain firm fundamentals and control variables.
* **CRSP** (2011-2025) to calculate cumulative abnormal returns (CAR) up to 60 months after patent grants.
*(Note: In compliance with course requirements, the raw licensed data is NOT uploaded. Only the R code and knitted outputs are included.)*

## 3. Methods
We used R to conduct the entire data pipeline, from data extraction to regression modeling. Key methodologies include:
* **Data Processing:** Extracted data via `dbplyr`, cleaned and merged using `tidyverse`. Addressed right-skewed patent data using log transformations (`ln(1 + PatCount)` and `ln(1 + PatCite)`). Winsorized continuous variables at the 1% and 99% levels.
* **Return Construction:** Computed 12-month, 36-month, and 60-month Cumulative Abnormal Returns (CAR) using `zoo::rollapply()`.
* **Regression Analysis:** Ran OLS regressions using `lm()` while controlling for Firm Size, Leverage, Book-to-Market ratio, ROA, R&D Intensity, and a Missing R&D dummy.

## 4. Key Findings
* **Quality over Quantity:** Both patent quantity and influence positively affect 12-month CAR. However, when tested together, patent influence (citations) has a stronger economic significance compared to raw patent counts, supporting the hypothesis that market rewards high-impact innovation.
* **Delayed Pricing:** The positive return premium associated with patent influence strengthens over longer horizons (36 and 60 months), indicating that investors underreact initially and the value of high-impact innovations is gradually priced into the market.
* **Industry Heterogeneity:** The return premium linked to patent citations is significantly larger and more persistent in the pharmaceutical industry compared to other general industries, as patents are the primary mechanism to protect monopoly cash flows in this sector.

## 5. Files Included
* `index.html`: The final knitted report (Live website).
* `ACCT3112_Group16_Research.Rmd`: The original R Markdown source code.
