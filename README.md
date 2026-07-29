# Bramble Coffee Roasters — Ops Report

Calculates the company-wide monthly coffee waste rate from the café logs.

The network currently has 40 cafés.

## Scenario
- The company runs waste report monthly to track usage across all 40 cafés.
- Filter column `month` and run the subset through fucntion `waste_rate(data)`.

##  Calculation
- waste rates = total `waste_lbs` / total `roasted_lbs`
- results rounded to 1 decimal.
