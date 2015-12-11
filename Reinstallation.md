## Reinstalling Lecture2Go 
Cleaning up an existing Lecture2Go installation, without removing general theme and portlet configuration

Always keep at least one stable copy of liferay workspace and recent database dumps!

### The Database (Remove added and migrated L2G data, artifacts of old builds and index settings)

In order to make Liferay Service Builder generate fresh and empty LG_ tables, it is not sufficient to just drop the old ones. However a complete liferay database reset would also remove manual configuration settings. 

The following steps will remove 