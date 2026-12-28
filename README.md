# Exitlume: an employee attrition dashboard in Tableau

A Tableau dashboard that shows where a company is losing staff. It covers 1,455 employees over one year, of whom 281 left: **19.3%**.

![The dashboard: headline numbers, then attrition by department, overtime, job role, age, time at the company and job satisfaction](dashboard.jpg)

## What it shows

- **Overtime matters most.** 37.7% of people working overtime left, against 12.1% of those who did not.
- **Sales loses the most people**, at 30.7%. Sales staff who also work overtime leave at 59.8%, or 76 of 127 people.
- **New staff leave first.** Of people with under two years at the company, 37.7% left. After ten years it is 13.0%.
- **A poor relationship with a manager shows.** Staff who gave their manager the lowest score left at 36.4%. At every higher score it was 17% or less.

## Cleaning the data

The workbook fixes problems with calculated fields, so the source file stays untouched:

- Four impossible ages and two impossible lengths of service are left out of those charts only.
- "M" and "Male" are treated as the same value.
- Red bars mark groups above the company average, which is calculated, not typed in.

Every rate in the picture was recalculated separately in Python and matches.

## Open it

`exitlume.twb` opens in Tableau Desktop 2026.3 or later. The staff data is not included, so Tableau will ask for `employeeSV.xlsx`. Without it you can see how the charts and calculations are built, but not the numbers.

## Limits

- These are patterns, not proven causes.
- Some groups are small: only 63 people work in Human Resources and 95 are under 30.
- It covers one company and one year, so it cannot show a trend.

## Data source

The origin and licence of the staff file are not confirmed, which is why it is not in this repository.
