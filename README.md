# Novaldi Ramadhan Waluyo (Rama)

**Data & Transaction Operations · Reconciliation** · Bandung, Indonesia
[LinkedIn](https://www.linkedin.com/in/novaldi/) · [Email](mailto:novaldiramadhan28@gmail.com)

I spent three years (Nov 2023 – Nov 2026) as a Partner Service Officer at SLTR Group, a PPOB company. The role combined partner and customer complaint handling with hands-on transaction data work: monitoring around 99,000 transactions a day across 45+ partners, reconciling internal records against partner and biller data, and investigating failed and mismatched transactions with IT. I have a Computer Science degree from Telkom University and am building my analytics skills (SQL, Python, Power BI, Tableau) through the portfolio projects below.

I am also the founder of [Vektora Project](https://vektoraproject.com), an early-stage software and data services venture with its first client, and I run my family's boarding house.

**Open to work:** Data Analyst, Data Operations, Reconciliation or Payment Operations roles, especially in fintech and payments. Available to start immediately.

## What I worked on at SLTR Group

- **Transaction monitoring:** tracking daily volume, success rates, timeouts and error patterns
- **Reconciliation:** matching internal transaction records with partner and biller settlement data, and finding the cause of each mismatch
- **Vendor and SLA analysis:** measuring failure rates by biller and product to support escalation
- **Commercial data:** partner deposits, stock balances, selling prices, COGS and promotional pricing
- **Spreadsheets:** PivotTables, XLOOKUP, SUMIFS/COUNTIFS and lookup-based reconciliation across multiple files

## Tools

SQL (SQLite) · Python (pandas, NumPy, scikit-learn, matplotlib, seaborn) · Excel and Google Sheets · Power BI (Power Query) · Tableau

## Projects

### [Fintech PPOB Transaction Operations Analytics](https://github.com/Achimedes28/fintech-ppob-transaction-operations-analytics)

Analysis of 316,376 masked transactions from a PPOB switching gateway (46 partners, 31 billers, 294 SKUs).

- Success rate was 89.84%. Two billers produced 60.9% of all failures while handling only 19.6% of traffic, so failures were a vendor problem rather than a capacity problem.
- Found a data-quality issue: the same SKU appeared in upper and lower case (`XDG1` and `xdg1`); lower-case codes failed 34.9% of the time vs 10.0%.
- The top 5 SKUs carried 57% of volume. One of them (`TNP23`) failed 22.8% of the time.
- The two worst billers' SKUs have no alternative supplier in the data, so the first recommendation is a backup biller, followed by success-rate targets and retries for top SKUs.
- **Tools:** SQL, Python, Power BI, HTML dashboard, PowerPoint

### [E-Commerce Customer Segmentation and Cohort Retention](https://github.com/Achimedes28/ecommerce-customer-segmentation-cohort-analysis)

Cohort and RFM analysis of 805,549 cleaned transactions from 5,878 customers (UCI Online Retail II, Dec 2009 to Dec 2011), based on a case brief about rising acquisition cost.

- On average only 21% of customers bought again in the month after their first order, so the second purchase is the main retention gap.
- Champions and Loyal Customers were 43% of customers but 85% of revenue.
- The At Risk segment (683 customers, about a year without an order) had spent £1.71M, making it the clearest win-back target.
- **Tools:** SQL, Python, Power BI, Tableau, PowerPoint

### Gas Pipeline Anomaly Detection with Ensemble Learning (ICICyTA 2024)

Undergraduate research presented at ICICyTA 2024, an IEEE-affiliated conference.

- Built a leak-detection model on 61,313 pipeline sensor records (pressure, temperature, volume rate).
- Labelled outliers with Local Outlier Factor and balanced the classes with SMOTE.
- A soft-voting ensemble of Random Forest and Gradient Boosting reached 0.90 accuracy and 0.90 F1.
- **Tools:** Python, scikit-learn

### [Cyclistic Bike-Share Case Study](https://github.com/Achimedes28/cyclistic-bike-share-analysis)

Google Data Analytics capstone using about 792,000 Divvy trips from Q1 2019 and Q1 2020.

- Members ride short weekday commutes; casual riders take rides 2 to 3 times longer, mostly on weekends.
- Recommended weekend membership offers and campaigns timed to when casual riders actually ride.
- **Tools:** Python (pandas), Google Sheets, Power BI, Tableau

### [Bellabeat Smart Device Usage](https://github.com/Achimedes28/Bellabeat-Smart-Device-Analysis)

Google Data Analytics case study on Fitbit data from 35 users.

- Excluding days the tracker was not worn (13% of days), about a third of users (12 of 34) averaged under 5,000 steps; Tuesday was the least active day.
- Recommended positioning products around small daily habits, using low-activity days for reminders, and leading with comfort.
- **Tools:** SQL (SQLite), Power BI, Tableau

## Experience

- **Founder**, Vektora Project, Bandung (Sep 2026 – present)
  Early-stage venture for ERP implementation, internal business applications and reporting dashboards for small and mid-sized businesses. Built Vinadodita, a boarding-house management web app now used in daily operations; first client is a Bandung-based business.
- **Property Manager**, Vinadodita Boarding House, family business (2026 – present)
  Day-to-day management of the family boarding house, run with the Vinadodita web app.
- **Partner Service Officer**, SLTR Group, Tangerang (Nov 2023 – Nov 2026)
  Partner and customer complaint handling, transaction monitoring, twice-weekly reconciliation reports, mismatch investigation with IT, and maintenance of commercial data (deposits, inventory, COGS, pricing).
- **System Analyst Intern**, DISKOMINFO Salatiga (Jul – Aug 2023)
  Mapped public service workflows into flowcharts and supported SOP and documentation work.

## Education and certificates

- Bachelor of Computer Science (Informatics), Telkom University, 2020–2024, GPA 3.48/4.00
- Google Data Analytics Professional Certificate, Coursera (Aug 2026)
- Google AI Professional Certificate, Coursera (Aug 2026)
- Excel for Data Analyst, YEC Yureka Edukasi Cipta (Dec 2025)
- IELTS Academic 6.0 (CEFR B2), IDP (Feb 2026)

## Contact

[LinkedIn](https://www.linkedin.com/in/novaldi/) · [novaldiramadhan28@gmail.com](mailto:novaldiramadhan28@gmail.com) · +62 851 7325 9013
