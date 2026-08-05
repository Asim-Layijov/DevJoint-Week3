# Power BI Sales & Target Analysis

## Overview
This Power BI project provides a comprehensive analysis of sales performance against targets, geographic distribution, and profit margins.

## Data Model
The project uses a Snowflake Schema connecting `FactSales`, `FactSalesTarget`, `DimProduct`, `DimCategory`, `DimCustomer`, `DimGeography`, `DimEmployee`, and `DimDate2`.

![Data Model](<img width="1127" height="746" alt="Снимок экрана 2026-08-06 010406" src="https://github.com/user-attachments/assets/1b237aa0-f154-451c-a183-d51c46aab008" />
)

## Key Measures (DAX)
- **Total Sales**: `Total Sales = SUM(FactSales[SalesAmount])`
- **Target Execution %**: `Target Execution % = DIVIDE([Total Sales], SUM(FactSalesTarget[TargetSalesAmount]), 0)`
- **Profit Margin %**: `Profit Margin % = DIVIDE([Total Profit], [Total Sales], 0)`

## Visualizations
1. **Line Chart**: Sales trend analysis over time.
2. **Clustered Bar Chart**: Comparison between actual sales and targets by category.
3. **Map Visual**: Geographic sales performance across regions.
4. **Donut Chart**: Sales distribution share by channel.
5. **KPI Cards & Interactive Slicers**: Executive summary metrics and dynamic filtering.
