This page is to have all info related to aws redshift.
(Credit goes to all those who has put efforts to document and share knowledge.. should you want to exclude your links, let me know)

## Best Practices from AWS:
<b>[Amazon Redshift Database Developer Guide](https://docs.aws.amazon.com/redshift/latest/dg/redshift-dg.pdf)</b><br>
<b>[Amazon Redshift - Cluster Management Guide - AWS Documentation](https://docs.aws.amazon.com/redshift/latest/mgmt/redshift-mgmt.pdf)</b><br>
<b>[Amazon Redshift Best Practices for Designing Tables](https://docs.aws.amazon.com/redshift/latest/dg/c_designing-tables-best-practices.html)</b><br>
<b>[Amazon Redshift Best Practices for Loading Data](https://docs.aws.amazon.com/redshift/latest/dg/c_loading-data-best-practices.html)</b><b>[Amazon Redshift Best Practices for Designing Queries](https://docs.aws.amazon.com/redshift/latest/dg/c_designing-queries-best-practices.html)</b><br>
<b>[Top 10 Performance Tuning Techniques for Amazon Redshift](https://aws.amazon.com/blogs/big-data/top-10-performance-tuning-techniques-for-amazon-redshift/)</b><br>
<b>[Top 8 Best Practices for High-Performance ETL Processing Using Amazon Redshift](https://aws.amazon.com/blogs/big-data/top-8-best-practices-for-high-performance-etl-processing-using-amazon-redshift/) </b>This post guides you through the following best practices for ensuring optimal, consistent runtimes for your ETL processes:
<br>
<b>[Big Data Analytics Options on AWS](https://d0.awsstatic.com/whitepapers/Big_Data_Analytics_Options_on_AWS.pdf)</b><br>
<b>[Amazon Redshift Utilities](https://github.com/awslabs/amazon-redshift-utils)</b>This GitHub provides a collection of scripts and utilities that will assist you in getting the best performance possible from Amazon Redshift.<br>
<b>[Redshift Advance Monitoring](https://github.com/awslabs/amazon-redshift-monitoring)</b>This GitHub project provides an advance monitoring system for Amazon Redshift that is completely serverless, based on AWS Lambda and Amazon CloudWatch. A serverless Lambda function runs on a schedule, connects to the configured Redshift cluster, and generates CloudWatch custom alarms for common possible issues.<br>
<b>[Quotas and Limits in Amazon Redshift](https://github.com/awsdocs/amazon-redshift-management-guide/blob/master/doc_source/amazon-redshift-limits.md)</b>Amazon Redshift has quotas that limit the total number of nodes that you can provision, and the number of snapshots that you can create; these quotas are per AWS account per region. Amazon Redshift has a default quota for each of these, which are listed at AWS Service Limits. <br><b>[Best Practices for Micro-Batch Loading on Amazon Redshift](https://aws.amazon.com/blogs/big-data/best-practices-for-micro-batch-loading-on-amazon-redshift/)</b><br>
<b>[Optimizing for Star Schemas and Interleaved Sorting on Amazon Redshift](https://aws.amazon.com/blogs/big-data/optimizing-for-star-schemas-and-interleaved-sorting-on-amazon-redshift/)</b>Many organizations implement star and snowflake schema data warehouse designs and many BI tools are optimized to work with dimensions, facts, and measure groups. Customers have moved data warehouses of all types to Amazon Redshift with great success.
The Amazon Redshift team has released support for interleaved sort keys, another powerful option in its arsenal for speeding up queries. Interleaved sort keys can enhance performance on Amazon Redshift data warehouses, especially with large tables. Amazon Redshift performs well on common data models like a star or snowflake schema, third normal form (3NF), and denormalized tables.<br>
<b>[Best Practices for Data Warehousing with Amazon Redshift | AWS Public Sector Summit 2017](https://www.slideshare.net/AmazonWebServices/best-practices-for-data-warehousing-with-amazon-redshift-aws-public-sector-summit-2017)</b><br>

COPY data from multiple, evenly sized files.
Use workload management to improve ETL runtimes.
Perform table maintenance regularly.
Perform multiple steps in a single transaction.
Loading data in bulk.
Use UNLOAD to extract large result sets.
Use Amazon Redshift Spectrum for ad hoc ETL processing.
Monitor daily ETL health using diagnostic queries.
<br>
<b>[Amazon Redshift Announces Support for Late Binding Views](https://looker.com/blog/how-to-use-late-binding-views-with-amazon-redshift-and-looker)</b>
<b>[Views](https://docs.aws.amazon.com/redshift/latest/dg/r_CREATE_VIEW.html)</b><br>
<b>[Understanding and analyzing explain plans](http://docs.aws.amazon.com/redshift/latest/dg/c-optimizing-query-performance.html)</b><br>
<b>[Selecting sort keys](http://docs.aws.amazon.com/redshift/latest/dg/c_best-practices-sort-key.html)</b><br>
<b>[Selecting best distribution keys](http://docs.aws.amazon.com/redshift/latest/dg/c_best-practices-best-dist-key.html)</b><br>
<b>[Identifying smallest column size and data set](http://docs.aws.amazon.com/redshift/latest/dg/c_best-practices-smallest-column-size.html)</b><br>
<b>[Compression](http://docs.aws.amazon.com/redshift/latest/dg/t_Compressing_data_on_disk.html)</b><br>
<b>[Understanding data distribution](http://docs.aws.amazon.com/redshift/latest/dg/t_Distributing_data.html)</b><br>
<br>
## System Improvements
<b>[Demystifying Redshift — What's Up with My Disks?](https://www.periscopedata.com/blog/disk-based-temporary-tables)</b>The best speedups are achieved when these columns and the intermediate results fit in RAM. These speedups degrade if the intermediate results exceed the available RAM and get written to disk.
<br>
<b>[How do I prioritize Redshift queries, or separate ETL queries into different queues?](https://aws.amazon.com/premiumsupport/knowledge-center/redshift-wlm-etl-queues/)</b>
I want to divide my Amazon Redshift cluster among queries run by different users by putting the queries into separate queues. How do I do that?
<br><br>
<b>[Queries to Queues Based on User Groups](https://docs.aws.amazon.com/redshift/latest/dg/cm-c-executing-queries.html)<b>
<br>
[Defining Query Queues](https://docs.aws.amazon.com/redshift/latest/dg/cm-c-defining-query-queues.html)
<br>
<b>[query monitoring rules (QMR), a new feature that automates workload management](https://aws.amazon.com/about-aws/whats-new/2017/04/amazon-redshift-announces-query-monitoring-rules-qmr-a-new-feature-that-automates-workload-management-and-a-new-function-to-calculate-percentiles/)</b><br>
<b>[Redshift Uses Machine Learning to Accelerate Dashboards and Interactive Analysis](https://aws.amazon.com/about-aws/whats-new/2017/11/amazon-redshift-uses-machine-learning-to-accelerate-dashboards-and-interactive-analysis/)</b><br>
[Routing Queries to Queues Based on User Groups and Query Groups](https://docs.aws.amazon.com/redshift/latest/dg/tutorial-wlm-routing-queries-to-queues.html)

<b>[Tutorial: Configuring Workload Management (WLM) Queues to Improve Query Processing](https://docs.aws.amazon.com/redshift/latest/dg/tutorial-configuring-workload-management.html)</b>
This tutorial walks you through the process of configuring workload management (WLM) in Amazon Redshift. By configuring WLM, you can improve query performance and resource allocation in your cluster.
<br>
## **Experience counts...**<br>
<b>[The Hitchhiker’s Guide to Redshift — part 1: With great power come performance issues](https://blog.atomdata.io/the-hitchhikers-guide-to-redshift-part-1-with-great-power-comes-performance-issues-748d293e0b18)</b><br>
<b>[The Hitchhiker’s Guide to AWS Redshift — part 2: Let’s cut costs](https://blog.atomdata.io/the-hitchhikers-guide-to-aws-redshift-part-2-let-s-cut-costs-cfdf2d67293b)</b><br>
<b>[The Hitchhiker’s Guide to AWS Redshift — part 3: Maintenance made easy](https://blog.atomdata.io/the-hitchhikers-guide-to-aws-redshift-part-3-maintenance-made-easy-c0896f9fc51c)</b><br>
<b>[Air BNB : Redshift Performance & Cost](https://medium.com/airbnb-engineering/redshift-performance-cost-b4aa8dc25d75)</b><br>
<b>[Optimizing Query Management on Redshift](https://www.periscopedata.com/blog/optimizing-query-management-on-redshift)</b>
It’s happened to everyone. Your nightly ETLs didn’t run because someone’s long-running job locked the entire cluster overnight. Now your analysts don’t have the data they need to run daily reports.

To keep this from happening, Redshift allows you to separate ETL queries into their own queue. This gives them a dedicated share of memory and concurrent query slots.
<b>[Managing Query Load](https://app.periscopedata.com/amazon-redshift-guide/managing-query-load)</b>how to configure and monitor WLM to make the most of your cluster's resources.<br>
<b>[Changing Dist and Sort Keys on Giant Tables in Redshift](https://www.periscopedata.com/blog/changing-dist-and-sort-keys-in-redshift)</b>Keeping your Redshift fast requires maintenance. As your query patterns change you’ll want to update the dist and sort keys to improve performance.And if you’re appending to or updating a table, you need to vacuum it every so often to resort the data and remove dead space.<br><br>
<b>[AWS Dev guide: Updating and Inserting New Data](https://docs.aws.amazon.com/redshift/latest/dg/t_updating-inserting-using-staging-tables-.html)</b><br>
<b>[UPSERT (Merge) on Amazon Redshift using Staging tables to Replace Existing Rows](http://www.silota.com/blog/amazon-redshift-upsert-support-staging-table-replace-rows/)</b><br>
<b>[Another example: UPSERT in Amazon Redshif](http://donotforgetitmaster.blogspot.sg/2015/08/upsert-in-amazon-redshift.html)</b><br>

<b>[Another simple way to remove duplicate data](http://donotforgetitmaster.blogspot.sg/2016/05/another-simple-way-to-find-remove.html)</b><br>
<b>[ Efficient usage of upload of multiple files to Amazon S3 bucket and parallel copying of those file data into Amazon RedshiftDB](http://donotforgetitmaster.blogspot.sg/2016/05/efficient-usage-of-upload-of-multiple.html)</b><br>
<b>[ Understanding Interleaved Sort Keys in Amazon Redshift, Part 1](https://blog.chartio.com/posts/understanding-interleaved-sort-keys-in-amazon-redshift-part-1)</b>Recently, Amazon announced interleaved sort keys for Amazon Redshift. Until now, compound sort keys were the only option and, while they deliver incredible performance for workloads that include a common filter on a single dimension known ahead of time, they don't do much to facilitate ad hoc multidimensional analysis.
<br>
<b>[How We Squeeze The Juice Out Of Redshift](https://www.ironsrc.com/news/how-we-squeeze-the-juice-out-of-redshift/)</b><br>
<b>[Tips for Starting With Redshift](http://engineering.curalate.com/2016/08/04/tips-for-starting-with-redshift.html)</b><br>
<b></b><br>
## UDF
[Introduction to Python UDFs in Amazon Redshift](https://aws.amazon.com/blogs/big-data/introduction-to-python-udfs-in-amazon-redshift/)<br>
[Amazon Redshift UDFs](https://github.com/awslabs/amazon-redshift-udfs) <br>
[ Amazon Redshift Scalar User-Defined Functions: A How-To](https://looker.com/blog/amazon-redshift-user-defined-functions)<br>
## SQL Queries for Admin
<b>[AWS Schema Conversion Tool Exports from SQL Server to Amazon Redshift](https://aws.amazon.com/about-aws/whats-new/2017/05/aws-schema-conversion-tool-exports-from-sql-server-to-amazon-redshift/)</b>
<br>
<b>[redshift admin queries](https://gist.github.com/chenzhan/8a5143bc3f8ad04f3cf4)</b> <br>
<b>[more SQL code to get database info](https://github.com/MadKudu/redshift-howto)</b> Managing disk space / Managing queries / Managing connections / Manage query performance / List tables and columns / Managing locks / Managing WLM<br>
<b>Disk Usage</b> 
* `DISTSTYLE EVEN` table with 32 rows and 1,000 INT columns on a 2 node (32 slice cluster) = 1MB * 1,000 * 32 = 32GB minimum storage
* `DISTSTYLE ALL` table with 32 rows and 1,000 INT columns on a 2 node (32 slice cluster) = 1MB * 1,000 * 2 = 2GB minimum storage<br><br>
<b>[https://aws.amazon.com/premiumsupport/knowledge-center/redshift-cluster-storage-space/](https://aws.amazon.com/premiumsupport/knowledge-center/redshift-cluster-storage-space/)</b><br>
## Reference Architecture
<b>[Data Lake on AWS using Talend by cognizant](https://aws.amazon.com/quickstart/architecture/data-lake-with-talend-big-data-platform/)</b><br>
<b>[Data Lake on AWS using Talend Quick delpoyment guide by Cognizant](https://s3.amazonaws.com/quickstart-reference/datalake/cognizant/talend/latest/doc/data-lake-on-the-aws-cloud-with-talend-big-data-platform.pdf)</b><br>
## few more links
<b>[Redshift Pitfalls And How To Avoid Them](https://heapanalytics.com/blog/engineering/redshift-pitfalls-avoid)</b><br>
<b>[Analyzing Millions of Postgres Query Plans](https://heapanalytics.com/blog/engineering/analyzing-performance-millions-sql-queries-one-special-snowflake)</b><br>
<b>[The Lazy Analyst's Guide to Amazon Redshift](https://app.periscopedata.com/amazon-redshift-guide/helpful-admin-queries)</b><br>
<b>[How We Cut Our Redshift Query Response Times by 90% at Verto Analytics](http://www.vertoanalytics.com/how-we-cut-our-redshift-query-response-times-by-90-percent-at-verto-analytics/)</b><br>
<b>[Improving Redshift Query Performance by Decreasing Network Traffic](http://www.47lining.com/index.php/2016/06/07/improving-redshift-query-performance-by-decreasing-network-traffic/)</b><br>
<b>[Data Lake Foundation on AWS - ready solution](https://aws.amazon.com/quickstart/architecture/data-lake-foundation-with-aws-services/)</b><br>
<b>[https://aws.amazon.com/quickstart/#dl](https://aws.amazon.com/quickstart/#dl)</b><br>
<b>[Stackoverflow : glue upsert](https://stackoverflow.com/questions/46228253/aws-glue-to-redshift-is-it-possible-to-replace-update-or-delete-data)</b><br>
<b>[gluw etl example](https://www.dbbest.com/blog/aws-glue-etl-service/)</b><br>
<b></b><br>
<b></b><br>

<b></b><br>
<font color="red">This is some text!</font>

<b></b><br>
<b></b><br>
<b>AWS DirectConnect</b><br>
<font color="red"></font>
==== References =====
[1] AWS Direct Connect FAQs - https://urldefense.proofpoint.com/v2/url?u=https-3A__aws.amazon.com_directconnect_faqs_&d=DwIFaQ&c=eIGjsITfXP_y-DLLX0uEHXJvU8nOHrUK8IrwNKOtkVU&r=EIS0zjO-aLJg6dKv-mo7cyrAKOj-3f5J99aB_FM90iM&m=6Y1jXSWx9p5Fz6SuriMqAUxotCxqezZdQLeQiG1a938&s=r7wA4VNjLibOan260Fy6A_K6zbZTuQg1X3230UqcEf4&e=
[2] What is AWS Direct Connect? - Network Requirements - https://urldefense.proofpoint.com/v2/url?u=https-3A__docs.aws.amazon.com_directconnect_latest_UserGuide_Welcome.html-23overview-5Frequirements&d=DwIFaQ&c=eIGjsITfXP_y-DLLX0uEHXJvU8nOHrUK8IrwNKOtkVU&r=EIS0zjO-aLJg6dKv-mo7cyrAKOj-3f5J99aB_FM90iM&m=6Y1jXSWx9p5Fz6SuriMqAUxotCxqezZdQLeQiG1a938&s=zD7tP5qSnrFyD7xqDmImJGpaMfuzxV-qmvaumFR3zZc&e=
[3] AWS Direct Connect console - https://urldefense.proofpoint.com/v2/url?u=https-3A__console.aws.amazon.com_directconnect_&d=DwIFaQ&c=eIGjsITfXP_y-DLLX0uEHXJvU8nOHrUK8IrwNKOtkVU&r=EIS0zjO-aLJg6dKv-mo7cyrAKOj-3f5J99aB_FM90iM&m=6Y1jXSWx9p5Fz6SuriMqAUxotCxqezZdQLeQiG1a938&s=yaXff8kK07Au8g0OqUmEtR37qvzlsjELkVDHFtFMluU&e=
[4] AWS Direct Connect Partner - https://urldefense.proofpoint.com/v2/url?u=https-3A__aws.amazon.com_directconnect_partners_&d=DwIFaQ&c=eIGjsITfXP_y-DLLX0uEHXJvU8nOHrUK8IrwNKOtkVU&r=EIS0zjO-aLJg6dKv-mo7cyrAKOj-3f5J99aB_FM90iM&m=6Y1jXSWx9p5Fz6SuriMqAUxotCxqezZdQLeQiG1a938&s=YgUVD4fvM25e8LhE0K5QclZwVeXDmM6Prdks0_h6Yt8&e=
[5] Requesting Cross Connects at AWS Direct Connect Locations - https://urldefense.proofpoint.com/v2/url?u=https-3A__docs.aws.amazon.com_directconnect_latest_UserGuide_Colocation.html&d=DwIFaQ&c=eIGjsITfXP_y-DLLX0uEHXJvU8nOHrUK8IrwNKOtkVU&r=EIS0zjO-aLJg6dKv-mo7cyrAKOj-3f5J99aB_FM90iM&m=6Y1jXSWx9p5Fz6SuriMqAUxotCxqezZdQLeQiG1a938&s=lHbxlvQiucR8R8kwPPydAX6cpGl74_g5wrx2B3SEdik&e=
[6] How do I provision an AWS Direct Connect connection? - https://urldefense.proofpoint.com/v2/url?u=https-3A__aws.amazon.com_premiumsupport_knowledge-2Dcenter_provision-2Ddirect-2Dconnection_&d=DwIFaQ&c=eIGjsITfXP_y-DLLX0uEHXJvU8nOHrUK8IrwNKOtkVU&r=EIS0zjO-aLJg6dKv-mo7cyrAKOj-3f5J99aB_FM90iM&m=6Y1jXSWx9p5Fz6SuriMqAUxotCxqezZdQLeQiG1a938&s=qEu6wYTrAH93WSEU2fCHvzICvR5k8-q9xPIaiHvQLPY&e=
[7] Getting started with AWS Direct Connect - https://urldefense.proofpoint.com/v2/url?u=https-3A__aws.amazon.com_directconnect_getting-2Dstarted_&d=DwIFaQ&c=eIGjsITfXP_y-DLLX0uEHXJvU8nOHrUK8IrwNKOtkVU&r=EIS0zjO-aLJg6dKv-mo7cyrAKOj-3f5J99aB_FM90iM&m=6Y1jXSWx9p5Fz6SuriMqAUxotCxqezZdQLeQiG1a938&s=a_mAlL1krFmwN7McHvleZpVik2B3JOooZJwT_8WGCJ4&e=

<b></b><br>
<b>AWS DirectConnect for Redshift</b><br>
I would like to tell you that all AWS services, including Redshift, can be used with AWS Direct Connect [1].

Before you begin, verify that your office network meets the requirements to use AWS Direct Connect [2]. Once you’ve verified that your office network meets these requirements, you can provision an AWS Direct Connect connection as follows:

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
1. Sign in to your AWS account, and access the AWS Direct Connect console [3].
2. In the navigation pane, choose Connections, and then choose Create Connection.
3. Give your connection a meaningful name.
4. Choose a location from the Location drop-down list. If your network does not already extend to an existing location, consider contacting an AWS Direct Connect Partner [4]. AWS Direct Connect Partners may be able to extend your network to an existing location.
5. Choose your preferred port speed of either 1 Gbps or 10 Gbps.
6. Choose Create.

Your new connection will be visible in the Connections pane with a State of requested. The AWS Direct Connect team will review your request within 72 hours. Once the request is approved you can download your Letter of Authorization - Connecting Facility Assignment (LOA-CFA) directly from the console by selecting the link "Download LOA-CFA." After you have downloaded the LOA-CFA, you need to complete your cross-network connection (also known as a cross connect) as described at Requesting Cross Connects at AWS Direct Connect Locations [5]. See Requesting Cross Connects at AWS Direct Connect Locations [5] for information on how to contact particular providers. Once your request is granted, you can create a virtual interface.

To Create a private virtual interface:
1. In the AWS Direct Connect console, choose Virtual Interfaces from the navigation pane, and then choose Create Virtual Interface.
2. Choose either a public or private virtual interface.
3. Choose the connection that you want to associate this virtual interface with.
4. Give the virtual interface a meaningful name.
5. Specify the Virtual Interface Owner by selecting My AWS Account or by entering the name of another AWS account.
6. For VGW, choose the virtual gateway that you want to associate with this connection. If you intend to set up a private virtual interface, you must associate the VPN with a virtual gateway. For more information, see Adding a Hardware Virtual Private Gateway to Your VPC.
7. For VLAN, specify a VLAN ID that is not allocated for use on your local network.
Note: Avoid using VLAN 1, as this is generally reserved for management functionality.
8. For BGP ASN, type an autonomous system number (ASN).
Note: Use of a private ASN (such as 65000) is recommended. Before you designate a private ASN number, ensure that this number is not already reserved for use by another virtual interface on your local network.
9. Choose Continue.
10. Your virtual interface status will be in a pending state until it is provisioned. Once provisioned, it will change status to the down state.
11. Select your new virtual interface and then select the option Download Router Configuration. The router configuration contains the BGP configuration options that must be applied to your router to enable access to the new virtual interface.

To Create a public virtual interface
1. In the AWS Direct Connect console, choose Virtual Interfaces from the navigation pane, and then choose Create Virtual Interface.
2. Specify a Public virtual interface.
3. Choose the connection that you created earlier and associate this connection with the new public virtual interface.
4. Provide a meaningful name for this virtual interface.
5. Specify the Virtual Interface Owner by selecting My AWS Account or by entering the name of another AWS account.
6. Select a VLAN that is not currently in use on your network.
7. For Your router peer IP and Amazon router peer IP, choose two public IP addresses owned by your business. If you do not own two public IP addresses to associate with your router IP and the Amazon router peer IP, contact AWS support to obtain the necessary public IP addresses.
8. Choose a BGP ASN.
9. For Prefixes you want to advertise, specify those public networks behind your on-premises router that you want to advertise to AWS via BGP.
Note: AWS will verify your ownership of the specified public IP addresses within 72 hours. Ownership verification is required before these IP addresses can be added to the route table whitelist maintained and used by AWS.
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~









