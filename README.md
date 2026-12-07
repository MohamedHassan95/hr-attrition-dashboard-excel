# HR Attrition Dashboard (Excel)

An interactive Excel dashboard analysing employee attrition on the IBM HR Analytics dataset (1,470 employee records, fictional data).

![Overview](1-Overview.png)

## Business questions
- How big is the attrition problem, and who is leaving?
- Which roles, departments and tenure stages are most affected?
- Are overtime, travel, pay or satisfaction associated with leaving?
- Is there a gender pay gap?

## Key findings
- Overall attrition is 16.1% (237 of 1,470 records).
- Employees working overtime leave at 30.5% vs 10.4% for those who don't (about 3x).
- Sales Representatives have the highest attrition (39.8%), followed by Laboratory Technicians (23.9%).
- Attrition is highest in the first year (34.9%). About 60% of leavers left within 4 years.
- The lowest income group has 28.6% attrition vs 8.9% for the highest.
- Frequent travellers leave at 24.9% vs 8.0% for non-travellers.
- No clear gender pay gap: within the same job level, the difference is under 3%.

Note: these are associations in the data, not proven causes.

## Recommendations (to be validated)
- Review overtime workload and consider extra hiring in affected teams.
- Look into pay and onboarding for Sales Representatives and new hires.
- Track first-year retention as a core HR metric.

## Filtered views
Overtime = Yes: ![Overtime](2-Overtime.png)
Sales Representative: ![Sales Rep](3-Sales Representative.png)
(The Key Insights box describes the full dataset and does not change with filters.)

## Tools and methods
Excel: data cleaning, helper columns (IF/CHOOSE), Pivot Tables, Pivot Charts, Slicers, dashboard layout.

## Files
- HR-Employee-Attrition.xlsx: dashboard, analysis and data
