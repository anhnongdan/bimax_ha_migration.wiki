Some things need Attention:
1. Update of major version include the major Plugin Updates 
-> So simply moving the archive table only gives core metric,
-> The blob table contain archives for plugins
-> need to upgrade first and then move the table
2. For docker exec when need input use flow.sh run (instead of r)
-> flow.sh r db1_ mysql -A pw1 < mysql.sql 
3. Site ts_created need to be adjust with the date ranges imported.
