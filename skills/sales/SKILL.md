---
name: sales
description: Report OverZaki collected sales by period, channel and currency, top products by units, or gross order totals. Use for المبيعات المحصّلة، أداء القنوات، المنتجات الأكثر مبيعًا وقيمة الطلبات.
---

# Sales report

Read `get_store_guide` from OverZaki to check the connected store and available reports. Use aggregate results only. Reply in the merchant's language and keep names, channel labels and currencies faithful to the results.

1. For collected sales, call `get_analytics_report`. Use the requested `dateFrom` and `dateTo`. Date-only bounds include the full UTC days. For local calendar days use explicit offsets. Without dates the report covers the last 30 days. Each request can span up to 366 days.
2. Select `day`, `week` or `month` for `groupBy`. For a comparison, query the two periods separately and report their actual bounds. For a percentage change with a zero baseline, show the absolute change and mark the percentage undefined.
3. Use `byChannel` for channel totals and `revenueTrend` for the time series. These are two views of the same sales. Never add them together. Keep amounts separate by currency and label a missing currency as unknown.
4. For the requested number of top products set `topProductsLimit` between 1 and 50. `topProducts` ranks units from qualifying orders placed in the period, with returns deducted. Later collections on earlier credit bills can contribute sales without adding units to this ranking.
5. For gross order value or order counts by payment status, use `get_store_health` for a supported period. Label gross order value separately from the money collected. Avoid substituting a preset period for a custom range.

Start with the period and key finding. Report empty groups without inventing rows or rankings. If a report fails, identify which figures are unavailable.
