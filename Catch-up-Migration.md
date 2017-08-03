Some things need Attention:
**Quality: backup process must not make change in DB, restore process must not damage the backed-up data and can be run multiple time without error.** 

1. Update of major version include the major Plugin Updates 
-> So simply moving the archive table only gives core metric,
-> The blob table contain archives for plugins
-> need to upgrade first and then move the table
2. For docker exec when need input use flow.sh run (instead of r)
-> flow.sh r db1_ mysql -A pw1 < mysql.sql 
3. Site ts_created need to be adjust with the date ranges imported.



***
Steps:
1. Check the date range, investigate the archive table
=> if the date is in the middle of the month, create temp table, delete all archive entries of the gap and dump the table
=> then return the table if needed (usually don’t)
=> Before rename table to _tmp, stop and confirm all archive, avoid archive_numeric table is created afterward.

2. compare 2 versions of archive tables
MariaDB [pw1]> select distinct(name) from piwik_archive_blob_2017_07;
3. Build the map to translate the siteId
select idsite, main_url from piwik_site;
The translation file should include creation date for each idsite as well:
1002 | 2017-03-19 00:00:00 | 2005