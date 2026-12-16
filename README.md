# Telecom Customer Churn Analysis | Power BI 📊
An interactive Power BI dashboard analyzing 7,043 telecom customers in California to show who churns, why they leave and how much revenue is at stake.

![Dashboard](images/telecom_customer_churn_dashboard.png)

## 📌Highlights
- Churn is **26.54%:** **1,869** of 7,043 customers left in the quarter.
- **Contract type is the strongest signal.** Month-to-month customers churn at **45.84%,** against 10.71% on one-year and 2.55% on two-year contracts, and they account for about **89%** of all churn.
- **Fiber Optic customers churn at 40.72%,** more than double DSL (18.58%).
- **Churn happens early.** Customers in their first 12 months churn at **47.44%,** and churned customers had an average tenure of about 18 months, against 41 for those who stayed.
- **Competitors drive the exits. 45%** of churned customers named a competitor as the reason (better devices, better offers, more data, faster speeds). Price was cited by only 11.3%.
- **Revenue lost to churn is $3.68M,** about **17.2%** of total revenue in the dataset. Another **$10.89K** a month is at risk from 137 still-active, high-risk customers.

## 🛠Tools
`Power BI` (Power Query, DAX, data visualisation) and 
>
`Excel` (initial inspection)

## ❓Business problem 
Losing customers costs a telecom company recurring revenue, and replacing them costs more than keeping them. This project answers three questions for a retention team:
- How many customers are leaving, and how much revenue does that represent?
- Which customer groups and services show the highest churn?
- Why are customers leaving, and where should the company act first?

## 🔍 Project Scope & Methodology
| Component | Details |
| :--- | :--- |
| **Business&nbsp;case** | Reduce churn and protect recurring revenue by finding the segments and reasons behind customer exits. |
| **Stakeholders** | **Retention / Customer Success** (outreach to at-risk accounts), **Marketing** (offers and contract campaigns), **Product / Network** (Internet service and add-ons), and **Finance** (revenue impact). |
| **Measurement&nbsp;plan** | Track total customers, churn rate, revenue lost to churn, monthly revenue at risk among high-risk active customers, and average tenure for churned vs. stayed customers, plus churn rate by contract, internet type, payment method, gender, and tenure. |
| **Data&nbsp;preparation** | Validated uniqueness (`0` duplicate Customer IDs). In Power Query: corrected data types, rounded numeric fields, merged and expanded the `telecom_zipcode` table to bring in `Population`, standardized column names, and replaced structural blanks in internet-related service fields with `"No Internet"` (while keeping non-applicable phone, offer, and churn fields as-is). |
| **Feature&nbsp;engineering** | Created a DAX calculated column (`High Risk Flag`) flagging customers on Month-to-Month contracts with `<= 12` months tenure, no `Online Security`, and above-average `Monthly Charge` as `"High Risk"`. |
| **Data&nbsp;structure** | One row per customer (`7,043` rows): demographics, zip code population, services, contract and billing, charges and revenue, current status, risk tier, and—for churned customers—churn category and reason. |
| **Analysis&nbsp;&amp;&nbsp;visuals** | DAX measures, KPI cards, churn-rate charts by segment, a churn reason table, and slicers on one dashboard page. |

## 📚Dataset
- **Source:** Telecom customer churn dataset, 7,043 customers and 38 fields, with a customer status as at the end of Q2 2022. Add the source link here.
- **Customer status:** Stayed (4,720), Churned (1,869) and Joined (454).
- **Field groups:**
   - **Demographics and location:** `Gender`, `Age`, `Married`, `Number of Dependents`, `City`, `Zip Code`, `Latitude`, `Longitude`
   - **Services:** `Phone Service`, `Multiple Lines`, `Internet Service`, `Internet Type`, `Online Security`, `Online Backup`, `Device Protection Plan`, `Premium Tech Support`, `Streaming TV`, `Movies` and `Music`, `Unlimited Data`
   - **Contract and billing:** `Contract`, `Paperless Billing`, `Payment Method`, `Offer`, `Monthly Charge`
   - **Revenue:** `Total Charges`, `Total Refunds`, `Total Extra Data Charges`, `Total Long Distance Charges`, `Total Revenue`
   - **Churn:** `Customer Status`, `Churn Category`, `Churn Reason`
