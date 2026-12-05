# Asian Paints Sales Analytics Dashboard (Power BI)

An interactive 5-page Power BI dashboard built on a star-schema dataset for Asian Paints. It covers sales, profit, products, regions, customers, dealers, targets, inventory and marketing.

## Files

| File | Purpose |
|---|---|
| `AsianPaints_Dataset_and_Dashboard_Completed.pbix` | The dashboard and its data model (open in Power BI Desktop) |
| `AsianPaints_Theme.json` | Optional brand colour theme (red/orange palette) |
| `README.md` | This file |

## Screenshots

![Page 1 - Executive Overview] <img width="1275" height="707" alt="Page 1" src="https://github.com/user-attachments/assets/580322da-8506-48a6-973b-cb968358c176" />

![Page 2 - Product Performance] <img width="1318" height="711" alt="Page 2" src="https://github.com/user-attachments/assets/899d2914-0cb9-448d-9c8d-dba650b91fcc" />

![Page 3 - Region & Customers] <img width="1322" height="712" alt="Page 3" src="https://github.com/user-attachments/assets/e25bd51a-7184-4348-985c-1c52c74617ce" />

![Page 4 - Targets & Inventory] <img width="1300" height="712" alt="Page 4" src="https://github.com/user-attachments/assets/e62736e1-accc-44be-b4cc-5b4c4faaa42d" />

![Page 5 - Dealers & Marketing] <img width="1332" height="715" alt="Page 5" src="https://github.com/user-attachments/assets/19d0003c-dd9b-45f5-b74b-0a3cd5e393ea" />


## Requirements

- Power BI Desktop (free, Windows), November 2026 release or newer.
- No external data source is needed. All data is stored inside the .pbix file.

## Data model

**Fact tables:** FactSales (300,000 invoices), FactDealerVisits (100,000), FactInventory (100,000), FactTargets (30,000).
**Dimension tables:** DimProduct, DimRegion, DimDealer, DimCustomer, DimDate.
**Other tables:** ProductCostMaster (1:1 with DimProduct), MarketingCampaigns (standalone).
Data covers 2022 to 2025.

Relationships are many-to-one from each fact table to the dimensions: Sales to Product, Region, Dealer and Customer; Inventory and Targets to Product and Region; Dealer Visits to Dealer.

Main measures: Total Sales, Total NetSales, Total Profit, Total Cost, Total Discount, Total Invoices, Total RevenueTarget, Total ProfitTarget, Total OpeningStock, Total Closing Stock, Total Revenue Generated, Total Visitors, Total Budget, Total Spend, Remaining Budget, budget Utilization %.

## Dashboard pages

| Page | Content |
|---|---|
| 1. Executive Overview | Sales, Net Sales, Profit and Invoices; monthly trend, yearly comparison, Category and Zone breakdown |
| 2. Product Performance | Cost, Discount, Quantity and Avg Invoice Value; Category and SubCategory analysis, unit cost components |
| 3. Region & Customers | Sales, Profit, Invoices and Quantity; Region, State, Dealer Type and Customer Type views |
| 4. Targets & Inventory | Revenue and Profit targets vs actual by Region, State and Category; opening vs closing stock |
| 5. Dealers & Marketing | Dealer visit revenue by month, Visit Type, Dealer Type and State; marketing spend and budget utilization |

Each page has four dropdown filters at the top. Use the page buttons in the header to move between pages.
## Project Files
[Click here to view project files on Google Drive]
https://drive.google.com/drive/folders/1NbTQKV7V6xp0L1OQYilxA4RV34dUK_5q?usp=drive_link

## How to use

1. Open the .pbix file in Power BI Desktop.
2. (Optional) View > Themes > Browse for themes > select `AsianPaints_Theme.json`.
3. Use the dropdown filters and click chart elements to cross-filter other visuals on the same page.

## Known limitations

- **Targets are much larger than sales** in the source data (about 75 bn target vs about 7 bn sales), so target achievement looks very low. This is a dataset issue, not a dashboard error.
- **No date relationship:** DimDate is not linked to the fact tables, so Year filters apply only on pages 1, 2, 3 and 5, and page 4 has none.
- **Marketing cards are not filtered** by slicers because MarketingCampaigns has no relationships.
- The unit cost chart on page 2 uses master data and ignores the Region and Year filters.
- No percentage KPIs (Profit Margin %, Target Achievement %) are included. Add them in Desktop with New measure, for example:
  `Profit Margin % = DIVIDE([Total Profit], [Total NetSales])`

## Tools

Power BI Desktop, DAX, star-schema modelling.

## Author

Mohammad Taqi Panjwani
Computer Engineering, Government Engineering College (GEC) Bhavnagar, GTU
Data Analytics, Student At Red and White Skill Education, Bhavnagar
