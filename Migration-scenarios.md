1. Migration with merging: move old data of sites, supplement of data with gaps, etc.
-> Need to change idsite, some site need to be create (import to piwik_site with appropriate idsite)
-> Need to merge archive, site, visit and action tables.

2. Restore data when docker fail
-> Same db instance name, same db name, just restore

3. Combine data without merging: combine data across instances (for bigger view)
-> need to merge all archive, site, visit and action tables.

