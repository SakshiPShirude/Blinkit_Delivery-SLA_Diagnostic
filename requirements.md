Blinkit Delivery SLA Diagnostic

1. Business Problem

The Regional Operations Director has observed declining delivery performance in Mumbai and Bengaluru. The business wants to identify which dark-store clusters, time bands, and product categories are contributing to poor delivery SLA compliance.

2. Project Objective

To analyse delivery performance across cities, dark-store clusters, time bands, and product categories, identify areas with low delivery SLA compliance, and recommend data-driven operational improvements.

3. Business Questions

- Which city has the lowest delivery SLA compliance?
- Which dark-store clusters are performing poorly?
- Which time band has the lowest compliance?
- Which product categories have lower delivery compliance?
- Where should operations focus to improve delivery performance?

4. Stakeholder Analysis

Stakeholder| Interest| Influence| Engagement Strategy
Regional Operations Director| High| High| Manage closely; provide findings and recommendations
Rider Fleet Manager| High| High| Manage closely; discuss rider availability and workload
Dark-Store Manager| High| Low| Keep informed; share cluster-level findings
Data Analyst| High| Low| Validate data and analysis
Finance Team| Low| High| Keep satisfied; explain the cost impact of recommendations
Category Manager| High| Low| Keep informed; discuss category-level findings
Customer| Low| Low| Monitor customer impact

5. KPI Ownership

- KPI accountability: Regional Operations Director
- Data validation and calculation: Data Analyst

6. KPI Definition

KPI Name: Sub-10-Minute Delivery Compliance

Definition: Percentage of delivered orders completed within 10 minutes of order placement.

Business Question: What percentage of delivered orders meet the 10-minute delivery SLA?

Formula: (Orders delivered in 10 minutes or less / Total delivered orders) × 100

Counted On: Orders with delivery time less than or equal to 10 minutes.

Date Used: Order date (order_date).

Segmentations: City, dark-store cluster, time band, and product category.

Target: At least 80% compliance in every cluster and hour band.

Deadline: End of next quarter.

Starting Point: To be calculated from the dataset in Part B.

KPI Owner: Regional Operations Director.

Data Source: orders table in blinkit_sla.db.

7. Analytical Questions

Overall Performance

1. What is the overall delivery SLA compliance rate?
2. Is overall performance meeting the 80% target?

City Performance

3. Which city has the lower delivery compliance rate?

Cluster Performance

4. Which dark-store clusters have the lowest compliance?
5. Which clusters are meeting or exceeding the target?

Time-Based Performance

6. Which time band has the lowest delivery compliance?
7. Does delivery performance vary across different time bands?

Category Performance

8. Which product categories have the lowest delivery compliance?

Business Action

9. Which clusters and time bands should Operations prioritise for improvement?
10. Where should staffing or operational interventions be considered?

8. Ask – Need – Build

Stakeholder Ask| Business Need| Analytical Build
Which city is performing badly?| Compare city-level delivery performance and identify the weaker city.| City-wise SLA compliance summary
Why are deliveries late in the evening?| Identify time bands with low delivery compliance.| Time-band performance analysis
Which areas need attention?| Prioritise dark-store clusters with poor SLA performance.| Cluster ranking and bottleneck analysis
Are some products associated with slower deliveries?| Compare delivery compliance across product categories.| Category-wise SLA analysis

9. Decision Log

Date| Decision| Reason
2026-11-25| On-time delivery is defined as delivery_minutes <= 10.| Orders delivered in exactly 10 minutes should count as meeting the SLA.
2026-11-25| Cancelled orders are excluded from the SLA denominator.| Delivery compliance is calculated only for orders that were actually delivered.

10. Out of Scope

- Individual rider performance evaluation or disciplinary decisions.
- Customer-level behavioural analysis or customer profiling.
- Establishing the actual cause of delays without additional operational evidence.
- Financial profitability or cost analysis of operational changes.

