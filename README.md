# Coffee_Campaign_Impact-Analysis
Evaluating Marketing Performance Through Data Analysis and Difference-in-Differences
Project Overview
This project evaluates the performance of a two-month marketing campaign, "Spring Coffee Campaign", conducted across five branches of a fictional coffee chain between March and April 2026.

The analysis goes beyond measuring sales growth. It investigates whether the observed increase in revenue can reasonably be associated with the campaign by comparing campaign branches with non-campaign branches.

The project also includes an analytical audit of an initial marketing report that claimed a 33% sales increase, identifying methodological weaknesses and rebuilding the analysis using a more appropriate approach.
Business Problem
The marketing report concluded that the campaign increased sales by approximately 33% and recommended expanding it to the remaining branches.

However, the original analysis raised several questions:
- Was the baseline period selected correctly?
- Did sales increase only in campaign branches, or across all branches?
- How much of the observed increase could be associated with the campaign?
- Were other promotional activities influencing sales?
- Did the performance improvement continue after the campaign ended?
Project Objectives
- Audit the original marketing analysis and identify methodological errors.
- Measure revenue, order volume, and Average Order Value (AOV) before and during the campaign.
- Compare campaign and non-campaign branches.
- Estimate the incremental difference using Difference-in-Differences (DiD).
- Decompose the estimated revenue difference into order volume and AOV effects.
- Evaluate post-campaign performance and sustainability.
- Provide evidence-based recommendations while clearly communicating analytical limitations.
Dataset
The dataset contains 144 monthly branch-level records, covering 12 branches over 12 months.
Attribute	Description
Time Period	September 2025 – August 2026
Total Branches	12
Treatment Group	5 campaign branches
Control Group	7 non-campaign branches
Campaign Duration	March – April 2026
Pre-Campaign	September 2025 – February 2026
Post-Campaign	May – August 2026

Key Variables:
- Month
- Branch
- Campaign Inclusion
- Campaign Active
- General Price Reduction
- Revenue
- Orders
- Average Order Value (AOV)
Tools & Techniques
- Microsoft Excel: Data validation, calculations, comparative analysis, and revenue decomposition.
- Power BI: Interactive dashboards, KPI monitoring, and data visualization.
- Analytical Methods: Before-and-after comparison, group comparison, Difference-in-Differences, and revenue decomposition.
Analysis Approach
1. Analytical Audit

Reviewed the original marketing report and identified issues including baseline contamination, omission of a control group, incorrect causal interpretation, unequal group-size comparisons, and inconsistent AOV comparisons.

2. Pre-Campaign vs. During-Campaign Analysis

Compared average monthly revenue and order performance per branch across Treatment and Control groups.

3. Difference-in-Differences

Estimated the incremental difference by comparing the change in Treatment performance against the change in Control performance.

4. Revenue Decomposition

Examined the contribution of order volume, AOV, and their interaction to the estimated revenue difference.

5. Post-Campaign Sustainability

Evaluated whether the campaign-period performance was maintained after the campaign ended.
Key Findings
Metric	Result
Treatment Revenue Growth	+43.46%
Control Revenue Growth	+42.07%
Revenue DiD	SAR 83,942.35
Estimated Incremental Revenue	SAR 839,423.49
Post-Campaign Treatment Revenue vs. Pre	+1.22%
Post-Campaign Revenue vs. During	-29.44%

Revenue Decomposition:
- Orders Effect: 82.38%
- AOV Effect: 12.60%
- Interaction Effect: 5.02%
The analysis indicates that most of the estimated revenue difference was associated with changes in order volume.

The post-campaign results also show that most of the campaign-period revenue increase was not sustained.
Key Analytical Limitations
- The treatment branches were not randomly assigned.
- A general price reduction was applied to all branches during the campaign period.
- The parallel trends assumption cannot be conclusively established from the available pre-campaign data.
- Campaign costs and profit margins were unavailable, preventing ROI and profitability assessment.
- The estimated effect cannot be confidently generalized to the remaining branches.
Important: The DiD result is an estimated incremental difference under the method's assumptions, not definitive proof that the campaign alone caused the increase.
Business Recommendations
- Avoid expanding the campaign based solely on the original 33% growth claim.
- Conduct a more controlled follow-up campaign.
- Track promotional costs and profit margins alongside revenue.
- Monitor branch-level performance over a longer post-campaign period.
- Use comparable branches and a stronger experimental design to improve causal evaluation.
Dashboard Preview
Add screenshots of your Power BI report here.

Suggested screenshots:
1. Campaign Overview
2. Campaign Impact Analysis
3. Post-Campaign Sustainability
Conclusion
This project demonstrates how analytical methodology can significantly change the interpretation of business performance.

Rather than accepting reported growth at face value, the analysis validates the baseline, introduces a comparison group, estimates incremental differences, and communicates what the available data can and cannot establish.

The project highlights the importance of critical thinking, analytical accuracy, and evidence-based decision-making in business analytics.
