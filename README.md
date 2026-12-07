# E-commerce Sales & Profit Dashboard (Power BI)

An interactive Power BI dashboard analyzing one year of Indian e-commerce orders (2018) across states, payment modes, categories and months, with a focus on **profitability**, not just revenue.

- **Dashboard:** [View dashboard screenshot](screenshots/dashboard.png)
- **Live report:** [Open interactive Power BI report](https://app.powerbi.com/groups/me/reports/3844f628-787d-4b71-ac0e-9d1364ccae74/a8a4f19991380b770fe3?experience=power-bi)
- **PDF export:** [View dashboard PDF](exports/dashboard.pdf)

## Objective

Find where revenue and profit come from, and which months and product lines lose money.

## Dataset

**Source:** Dataset provided with the tutorial *"Power BI Tutorial for Beginners | Power BI Dashboard Project in Hindi | Power BI Course 2023"* by Rishabh Mishra ([video](https://youtu.be/6cV3OwFrOkk)).

| Table | Rows | Columns |
|---|---:|---|
| `Orders` | 500 | Order ID, Order Date, CustomerName, State, City |
| `Details` | 1,500 | Order ID, Amount, Profit, Quantity, Category, Sub-Category, PaymentMode |

- One order has about three line items. `Orders` to `Details` is one-to-many on **Order ID**.
- Period: 1 Jan 2018 to 31 Dec 2018.
- 19 states, 3 categories, 17 sub-categories.
- Order Date format: `dd-mm-yyyy`.

## Acknowledgements

The dashboard follows the tutorial above. My changes and additions:

- Replaced the summed AOV column with a DAX measure, correcting AOV from 121K to ₹875.54.
- Added a Profit Margin % measure.
- Added Revenue by Month beside Profit by Month to compare them.
- Removed the Top N filter on sub-category so loss-making sub-categories are visible.

## Tools

- Power BI Desktop — data model, DAX and visuals
- Power Query — cleaning and transformation

## Key Metrics

| Metric | Value |
|---|---:|
| Total revenue | ₹437,771 |
| Total profit | ₹36,963 |
| Profit margin | 8.44% |
| Units sold | 5,615 |
| Orders | 500 |
| Average order value | ₹875.54 |

## DAX Measures

```DAX
Average Order Value =
DIVIDE(SUM(Details[Amount]), DISTINCTCOUNT(Orders[Order ID]))

Profit Margin % =
DIVIDE(SUM(Details[Profit]), SUM(Details[Amount]))

Total Orders =
DISTINCTCOUNT(Orders[Order ID])
```

AOV must be a ratio measure. Summing a per-row AOV column gave a meaningless 121K.

## Dashboard Features

- KPI cards: revenue, profit margin, units, average order value
- Revenue by state
- Units by payment mode
- Profit by month and revenue by month, side by side
- Profit by sub-category (all 17 shown, including loss-makers)
- Quarter slicer and state filter with cross-filtering across visuals

## Monthly Performance

| Month | Revenue (₹) | Profit (₹) | Margin | Orders |
|---|---:|---:|---:|---:|
| Jan | 61,632 | 9,684 | 15.7% | 61 |
| Feb | 38,962 | 8,465 | 21.7% | 54 |
| Mar | 60,694 | 7,793 | 12.8% | 58 |
| Apr | 34,330 | 4,192 | 12.2% | 44 |
| **May** | **29,093** | **-3,730** | **-12.8%** | **31** |
| Jun | 23,658 | 420 | 1.8% | 30 |
| **Jul** | **12,966** | **-2,138** | **-16.5%** | **31** |
| Aug | 31,492 | 2,068 | 6.6% | 31 |
| **Sep** | **27,283** | **-1,399** | **-5.1%** | **30** |
| Oct | 31,613 | 2,959 | 9.4% | 43 |
| Nov | 48,469 | 10,253 | 21.2% | 46 |
| **Dec** | **37,579** | **-1,604** | **-4.3%** | **41** |

## Findings

1. **Profit was negative in 4 of 12 months:** May, July, September and December.
2. **Revenue does not predict profit.** December (₹37.6K revenue) lost ₹1.6K, while February (₹39.0K revenue) earned ₹8.5K. Monthly margin ranged from -16.5% (July) to 21.7% (February).
3. **Sales were strongest in January and March** (about ₹61K each). July was weakest at ₹13.0K, with the same number of orders as May and August (31) but a much lower revenue per order (₹418 vs ₹875 overall).
4. **Electronics was loss-making in all four loss months** (May -₹2.5K, July -₹1.6K, September -₹0.9K, December -₹1.9K), though it was profitable over the full year (+₹13.2K). Within it, Phones (July -₹1.8K, December -₹1.3K) and Electronic Games (May -₹1.5K) were the largest drags. Furniture was also negative in May, July and December.
5. **Losses are widespread, not a few outliers.** 529 of 1,500 line items (35%) lost money, and gross losses (₹38.1K) nearly equal net profit (₹37.0K). In May, 73% of line items lost money. In July the five worst lines account for 62% of gross losses, so July is more concentrated.
6. **Profit is concentrated.** Printers and Bookcases generate ₹15.1K, 41% of total profit. Five sub-categories lose money: Furnishings (-₹806), Electronic Games (-₹644), Kurti (-₹401), Skirt (-₹315) and Leggings (-₹130). These small losses do not explain the monthly losses.
7. **Geography is concentrated.** Maharashtra contributes ₹102.5K (23% of revenue). With Madhya Pradesh (₹87.5K), the top two states make up 43%.
8. **Cash on Delivery is 44% of units sold**, followed by UPI at 21%.
9. **Category mix differs by units and revenue.** Clothing is 63% of units but 33% of revenue; Electronics is 21% of units but 38% of revenue. Margins are similar across categories (Clothing 9.2%, Furniture 8.2%, Electronics 7.9%).

## Limitations

- The dataset has no discount, cost or return columns. The analysis shows **where** losses occur (months, categories and sub-categories) but not **why**.
- One year of data (2018), so seasonality cannot be confirmed.
- This is a tutorial dataset, not real business data.

## Next Steps

- Check pricing and cost for Phones and Electronic Games, the sub-categories behind most Electronics losses.
- Compare COD against prepaid orders for returns and profit, if return data becomes available.

## How to Open

1. Download `Ecommerce_Sales_Dashboard.pbix`.
2. Open it in Power BI Desktop.

## Repository Structure

```text
├── Ecommerce_Sales_Dashboard.pbix
├── data/
│   ├── Orders.csv
│   └── Details.csv
├── screenshots/
│   └── dashboard.png
├── exports/
│   └── dashboard.pdf
└── README.md
```

## Author

Aditya [LinkedIn link] | [GitHub link]
