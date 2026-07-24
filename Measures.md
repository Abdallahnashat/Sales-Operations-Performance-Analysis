# 📈 Measures

This document lists each measure in the model with a concise, business-friendly description and the DAX formula.

---

## Table of Contents

- Revenue
- TotalCost
- Profit
- TotalOrders
- #qty
- TotalDiscount
- AvgDelevaryTime
- GM%
- YoY_Rev
- PY_Rev
- rev_details
- PY_cost
- YOY_cost
- cost_details
- PY_Profit
- YOY_Profit
- Profit_Details
- PY_orders
- YOY_Order
- Order_Details
- #Customers
- InActiveCustomers
- AOV
- DateFirst
- YOY_GM%
- ProfitOTDetails
- GM%Cost
- YOY%Cost
- CostOTDetails
- YTD_Revenue
- MOM_revenue
- ReturnAmount
- #ReturnedOrders
- ReturnedQTY
- #ReturnedCustomers
- VarlyCustomers
- VarLYAOV
- RNK_CUS_rev
- TOPNTitle
- DrillTh_Title
- RPC
- YTD_Time_Title
- Something_by_Time_Title
- MOM_Profit
- MOM_Cost
- MOM
- YOY
- Measure
- YTD_Profit
- YTD_cost
- %ReturnOfTotal_Cus
- %ReturnOfTotal_Rev
- %ReturnOfTotal_QTY
- %ReturnOfTotal_orders
- RevArrow
- ProfitArrow
- YOYProfitColor
- CostArrow
- costcolortTime
- orderArrow
- arrow_cost
- arrow_orders
- arrow_Profit
- arrow_rev
- cost_color
- filter_shape
- orders_color
- profit_color
- rev_color
- OverView_Title
- VarRev
- newarro
- YoY_Det
- YoY_Det_P
- YoY_Det_O
- YoY_Det_C
- TooltipTitle
- ToolTip_Rev
- ToolTip_GM

---

### Revenue
- Business logic: Total sales revenue.
- DAX:
```dax
SUM(SalesDetails[Sales Amount])
```

### TotalCost
- Business logic: Total cost of goods sold.
- DAX:
```dax
SUM(SalesDetails[TotalCost])
```

### Profit
- Business logic: Gross profit = Revenue minus TotalCost.
- DAX:
```dax
[Revenue]-[TotalCost]
```

### TotalOrders
- Business logic: Number of distinct sales orders.
- DAX:
```dax
DISTINCTCOUNT(SalesDetails[SalesOrderNumber])
```

### #qty
- Business logic: Total units sold (order quantity).
- DAX:
```dax
SUM(SalesDetails[OrderQuantity])
```

### TotalDiscount
- Business logic: Total discount amount given across orders.
- DAX:
```dax
SUM(SalesDetails[Discount Amount])
```

### AvgDelevaryTime
- Business logic: Average number of days between order date and ship date.
- DAX:
```dax
AVERAGEX (
    SalesDetails,
    DATEDIFF (SalesDetails[ShipDate], SalesDetails[OrderDate],  DAY )
)
```

### GM%
- Business logic: Gross margin = Profit as a percent of Revenue.
- DAX:
```dax
DIVIDE([Profit],[Revenue],0)
```

### YoY_Rev
- Business logic: Revenue percent change vs previous year.
- DAX:
```dax
DIVIDE (
    [Revenue] - [PY_Rev],
    [PY_Rev],
    0
)
```

### PY_Rev
- Business logic: Revenue for the previous year.
- DAX:
```dax
CALCULATE([Revenue],PREVIOUSYEAR(DimDate[Date]))
```

### rev_details
- Business logic: Formatted text showing previous-year revenue, displayed only when a specific (non-2010) year is selected.
- DAX:
```dax
IF (
    AND ( ISFILTERED ( DimDate[Year] ),SELECTEDVALUE ( DimDate[Year] ) <> 2010 ),
    " PY: "&FORMAT ( [PY_Rev], "$#,0" ),
    ""
)
```

### PY_cost
- Business logic: Total cost for the previous year.
- DAX:
```dax
CALCULATE ( [TotalCost], PREVIOUSYEAR ( DimDate[Date] ) )
```

### YOY_cost
- Business logic: Cost percent change vs previous year.
- DAX:
```dax
DIVIDE ( [TotalCost] - [PY_cost], [PY_cost], 0 )
```

