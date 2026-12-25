# Robert Maszkiewski

**Aspiring Data Analyst** — I turn messy, real-world data into clear business decisions.
SQL · Python (pandas) · dashboards · Google Data Analytics certified · open to junior data analyst roles.

- Portfolio: https://rmportfolio.co.uk
- Kaggle: https://www.kaggle.com/robertmaszkiewski
- LinkedIn: https://www.linkedin.com/in/robert-maszkiewski
- Email: robertmaszkiewski@gmail.com

---

## Case studies

| Project | Question | Live page | Code |
|---|---|---|---|
| **Online Retail II** | Which customers drive revenue, and where does it leak? | [Dashboard](https://rmportfolio.co.uk/case-studies/online-retail-ii.html) | [Repo](https://github.com/robertmaszkiewski/online-retail-ii-analysis) · [Kaggle](https://www.kaggle.com/code/robertmaszkiewski/online-retail-ii-customer-value-revenue-analysis) |
| **UK Crime** | Where is crime highest per head, and how is it resolved? | [Dashboard](https://rmportfolio.co.uk/case-studies/uk-crime.html) | [Repo](https://github.com/robertmaszkiewski/uk-crime-analysis) · [Kaggle](https://www.kaggle.com/code/robertmaszkiewski/uk-crime) |
| **Climate** | How fast is it warming, where, and what else moves with it? | [Part one](https://rmportfolio.co.uk/case-studies/climate.html) · [Part two](https://rmportfolio.co.uk/case-studies/climate-forests-carbon.html) | [Repo](https://github.com/robertmaszkiewski/climate-analysis) · Kaggle: [one](https://www.kaggle.com/code/robertmaszkiewski/climate-7-claims-vs-raw-temperature-records), [two](https://www.kaggle.com/code/robertmaszkiewski/climate-ii-10-claims-on-forests-ice-and-net-zero) |
| **Cancer trends** | Is cancer getting deadlier, or is the population getting older? | [Dashboard](https://rmportfolio.co.uk/case-studies/cancer.html) | [Repo](https://github.com/robertmaszkiewski/global-cancer-trends-analysis) · [Kaggle](https://www.kaggle.com/code/robertmaszkiewski/cancer-the-number-went-up-did-the-danger) |

All pages are interactive and bilingual (English / Polish).

### Online Retail II: customer value and revenue
- **1,067,371** invoice lines cleaned; **£19.6M** product revenue, **£18.9M** net after returns
- About a quarter of identified customers ("Champions") bring in **69%** of the revenue from identified customers
- Returns equal **3.6%** of product revenue; my first version said 7.4% because it counted fees and manual corrections as returns
- Caught a data trap: two source sheets overlap in December 2010 and would double-count about £0.44M

### UK Crime: where, what and how it is resolved
- **7.0 million** offence records from England & Wales for the year to March 2026; all except fraud mapped per head of population
- So far only **9.3%** of the crimes outside fraud have ended in a charge
- Cheaper areas tend to have more crime, but the usual correlation gets the sign wrong because of London outliers (Pearson +0.14, Spearman −0.31)
- Part two covers convictions by nationality 2020–2025 from Ministry of Justice data released in December 2026, including what those figures cannot say

### Climate: the temperature record, forests, ice, sea level, net zero
- Five temperature records from five teams and **194** countries and territories, built from raw files with checksums
- Claims are stated with the result that would refute them; correlations are checked against a control that makes no sense on purpose
- Fitted on 1850–1990 only, CO₂ predicts 1991–2025 with an average miss of **0.15 °C**; a straight line misses by 0.50 °C
- I found and corrected an error in my own first version, and the page says so

### Cancer trends: the number went up, the danger went down
- WHO mortality records from 1968 on, across three revisions of disease codes
- On the same 19 cancers, UK deaths rose **9%** between 1999 and 2023 while the age-standardised rate fell **27%**; the rate for stomach cancer is down **87%** since 1968
- Recovered a 19-year gap in the data (1980–1998) that a first version had bridged with a straight line

---

## Skills

SQL (DuckDB, window functions) · Python (pandas, numpy) · data cleaning and validation · exploratory analysis · RFM segmentation · cohort and retention analysis · per-capita and age-standardised rates · data visualisation (Chart.js, Leaflet maps, matplotlib) · spreadsheets / Excel
