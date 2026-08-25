# Demo Sales Report

This page shows a simple Evidence dashboard using inline SQL and a few built-in chart components.

```sql monthly_sales
select 'Jan' as month, 12000 as revenue, 340 as orders
union all
select 'Feb', 14800, 410
union all
select 'Mar', 16250, 455
union all
select 'Apr', 17100, 490
union all
select 'May', 18840, 545
union all
select 'Jun', 20120, 580
```

## Revenue by month

{% bar_chart
  data="monthly_sales"
  x="month"
  y="sum(revenue)"
  title="Monthly revenue"
/%}

## Order volume trend

{% line_chart
  data="monthly_sales"
  x="month"
  y="sum(orders)"
  title="Monthly order count"
/%}

## Summary table

{% table
  data="monthly_sales"
  title="Monthly sales summary"
/%}

## Insights

- Revenue increased steadily from January to June.
- Order volume grew alongside revenue, indicating healthy demand.
- This report is intentionally lightweight so it can be used as a starter template for a real project.
- Deployment trigger: 2026-08-25