### cost_details
- Business logic: Formatted text showing previous-year cost, displayed only when a specific (non-2010) year is selected.
- DAX:
```dax
IF (
    AND ( ISFILTERED ( DimDate[Year] ), SELECTEDVALUE ( DimDate[Year] ) <> 2010 ),
    "PY: "&FORMAT ( [PY_cost], "$#,0" ) ,
    ""
)
```

### PY_Profit
- Business logic: Profit for the previous year.
- DAX:
```dax
CALCULATE([Profit],PREVIOUSYEAR(DimDate[Date]))
```

### YOY_Profit
- Business logic: Profit percent change vs previous year.
- DAX:
```dax
DIVIDE([Profit]-[PY_Profit],[PY_Profit],0)
```

### Profit_Details
- Business logic: Formatted text showing previous-year profit, displayed only when a specific (non-2010) year is selected.
- DAX:
```dax
IF (
    AND ( ISFILTERED ( DimDate[Year] ), SELECTEDVALUE ( DimDate[Year] ) <> 2010 ),
    "PY: "&FORMAT ( [PY_Profit], "$#,0" ) ,
    ""
)
```

### PY_orders
- Business logic: Number of orders in the previous year.
- DAX:
```dax
CALCULATE([TotalOrders],PREVIOUSYEAR(DimDate[Date]))
```

### YOY_Order
- Business logic: Orders percent change vs previous year.
- DAX:
```dax
DIVIDE([TotalOrders]-[PY_orders],[PY_orders],0)
```

### Order_Details
- Business logic: Formatted text showing previous-year order count, displayed only when a specific (non-2010) year is selected.
- DAX:
```dax
IF (
    AND ( ISFILTERED ( DimDate[Year] ), SELECTEDVALUE ( DimDate[Year] ) <> 2010 ),
    "PY:"&FORMAT ( [PY_orders], "#,0" ) ,
    ""
)
```

### #Customers
- Business logic: Number of unique customers who placed orders.
- DAX:
```dax
DISTINCTCOUNT(SalesDetails[CustomerKey])
```

### InActiveCustomers
- Business logic: Number of customers with no orders in the current context (total customers minus active customers).
- DAX:
```dax
COUNT(Customers[CustomerKey])-[#Customers]
```

### AOV
- Business logic: Average Order Value = Revenue divided by number of orders.
- DAX:
```dax
DIVIDE([Revenue],[TotalOrders],0)
```

### DateFirst
- Business logic: Year of the earliest order in the dataset.
- DAX:
```dax
year(min(SalesDetails[OrderDate]))
```

### YOY_GM%
- Business logic: Change in gross margin percentage vs the same period last year (in percentage points).
- DAX:
```dax
var CurrenGM=[GM%]
    var PYGM=CALCULATE([GM%],DATEADD(DimDate[Date],-1,YEAR))
return CurrenGM-PYGM
```

### ProfitOTDetails
- Business logic: Formatted text combining GM% and its YoY change, displayed only when a specific (non-2010) year is selected.
- DAX:
```dax
if(
    AND(ISFILTERED(DimDate[Year]),SELECTEDVALUE(DimDate[Year])<>2010),
    "GM%: "&FORMAT([GM%],"#0.0%")&"  "&"YOYGM%: " &FORMAT([YOY_GM%],"#0.0%"),
    ""
)
```

### GM%Cost
- Business logic: Cost as a percent of Revenue.
- DAX:
```dax
DIVIDE([TotalCost],[Revenue],0)
```

### YOY%Cost
- Business logic: Change in cost-to-revenue ratio vs the same period last year (in percentage points).
- DAX:
```dax
var GMCost=[GM%Cost]
    var LYGMcost=CALCULATE([GM%Cost],DATEADD(DimDate[Date],-1,YEAR))
return GMCost-LYGMcost
```

### CostOTDetails
- Business logic: Formatted text combining cost ratio and its YoY change, displayed only when a specific (non-2010) year is selected.
- DAX:
```dax
IF (
    AND ( ISFILTERED ( DimDate[Year] ), SELECTEDVALUE ( DimDate[Year] ) <> 2010 ),
    "GM%: " & FORMAT ( [GM%Cost], "#0.0%" ) & "  YOY:  "
        & FORMAT ( [YOY%Cost], "#0.0%" ),
    ""
)
```

