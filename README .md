# Indian Airlines Performance Dashboard (Power BI)

An interactive two-page Power BI dashboard comparing passenger traffic, ratings, punctuality and estimated profitability across five Indian airlines: Air India, Akasa Air, IndiGo, SpiceJet and Star Air.

## Project overview

This project turns 40,000 flight records into a two-page report. It helps answer:

- Which airlines carry the most passengers and earn the highest customer ratings?
- Which airlines are the most punctual, and which cancel the most?
- How do departure delays change month by month?
- Which airlines and routes are estimated to be the most profitable?

## Dataset

`Indian_Airlines_Dataset.xlsx` covers January 2023 to October 2026.

| Table           | Size                    | Contents                                                                                     |
| --------------- | ----------------------- | -------------------------------------------------------------------------------------------- |
| Flight_Data     | 40,000 rows, 38 columns | Flights, routes, delays, cancellations, passengers, fares, revenue, cost, fuel, CO2, ratings |
| Aircraft_Images | 5 rows, 5 columns       | Airline names, codes and aircraft images                                                     |

The tables are related on `Airline_Code`. The data covers 380 routes and 20 destination cities.

## Dashboard preview

**Page 1: Overview**
(image.png)
**Page 2: Operations**
(image-1.png)

## Features

- Airline, route and destination city filters
- Overview: total passengers, airline ratings, monthly passenger trend, passengers and estimated profit by airline
- Operations: on-time %, departure delay, cancellation rate, load factor, revenue, profit margin, average fare and complaints per 1,000 passengers
- Monthly delay trend and top 10 routes by estimated profit
- Custom background template

## Sample DAX measures

```dax
Ops OnTime Pct =
CALCULATE(AVERAGE(Flight_Data[On_Time_Flag]), Flight_Data[Cancelled_Flag] = 0) * 100

Ops Avg Delay =
CALCULATE(AVERAGE(Flight_Data[Departure_Delay_Min]), Flight_Data[Cancelled_Flag] = 0)

Ops Profit Cr =
DIVIDE(SUM(Flight_Data[Estimated_Profit_INR]), 10000000)
```

## Overall metrics

| Metric                  | Value     |
| ----------------------- | --------- |
| Revenue                 | ₹3,371 Cr |
| Estimated profit        | ₹1,841 Cr |
| On-time departures      | 40.3%     |
| Average departure delay | 26.5 min  |
| Cancellation rate       | 1.93%     |
| Load factor             | 83.2%     |

On-time, delay and load factor figures exclude cancelled flights.

## Key insights (all airlines, 2023 to October 2026)

- IndiGo is the most punctual (48.8% on-time departures)
- SpiceJet has the lowest on-time rate (25.9%) and the highest cancellation rate (3.8%)
- Star Air shows an estimated loss of about ₹58 Cr

_Profit figures are estimates from the dataset, not audited company financials._

## Tools used

Power BI Desktop, DAX, Excel

## How to open

1. Download `Airlines_analysis.pbix`.
2. Open it in Power BI Desktop.

## Repository structure

```
├── Airlines_analysis.pbix
├── Indian_Airlines_Dataset.xlsx
├── README.md
└── screenshots/
    ├── page1.png
    └── page2.png
```

## Author

Ayushi Yadav
