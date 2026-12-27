# Field Sales Territory Planner: Florianópolis

How many sales reps are needed to cover retail points in Florianópolis, and how should their territories and weeks be organised?

This portfolio project models the work of a tobacco field sales team: territory split, visit plan and a Power BI report to track execution.

> **About the data.** Point locations come from OpenStreetMap. **Visits, shelf checks, orders and brand names are synthetic.** The KPI values show how the report works, not how the real market performs.

## Result

| | |
|---|---|
| Retail points | 371 |
| Priority A / B / C | 44 / 270 / 57 |
| Average visits per week | about 193 |
| Sales reps | 4 (one per territory) |
| Stops per day | 9–10 |

## Planning logic

**Priorities**

| Priority | Points | Visit frequency |
|---|---|---|
| A | Major supermarket chains and tobacco shops | Every week |
| B | Other points | Every 2 weeks |
| C | Kiosks, unnamed points, unbranded gas stations | Every 4 weeks |

**Territories.** Four territories (West, North, Center, South) balanced by weighted workload (A = 1, B = 0.5, C = 0.25). West covers the mainland plus the closest island points.

**Weekly routes.** Each territory is divided into five day sectors. Stops within a day are ordered with a nearest-neighbour heuristic (straight-line distance, not road distance).

## Power BI report

- **Overview:** completed visits, completion, availability, display and packs ordered, with territory and priority filters
- **Territories:** KPI table by territory and a map of all points
- **Points:** point-level table, sorted to show availability problems first

![Overview](screenshots/overview.png)
![Territories](screenshots/territories.png)
![Points](screenshots/points.png)

**Model:** `dim_points` → `fact_visits` → `fact_orders`

| Metric | Meaning |
|---|---|
| Completion % | Completed visits out of planned visits |
| Availability % | Completed visits where the product was in stock |
| Display % | Completed visits with a correct shelf display |
| Packs ordered | Total packs in orders |

The synthetic data covers 4 weeks: 773 planned and 708 completed visits.

## Limitations

- It is not verified that each point actually sells cigarettes.
- OpenStreetMap coverage may be incomplete or outdated.
- Routes ignore traffic, roads, opening hours and visit duration.
- Differences between priorities and territories in the KPIs come from random generation and its assumptions, so they are not business insights.

## Tools

Python (data preparation and planning), Power BI (Power Query, DAX), OpenStreetMap, Leaflet.

## Data licence

Point data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), available under the Open Database License (ODbL).