### YTD_Revenue
- Business logic: Year-to-date revenue (running total up to the last date in context).
- DAX:
```dax
CALCULATE (
    [Revenue],
    FILTER ( ALL ( DimDate[Date] ), DimDate[Date] <= MAX ( DimDate[Date] ) )
)
```

### MOM_revenue
- Business logic: Month-over-month percent change in revenue.
- DAX:
```dax
DIVIDE (
    [Revenue] - CALCULATE ( [Revenue], PREVIOUSMONTH ( DimDate[Date] ) ),
    CALCULATE ( [Revenue], PREVIOUSMONTH ( DimDate[Date] ) )
)
```

### ReturnAmount
- Business logic: Total value of returned sales.
- DAX:
```dax
SUM(SalesReturns[ReturnAmount])
```

### #ReturnedOrders
- Business logic: Number of distinct orders that had returns.
- DAX:
```dax
DISTINCTCOUNT(SalesReturns[SalesOrderNumber])
```

### ReturnedQTY
- Business logic: Total quantity of returned items.
- DAX:
```dax
SUM(SalesReturns[ReturnQuantity])
```

### #ReturnedCustomers
- Business logic: Number of distinct customers who made a return.
- DAX:
```dax
DISTINCTCOUNT(SalesReturns[CustomerKey])
```

### VarlyCustomers
- Business logic: Absolute change in number of customers vs the same period last year.
- DAX:
```dax
[#Customers] - CALCULATE ( [#Customers], SAMEPERIODLASTYEAR ( DimDate[Date] ) )
```

### VarLYAOV
- Business logic: Absolute change in Average Order Value vs the same period last year.
- DAX:
```dax
[AOV] - CALCULATE ( [AOV], SAMEPERIODLASTYEAR ( DimDate[Date] ) )
```

### RNK_CUS_rev
- Business logic: Revenue for customers ranked within the selected Top N (dynamic parameter), used to isolate top-customer contribution.
- DAX:
```dax
IF (
    RANKX ( ALL ( Customers[Customer] ), [Revenue],, DESC, DENSE ) <= 'TOPN'[Parameter Value],
    [Revenue]
)
```

### TOPNTitle
- Business logic: Dynamic title string reflecting the selected Top N customers parameter.
- DAX:
```dax
"Top "&'TOPN'[Parameter Value]&" Customer By Revenue"
```

### DrillTh_Title
- Business logic: Dynamic drill-through title showing selected region and year.
- DAX:
```dax
"Details For "&SELECTEDVALUE(Customers[Region])&" in "&SELECTEDVALUE(DimDate[Year])
```

### RPC
- Business logic: Switchable metric (Revenue/Profit/Cost) based on the selected Time Analysis parameter.
- DAX:
```dax
IF (
    SELECTEDVALUE ( TimeAmalysis[Parameter Order] ) = 0,
    [Revenue],
    IF (
        SELECTEDVALUE ( TimeAmalysis[Parameter Order] ) = 1,
        [Profit],
        [TotalCost]
    )
)
```

### YTD_Time_Title
- Business logic: Dynamic YTD title label based on the selected Time Analysis parameter.
- DAX:
```dax
IF (
    SELECTEDVALUE ( TimeAmalysis[Parameter Order] ) = 0,
    "Revenue YTD",
    IF (
        SELECTEDVALUE ( TimeAmalysis[Parameter Order] ) = 1,
        "Profit YTD",
        "Cost YTD"
    )
)
```

### Something_by_Time_Title
- Business logic: Dynamic "by Month" chart title label based on the selected Time Analysis parameter.
- DAX:
```dax
IF (
    SELECTEDVALUE ( TimeAmalysis[Parameter Order] ) = 0,
    "Revenue By Month",
    IF (
        SELECTEDVALUE ( TimeAmalysis[Parameter Order] ) = 1,
        "Profit By Month",
        "Cost By Month"
    )
)
```

### MOM_Profit
- Business logic: Month-over-month percent change in profit.
- DAX:
```dax
DIVIDE (
    [Profit] - CALCULATE ( [Profit], PREVIOUSMONTH ( DimDate[Date] ) ),
    CALCULATE ( [Profit], PREVIOUSMONTH ( DimDate[Date] ) )
)
```

### MOM_Cost
- Business logic: Month-over-month percent change in cost.
- DAX:
```dax
DIVIDE (
    [TotalCost] - CALCULATE ( [TotalCost], PREVIOUSMONTH ( DimDate[Date] ) ),
    CALCULATE ( [TotalCost], PREVIOUSMONTH ( DimDate[Date] ) )
)
```

