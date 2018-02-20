This page is to have all info related to aws redshift.
(Credit goes to all those who has put efforts to document and share knowledge.. should you want to exclude your links, let me know)

Best Practices from AWS:


Experience counts...<br>
<b>[Optimizing Query Management on Redshift](https://www.periscopedata.com/blog/optimizing-query-management-on-redshift)</b>
It’s happened to everyone. Your nightly ETLs didn’t run because someone’s long-running job locked the entire cluster overnight. Now your analysts don’t have the data they need to run daily reports.

To keep this from happening, Redshift allows you to separate ETL queries into their own queue. This gives them a dedicated share of memory and concurrent query slots.


