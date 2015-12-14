## Reinstalling Lecture2Go 
Cleaning up an existing Lecture2Go installation, without removing general theme and portlet configuration

Always keep at least one stable copy of liferay workspace and recent database dumps!

## The Database

To make service builder generate fresh LG tables without cached sql settings, previously added values and migrated data, its necessary to not only delete the db contents, but also make liferay recalculate all of the the entities specified with service builder. 

The following steps will enforce Service Builder to generate entities and tables anew without removing general settings like pages, theme configuartions and menu. 

- Drop all LG_ tables
- Delete contents /plugins-sdk-6.2/portlets/lecture2go-portlet/docroot/WEB-INF/sql
- Delete contents of /liferay-portal-6.2-ce-ga4/tomcat-7.0.42/webapps/lecture2go-portlet/WEB-INF/sql
- Remove all entries from ServiceComponent table that start with LG
- Remove all non-default users and corresponding entries in Address, Users_Orgs, Users_Groups, Users_Roles, Users_Teams, Users_UserGroups, Contact_, Group_
- Remove relevant entries in ResourceAction table
- Reset L2G Counter values inside Counter table to 1

## Migrated Data

To redo or undo the migration process the database should be cleared like seen above. However migration works stepwise, so it's possible to redo single steps as long as you keep in mind that some of the tables are interdependent. It's sufficent to drop/truncate single tables and reset the respective counters (Remark: Truncate has to be tested with index-type: increment). When remigrating the User_ table, cleaning associated tables and removing dublictes is inevitable.

## Liferay 

Its best to keep a working copy, of your whole worskspace directory with all neccessary configuarion files. Before restoring backup, do a copy of your most recent liferay server configuration files, i.e. workspace-for-liferay-6.2.0/liferay-portal-6.2-ce-ga4/tomcat-7.0.42/webapps/ROOT/WEB-INF/classes. You might also keep log files if needed (workspace-for-liferay-6.2.0/liferay-portal-6.2-ce-ga4/logs, workspace-for-liferay-6.2.0/liferay-portal-6.2-ce-ga4/tomcat-7.0.42/logs). 
To restore the liferay system, copy&replace all of the non-hidden files and folders of plugins-sdk-6.2, except the themes and protlet directory and copy all of the files and folders in liferay-portal-6.2-ce-ga4, finally place your newest backup of /classes/ back to the tomcat directory.
Updating works similar when there are little structural changes to liferay. Adjust the ga numer accordingly.

At least on Mac, hidden files and folders must be handled seperately:
Do not overwrite your .git directory it keeps all of your current repository settings and local .git history, if there is nothing wrong with it.
The ivy directory should be automtically rebuild by Service Builder after deletion, though this requires a stable internte connection. Therefore it is best to keep a manually downloaded copy of ivy .jar for offline access(See https://github.com/sgund/plugins-sdk-6.2/wiki/Liferay-Hints for details).
 