### MOM
- Business logic: Switchable month-over-month metric (Revenue/Profit/Cost) based on the selected Time Analysis parameter.
- DAX:
```dax
IF (
    SELECTEDVALUE ( TimeAmalysis[Parameter Order] ) = 0,
    [MOM_revenue],
    IF (
        SELECTEDVALUE ( TimeAmalysis[Parameter Order] ) = 1,
        [MOM_revenue],
        [MOM_Cost]
    )
)
```

### YOY
- Business logic: Switchable year-over-year metric (Revenue/Profit/Cost) based on the selected Time Analysis parameter.
- DAX:
```dax
IF (
    SELECTEDVALUE ( TimeAmalysis[Parameter Order] ) = 0,
    [YoY_Rev],
    IF (
        SELECTEDVALUE ( TimeAmalysis[Parameter Order] ) = 1,
        [YOY_Profit],
        [YOY_cost]
    )
)
```

### Measure
- Business logic: (No expression defined) Placeholder measure, likely used as a base/reference for a field parameter.
- DAX:
```dax

```

### YTD_Profit
- Business logic: Year-to-date profit (running total up to the last date in context).
- DAX:
```dax
CALCULATE (
    [Profit],
    FILTER ( ALL ( DimDate[Date] ), DimDate[Date] <= MAX ( DimDate[Date] ) )
)
```

### YTD_cost
- Business logic: Year-to-date cost (running total up to the last date in context).
- DAX:
```dax
CALCULATE (
    [TotalCost],
    FILTER ( ALL ( DimDate[Date] ), DimDate[Date] <= MAX ( DimDate[Date] ) )
)
```

### %ReturnOfTotal_Cus
- Business logic: Percent of total customers who made a return.
- DAX:
```dax
DIVIDE([#ReturnedCustomers],[#Customers],0)
```

### %ReturnOfTotal_Rev
- Business logic: Percent of total revenue lost to returns.
- DAX:
```dax
DIVIDE([ReturnAmount],[Revenue],0)
```

### %ReturnOfTotal_QTY
- Business logic: Percent of total quantity sold that was returned.
- DAX:
```dax
DIVIDE([ReturnedQTY],[#qty],0)
```

### %ReturnOfTotal_orders
- Business logic: Percent of total orders that included a return.
- DAX:
```dax
DIVIDE([#ReturnedOrders],[TotalOrders],0)
```

### arrow_cost
- Business logic: Up/down arrow symbol indicating whether cost increased or decreased vs previous year, shown only when a specific (non-2010) year is selected.
- DAX:
```dax
IF (
    AND ( ISFILTERED ( DimDate[Year] ), SELECTEDVALUE ( DimDate[Year] ) <> 2010 ),
    IF ( [TotalCost] - [PY_cost] > 0, UNICHAR ( 9650 ), UNICHAR ( 9660 ) ),
    ""
)
```

### arrow_orders
- Business logic: Up/down arrow symbol indicating whether order count increased or decreased vs previous year, shown only when a specific (non-2010) year is selected.
- DAX:
```dax
IF (
    AND ( ISFILTERED ( DimDate[Year] ), SELECTEDVALUE ( DimDate[Year] ) <> 2010 ),
    IF ( [TotalOrders] - [PY_orders] > 0, UNICHAR ( 9650 ), UNICHAR ( 9660 ) ),
    ""
)
```

### arrow_Profit
- Business logic: Up/down arrow symbol indicating whether profit increased or decreased vs previous year, shown only when a specific (non-2010) year is selected.
- DAX:
```dax
IF (
    AND ( ISFILTERED ( DimDate[Year] ), SELECTEDVALUE ( DimDate[Year] ) <> 2010 ),
    IF ( [Profit] - [PY_Profit] > 0, UNICHAR ( 9650 ), UNICHAR ( 9660 ) ),
    ""
)
```

### arrow_rev
- Business logic: Up/down arrow symbol indicating whether revenue increased or decreased vs previous year, shown only when a specific (non-2010) year is selected.
- DAX:
```dax
IF (
    AND ( ISFILTERED ( DimDate[Year] ), SELECTEDVALUE ( DimDate[Year] ) <> 2010 ),
    IF ( [Revenue] - [PY_Rev] > 0, UNICHAR ( 9650 ), UNICHAR ( 9660 ) ),
    ""
)
```

