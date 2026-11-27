# Olist E-commerce — Sales & Delivery Dashboard (Power BI)

A two-page Power BI report on ~100K orders from a Brazilian online marketplace (2016–2018).
Built end-to-end: data cleaning in Power Query, a star-schema model, DAX measures and business insights.

![Sales Overview](sales_overview.png)

![Delivery Performance](delivery.png)

## Key insights

1. **Revenue grew ~9× during 2017, then plateaued in 2018.**
   Monthly revenue rose from ~112K BRL (Jan 2017) to ~979K BRL (Nov 2017, the Black Friday month). In 2018 it stayed at roughly 0.85–1.0M BRL per month.

2. **Two categories lead the market.**
   Health Beauty (1.11M BRL) and Watches Gifts (1.09M BRL) are far ahead. #10, Garden Tools, brings 0.45M BRL, 2.5× less than the leader.

3. **Almost every customer buys only once.**
   ~90K delivered orders vs ~90K unique customers in the same period. Retention (repeat purchases) is a clear growth opportunity.
   *Note: customers are counted across all order statuses, so the comparison is approximate.*

4. **Delivery breaks under peak load.**
   Overall, 7.97% of orders arrive late and average delivery takes 12.8 days. But the late-delivery share jumped from ~5% to 14% after Black Friday 2017 and peaked at 21% in March 2018.

5. **Late delivery rate varies 5× across states: from ~5% (PR, SP) to 25% (AL).**
   The worst states are in the Northeast, far from the main seller hub in São Paulo. This suggests distance is a key driver, with Rio de Janeiro as a notable exception.
   *This is a hypothesis: seller locations are not analysed yet (see Next steps).*

## Data quality findings and how I handled them

| Issue | Impact | How I handled it |
|---|---|---|
| 461 canceled orders still have items | Raw revenue is inflated | All KPIs use **delivered orders only** (`Revenue Delivered`, `Orders Delivered`) |
| 775 orders have no items (mostly status `unavailable`) | Orders without revenue | Excluded by item-based measures |
| 2016 has very few orders; Aug–Oct 2018 are incomplete in the extract | Misleading start and end of trends | Report-level filter: **Jan 2017 – Jul 2018** |
| Orders still in transit at export time are not "delivered" yet | Late share for the latest months is understated (Jul 2018: 4.5%) | Flagged in the report; no "improvement" claimed |
| Some products have no category or no English translation | Products lost with an inner/right join | **Left Outer** join; missing categories labelled `unknown` (~180K BRL revenue) |
| A few delivered orders have no delivery date | Wrong delivery-time averages | Handled in DAX with `ISBLANK` |
| Some states have very few orders | Unstable percentages (3 late of 20 = 15%) | State chart shows only states with **300+ delivered orders** |

## How it's built

- **Power Query:** column types with the correct locale; Portuguese → English category names via a Left Outer merge; a duplicated header row removed from the translation table; category labels cleaned (`health_beauty` → `Health Beauty`).
- **Model:** star schema with orders, order items, customers and products, plus a DAX **Date table** (marked as a date table).
- **DAX:**
  - measures: `Revenue Delivered`, `Orders Delivered`, `AOV Delivered`, `Customers`, `Avg Delivery Days`, `Late Share %`;
  - calculated columns: `Delivery Days`, `IS LATE`.

Example: the share of late orders is the average of a 0/1 flag:

```DAX
Late Share % =
CALCULATE(
    AVERAGE(olist_orders_dataset[IS LATE]),
    olist_orders_dataset[order_status] = "delivered"
)
```

## Next steps

- Add the sellers table to test the distance hypothesis (seller state → customer state).
- Cohort analysis of repeat customers.
- Review scores vs late deliveries: do late orders get worse reviews?

## Files

- `Olist_Dashboard.pdf`: static export of both pages
- `olist_dashboard.pbix`: the Power BI file (opens in the free Power BI Desktop)

## Data

[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) (Kaggle), licensed CC BY-NC-SA 4.0. Currency: BRL.

## Tools

Power BI Desktop (Power Query, DAX), Excel.