= Field definitions are in [**telecom_churn_data_dictionary.csv.**](https://github.com/Adaeze-Jennifer/telecom-customer-churn-dashboard/blob/main/project%20files/telecom_churn_data_dictionary.csv)

## ☑️Business questions answered
- How many customers churned, and what is the churn rate?
- Which contract types, internet types and payment methods have the highest churn?
- How does churn change with customer tenure?
- Why do customers leave (churn category and specific reason)?
- How much revenue has been lost to churn, and how much is still at risk among high-risk customers who are still active?
- Do gender and add-on services affect churn?

## 📈 Key Analytical Findings
| S/N | Area | Result |
| :---: | :--- | :--- |
| 1 | **Overall** | **1,869** churned of **7,043** customers (**26.54%**); **454** customers joined in the quarter |
| 2 | **Contract** | **Month-to-month** 45.84%, one year 10.71%, two year 2.55% |
| 3 | **Internet&nbsp;type** | **Fiber Optic** 40.72%, Cable 25.66%, DSL 18.58%, no internet 7.40% |
| 4 | **Tenure** | **0–12 months** 47.44%, 13–24 months 28.71%, 25–48 months 20.39%, 49–72 months 9.51% |
| 5 | **Payment&nbsp;method** | **Mailed check** 36.88%, bank withdrawal 34.00%, credit card 14.48% |
| 6 | **Billing** | **Paperless billing** 33.57% vs. 16.33% without |
| 7 | **Support&nbsp;add-ons** | **No Premium Tech Support** 41.64% vs. 15.17% with it |
| 8 | **Churn&nbsp;reasons** | **Competitor** 45.0%, Dissatisfaction 17.2%, Attitude 16.8%, Price 11.3%, Other 9.7% |
| 9 | **Gender** | Female **26.92%**, male **26.16%**, so gender is not a driver |
| 10 | **Marketing&nbsp;offer** | **Offer E** 52.92%, Offer D 26.74%, Offer C 22.89%, Offer B 12.26%, Offer A 6.73%; no offer 27.11% |
| 11 | **High-risk&nbsp;profile** | **820** customers meet the `High Risk Flag`, and **73.54%** of them churned. **137** are still active, paying **$10.89K** a month |

### Top churn reasons: 
Competitor had better devices (313 customers), competitor made a better offer (311), attitude of support person (220), competitor offered more data (117) and higher download speeds (100).

## 📊Insights and Business Implication
- **Churn is mostly a new-customer, flexible-contract problem.** Customers without a long contract and in their first year account for most exits.
- **Competitors, not price, are the main threat.** Leaving customers point to devices, offers, data and speed, so discounting alone is unlikely to fix it.
- **Fiber Optic needs a closer look.** It is the biggest internet segment and the highest-churning one, so the cause (service quality, price or competitor offers) is worth investigating.
- **Service add-ons go with lower churn.** Customers with Premium Tech Support or Online Security churn far less than those without. This is an association, so it needs testing before treating the add-ons as a cause.

## 💡Recommendations
1. **Move month-to-month customers onto longer contracts** with discounts, device upgrades or bundled add-ons.
2. **Investigate Fiber Optic churn:** compare service quality, pricing and competitor offers in these areas.
3. **Build a first-year retention program** with onboarding checks, early support and loyalty offers.
4. **Test bundling support and security add-ons** for at-risk customers, and measure whether churn falls.
5. **Match competitor offers on devices and data,** and review customer service quality, since attitude is a top-three reason.
6. **Review payment and billing journeys,** especially mailed check, bank withdrawal and paperless billing, where churn is high.
7. **Contact the 137 still-active high-risk customers first,** since they match the profile of customers who have already left and pay $10.89K a month (about $130.6K a year).

## ⚠️Limitations
> [!NOTE]
> The data is a single quarter (Q2 2022) in California, so it does not show trends over time or other markets.
> 
> Findings show association, not cause. For example, add-on services may reflect more engaged customers.
>
> Churn reasons are only recorded for customers who left, so they cannot be compared with customers who stayed.
> 
> Revenue lost to churn is the total revenue collected to date from churned customers, not a forecast of future loss. Monthly revenue at risk uses current monthly charges, and the annual figure is that amount multiplied by 12.
>
>  Churn rate here includes customers who joined in the quarter in the base (26.54%). Excluding them gives 28.37%.

## 📊Dashboard features
- **KPI cards:** Total Customers, Churn Rate, Revenue Lost to Churn, Monthly Revenue at Risk and Avg Tenure (Churned)
- **Charts:** contract type distribution, churn by churn category, churn rate by contract, internet type, premium tech support and tenure
- **Table:** churn reason by category
- **Slicers:** Payment Method, Internet Type, Offer and Unlimited Data
- **DAX measures:** Total Customers, Churn Rate, Avg Tenure (Churned), Avg Tenure (Stayed) and Avg Age, plus two revenue measures:
  - **Revenue Lost to Churn:** total revenue from churned customers ($3.68M)
  - **Monthly Revenue at Risk:** the monthly charges of customers who stayed and carry a High Risk flag ($10.89K per month, about $130.6K a year). The High Risk Flag column marks customers on a month-to-month contract with 12 months of tenure or less, no Online Security and a monthly charge above the average ($63.60).

## 📂 Repository Structure

```text
├── images/
│   └── telecom_customer_churn_dashboard.png
├── project files/
│   ├── telecom_churn_data_dictionary.csv
│   ├── telecom_churn_raw_dataset.csv
│   └── telecom_customer_churn_dashboard.pbix
└── README.md
```

## 📒 Project Files

| File | Description |
| :--- | :--- |
| [**telecom_customer_churn_dashboard.pbix**](https://github.com/Adaeze-Jennifer/telecom-customer-churn-dashboard/blob/main/project%20files/telecom_customer_churn_dashboard.pbix) | Power BI report containing the data model, DAX measures, and interactive visuals (open in Power BI Desktop). |
| [**telecom_churn_raw_dataset.csv**](https://github.com/Adaeze-Jennifer/telecom-customer-churn-dashboard/blob/main/project%20files/telecom_churn_raw_dataset.csv) | Raw telecom customer churn dataset (`7,043` customer records). |
| [**telecom_churn_data_dictionary.csv**](https://github.com/Adaeze-Jennifer/telecom-customer-churn-dashboard/blob/main/project%20files/telecom_churn_data_dictionary.csv) | Field definitions and metadata explaining every dataset column. |
| [**telecom_customer_churn_dashboard.png**](https://github.com/Adaeze-Jennifer/telecom-customer-churn-dashboard/blob/main/images/telecom_customer_churn_dashboard.png) | High-resolution screenshot of the final Power BI dashboard. |
| [**README.md**](#top) | Executive summary, methodology, key findings, business implications, and recommendations. |

### 👤 Contact & Connection
> **Name** Adaeze Jennifer Onuigbo
> 
> **Role** Data Analyst & Business Intelligence Analyst
> 
> **Connect** [Email](mailto:adaezeonuigbo15@gmail.com) | [LinkedIn](https://www.linkedin.com/in/adaezeonuigbo) | [GitHub](https://github.com/Adaeze-Jennifer) |

[↑ Back to Top](#top)