### cost_color
- Business logic: Color-coding flag (1 = increase, 2 = decrease) for cost vs previous year, used to drive conditional formatting.
- DAX:
```dax
if([TotalCost]-[PY_cost]>0,1,2)
```

### filter_shape
- Business logic: Flag (1 = a year filter is applied, 2 = no year filter) used to control visual shape/design based on filter context.
- DAX:
```dax
if(ISFILTERED(DimDate[Year]),1,2)
```

### orders_color
- Business logic: Color-coding flag (1 = increase, 2 = decrease) for order count vs previous year, used to drive conditional formatting.
- DAX:
```dax
if([TotalOrders]-[PY_orders]>0,1,2)
```

### profit_color
- Business logic: Color-coding flag (1 = increase, 2 = decrease) for profit vs previous year, used to drive conditional formatting.
- DAX:
```dax
if([Profit]-[PY_Profit]>0,1,2)
```

### rev_color
- Business logic: Color-coding flag (1 = increase, 2 = decrease) for revenue vs previous year, used to drive conditional formatting.
- DAX:
```dax
if([Revenue]-[PY_Rev]>0,1,2)
```

### OverView_Title
- Business logic: Dynamic report title that reflects the selected year, product category, and continent filters, falling back to a generic title when nothing is filtered.
- DAX:
```dax
IF (
    ISFILTERED ( DimDate[Year] ) || ISFILTERED ( Customers[BusinessType] )
        || ISFILTERED ( Customers[Continent] ),
    "Revenue Analysis " & SELECTEDVALUE ( DimDate[Year], "" ) & " "
        & SELECTEDVALUE ( 'Product'[CategoryName], "" ) & " "
        & SELECTEDVALUE ( Customers[Continent], "" ),
    "Revenue Analysis"
)
```

### VarRev
- Business logic: Absolute change in revenue vs previous year.
- DAX:
```dax
[Revenue]-[PY_Rev]
```

### newarro
- Business logic: Static diagonal arrow symbol (↗) used as a decorative/design element.
- DAX:
```dax
UNICHAR(8599)
```

### YoY_Det
- Business logic: Formatted text showing revenue YoY percent change, displayed only when a specific (non-2010) year is selected.
- DAX:
```dax
IF (
    AND ( ISFILTERED ( DimDate[Year] ),SELECTEDVALUE ( DimDate[Year] ) <> 2010 ),
    " YOY: "&FORMAT ( [YoY_Rev], "$#0.0%" ),
    ""
)
```

### YoY_Det_P
- Business logic: Formatted text showing profit YoY percent change, displayed only when a specific (non-2010) year is selected.
- DAX:
```dax
IF (
    AND ( ISFILTERED ( DimDate[Year] ),SELECTEDVALUE ( DimDate[Year] ) <> 2010 ),
     " YOY: " & FORMAT ( [YOY_Profit], "#0.0%" ),
    ""
)
```

### YoY_Det_O
- Business logic: Formatted text showing orders YoY percent change, displayed only when a specific (non-2010) year is selected.
- DAX:
```dax
IF (
    AND ( ISFILTERED ( DimDate[Year] ),SELECTEDVALUE ( DimDate[Year] ) <> 2010 ),
     " YOY:  " & FORMAT ( [YOY_Order], "#0.0%" ),
    ""
)
```

### YoY_Det_C
- Business logic: Formatted text showing cost YoY percent change, displayed only when a specific (non-2010) year is selected.
- DAX:
```dax
IF (
    AND ( ISFILTERED ( DimDate[Year] ),SELECTEDVALUE ( DimDate[Year] ) <> 2010 ),
     " YOY: " & FORMAT ( [YOY_cost], "#0.0%" ),
    ""
)
```

### TooltipTitle
- Business logic: Selected product subcategory name, used as a tooltip header.
- DAX:
```dax
SELECTEDVALUE('Product'[SubcategoryName])
```

### ToolTip_Rev
- Business logic: Revenue for the selected product subcategory, used inside a tooltip.
- DAX:
```dax
CALCULATE([Revenue],'Product'[SubcategoryName]=SELECTEDVALUE('Product'[SubcategoryName]))
```

### ToolTip_GM
- Business logic: Gross margin percentage for the selected product subcategory, used inside a tooltip.
- DAX:
```dax
CALCULATE([GM%],'Product'[SubcategoryName]=SELECTEDVALUE('Product'[SubcategoryName]))
```

