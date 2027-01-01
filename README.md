# Berkshire Hathaway Portfolio Analytics

An interactive Power BI dashboard analysing Berkshire Hathaway's historical portfolio holdings, concentration and investment activity using SEC Form 13F data.

The project demonstrates an end-to-end financial data analytics workflow, from data preparation and modelling to analytical calculations and interactive data visualisation.

**[Download Interactive Power BI Dashboard (.pbix)](https://raw.githubusercontent.com/SimaGholami/berkshire-hathaway-portfolio-analytics/main/Berkshire_Hathaway_Portfolio_Analytics.pbix)**

## Dataset

The dashboard uses the Berkshire Hathaway dataset from the [SEC 13F: Berkshire & Super Investors 2013–Present](https://github.com/SimaGholami/sec-13f-berkshire-and-super-investors-2013-present) repository.

| Attribute | Details |
|---|---|
| Historical coverage | 2013 Q3 – 2026 Q3 |
| Quarters | 53 |
| Holding records | 2,500 |
| Data source | SEC Form 13F filings |

## Dashboard Pages

### 1. Portfolio Overview

- Historical portfolio holding values.
- Quarterly and annual changes in holding values.
- Active securities and top five holdings.
- Portfolio concentration.
- Interactive quarter and ticker filters.

![Portfolio Overview](screenshots/01_Portfolio_Overview.png)

### 2. Holdings & Concentration

- Portfolio composition and individual holding weights.
- Largest holding and top five holdings concentration.
- Detailed holding values and share quantities.
- Quarter-on-quarter and year-on-year holding value changes.

![Holdings and Concentration](screenshots/02_Holdings_and_Concentration.png)

### 3. Investment Activity

- Identification of new, increased, decreased, closed and unchanged positions.
- Historical position activity rates.
- Detailed changes in share quantities.
- Interactive filtering by position activity.

![Investment Activity](screenshots/03_Investment_Activity.png)

## How to Use

1. [Download the Power BI dashboard (.pbix)](https://raw.githubusercontent.com/SimaGholami/berkshire-hathaway-portfolio-analytics/main/Berkshire_Hathaway_Portfolio_Analytics.pbix).
2. Open the file in Microsoft Power BI Desktop.
3. Explore the dashboard using the interactive filters and visuals.
4. Select Refresh to retrieve data from the public GitHub data source. If prompted, select Anonymous access.

No separate CSV download or local file path configuration is required.

## Important Notes

- The analysis covers reportable Form 13F holdings included in the dataset rather than Berkshire Hathaway's entire investment portfolio.
- Position activity metrics are calculated at the CUSIP level, while detailed activity is presented at the ticker level.
- Corporate actions and security identifier changes may appear as position activity without representing actual purchases or sales.

## Licence

The published dashboard is licensed under the [Creative Commons Attribution 4.0 International Licence (CC BY 4.0)](LICENSE), to the extent that the relevant rights are held by the creator.

## Author

**Sima Gholami**

Data Scientist | Financial Data Analytics

[Kaggle](https://www.kaggle.com/simagholamiunsw) | [LinkedIn](https://www.linkedin.com/in/sima-gholami-718618263/)

If you find this project useful, consider starring the repository.
