## query to determine the amount of disk space allocated to a table in an Amazon Redshift cluster:

SELECT ti.database, <br>
  ti.schema||'.'||ti."table"AS tablename,<br>
  ti.size<br>
FROM svv_table_info ti;<br>
<br>
## Run the following query to calculate a table’s Minimum Table Size:
<br>
WITH <br>
  tbl_ids AS <br>
    (SELECT DISTINCT oid <br>
     FROM pg_class c  <br>
     WHERE relowner>1  <br>
       AND relkind='r'),  <br>
  stp AS  <br>
    (SELECT id,sum(ROWS)sum_r,sum(sorted_rows)sum_sr,min(ROWS)min_r,  <br>
       max(ROWS)max_r,nvl(count(DISTINCT slice),0)pop_slices  <br>
     FROM stv_tbl_perm  <br>
     WHERE id IN (SELECT oid FROM tbl_ids)  <br>
       AND slice<6400  <br>
     GROUP BY id),  <br>
  colenc AS  <br>
    (SELECT attrelid,sum(CASE WHEN a.attencodingtype=0 THEN 0 ELSE 1 END) <br>
        AS encoded_cols,count(*)AS cols <br>
     FROM pg_attribute a <br>
     WHERE a.attrelid IN (SELECT oid FROM tbl_ids) <br>
       AND a.attnum>0 <br>
     GROUP BY a.attrelid), <br>
  cluster_info AS <br>
    (SELECT COUNT(DISTINCT node) node_count <br>
     FROM stv_slices) <br>
SELECT ti.database, <br>
       ti.schema||'.'||ti."table"AS tablename, <br>
       ti.diststyle, <br>
       ti.sortkey1, <br>
       ti.size current_size, <br>
       nvl(CASE <br>
           WHEN stp.sum_r=stp.sum_sr <br>
                OR stp.sum_sr=0 THEN CASE <br>
                  WHEN"diststyle"='EVEN'THEN(stp.pop_slices*(colenc.cols+3)) <br>
                   WHEN substring("diststyle",1,3)='KEY' <br>
                      THEN(stp.pop_slices*(colenc.cols+3)) <br>
                   WHEN"diststyle"='ALL'THEN(cluster_info.node_count*(colenc.cols+3)) <br>
           END <br>
           ELSE CASE <br>
                    WHEN"diststyle"='EVEN'THEN(stp.pop_slices*(colenc.cols+3)*2) <br>
                   WHEN substring("diststyle",1,3)='KEY' <br>
                      THEN(stp.pop_slices*(colenc.cols+3)*2) <br>
                   WHEN"diststyle"='ALL' <br>
                      THEN(cluster_info.node_count*(colenc.cols+3)*2) <br>
           END <br>
       END,0) AS minimum_size <br>
FROM svv_table_info ti <br>
LEFT JOIN stp ON stp.id=ti.table_id <br>
LEFT JOIN colenc ON colenc.attrelid=ti.table_id <br>
CROSS JOIN cluster_info <br>
WHERE ti.schema NOT IN('pg_internal') <br>
ORDER BY ti.size DESC; <br>