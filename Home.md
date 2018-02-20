This page is to have all info related to aws redshift.
(Credit goes to all those who has put efforts to document and share knowledge.. should you want to exclude your links, let me know)

## Best Practices from AWS:

<b>[Top 8 Best Practices for High-Performance ETL Processing Using Amazon Redshift](https://aws.amazon.com/blogs/big-data/top-8-best-practices-for-high-performance-etl-processing-using-amazon-redshift/) </b>This post guides you through the following best practices for ensuring optimal, consistent runtimes for your ETL processes:
<br>
COPY data from multiple, evenly sized files.
Use workload management to improve ETL runtimes.
Perform table maintenance regularly.
Perform multiple steps in a single transaction.
Loading data in bulk.
Use UNLOAD to extract large result sets.
Use Amazon Redshift Spectrum for ad hoc ETL processing.
Monitor daily ETL health using diagnostic queries.

## System Improvements
<b>[How do I prioritize Redshift queries, or separate ETL queries into different queues?](https://aws.amazon.com/premiumsupport/knowledge-center/redshift-wlm-etl-queues/)</b>
I want to divide my Amazon Redshift cluster among queries run by different users by putting the queries into separate queues. How do I do that?
<br><br>
<b>[Queries to Queues Based on User Groups](https://docs.aws.amazon.com/redshift/latest/dg/cm-c-executing-queries.html)<b>
<br>
[Defining Query Queues](https://docs.aws.amazon.com/redshift/latest/dg/cm-c-defining-query-queues.html)
<br>
[Routing Queries to Queues Based on User Groups and Query Groups](https://docs.aws.amazon.com/redshift/latest/dg/tutorial-wlm-routing-queries-to-queues.html)

<b>[Tutorial: Configuring Workload Management (WLM) Queues to Improve Query Processing](https://docs.aws.amazon.com/redshift/latest/dg/tutorial-configuring-workload-management.html)</b>
This tutorial walks you through the process of configuring workload management (WLM) in Amazon Redshift. By configuring WLM, you can improve query performance and resource allocation in your cluster.
<br>
## **Experience counts...**<br>
<b>[Optimizing Query Management on Redshift](https://www.periscopedata.com/blog/optimizing-query-management-on-redshift)</b>
It’s happened to everyone. Your nightly ETLs didn’t run because someone’s long-running job locked the entire cluster overnight. Now your analysts don’t have the data they need to run daily reports.

To keep this from happening, Redshift allows you to separate ETL queries into their own queue. This gives them a dedicated share of memory and concurrent query slots.


