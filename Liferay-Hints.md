##CounterLocalService/Primary Keys

Liferay suggests using counterLocalService to autoincrement id of entities independent from DB settings. MySQL Workbench howerver sometimes locks editing unless PrimaryKey & Autoincrement are set within MySQL. This breaks the liferay Ids! Autoincremt can be deactivated as soon as Workbench unlocks files though.

## Liferay Primary Key Optimization 

		long institutionId = counterLocalService.increment(Institution.class.getName());
		Institution institution = institutionPersistence.create(institutionId);
                ...
                institutionPersistence.update(institution);

Does neither work with MySQL auto-increment nor id-type: increment in Service Builder!

If liferay perfomance optimization is not required, this works with increment:

                Institution institution = institutionPersistence.create(0);
                ...
	        institutionPersistence.update(institution);
		long institutionId = institution.getPrimaryKey();

Finally set ExpandoBridge after update().

##Keys don't match after data migration

Mirgration tries to preserve old id infomation, therefore any auto-increment hast to be switched of during migration

##Local and Remote Services in Liferay - Naming

Unlike the names imply, 'Local' and 'Remote' are not primary refer to the location of service implementaion but rather to the privacy range of those meant to invoke the methods. Local is meant for  trusted callers like local liferay itself. Remote refers to advanced security checkig intended for strangers like guests, untrusted users and and remote scripts.

##DB Table Creation

Liferay does not recreate tables that where dropped automatically even if build-db is called explicitely, no matter how often liferay is restarted, built or cleaned! One has to manually remove entries from ServiceComponent Table

As soon as Liferay is running though, it's possible to trigger table building through cleaning db_cache and running check db tables in server administration backend

##Build Service Fails, with unexpected EOF Error or type errors, although syntax is correct

Probably caused by using "forbidden" names in DB Columns. See next hint ...

##Naming of Service Builder Collumns

Entity Columns with reserved Java names like 'class' or 'default' will cause service builder to crash

List of bad names: https://github.com/agmip/liferay-portal-impl/blob/master/src/com/liferay/portal/tools/servicebuilder/dependencies/bad_column_names.txt

Be aware, that bad naming results in non intuitive Error Messages!
https://www.liferay.com/de/community/forums/-/message_boards/message/11765414

##Service Builder suddenly stops building from newest service.xml

Sometimes .ivy/org.apache.ivy-2.4.0.LIFERAY-PATCHED-1-SNAPSHOT.jar gets corrupted but automatic download from web source fails

1)   Download the file from the URL: http://cdn.repository.liferay.com/nexus/content/repositories/liferay-snapshots-ce/com/liferay/org.apache.ivy/2.4.0.LIFERAY-PATCHED-1-SNAPSHOT/org.apache.ivy-2.4.0.LIFERAY-PATCHED-1-SNAPSHOT.jar  
2)    Copy the file: org.apache.ivy-2.4.0.LIFERAY-PATCHED-1-SNAPSHOT.jar to the directory of SDK: \liferay-plugins-sdk-6.2\.ivy  
3)    Delete the JAR ivy-2.4.0.LIFERAY-PATCHED-1-SNAPSHOT.jar (because it was corrupted)  
4)    Rename the JAR copied (org.apache.ivy-2.4.0.LIFERAY-PATCHED-1-SNAPSHOT.jar) to ivy-2.4.0.LIFERAY-PATCHED-1-SNAPSHOT.jar  

https://www.liferay.com/de/community/forums/-/message_boards/message/52628538

## Service Builder does not generat aporpriate Count methods in XLocalServiceUtil

ServiceBuilder generates method names from entity names. The service method name for countAll call of persistence layer ist [Entity Name]+ Engl. plural Ending, no matter if the resulting word is a correctly spelled word.

##WLAN

Liferay depends on files beeing accessible via internet, e.g. ivy (see above). When connection to eduroam is lost and replaced with restricted connection, liferay does not obviously complain about unreachable contents, but still overwriting local versions with broken contents

## Tomcat can't find beans

When using multiple plugins that depend on each other they must be deployed before starting tomcat, at least after re-install plugins or doing 'clean'.

## Liferay does not start after database import/export, even with previously working db_dump

Error: The database contains changes from a previous upgrade attempt that failed. Please restore the old database and file system and retry the upgrade. A patch may be required if the upgrade failed due to a bug or an unforeseen data permutation that resulted from a corrupt database.

This is marked as an issue with release table, containing a corrupted portal entry, though it can be triggered by any broken index in your mysql sheme. You have a chance to spot corrupted indexes with mysql work bench sheme inspector or opening sql dumps with vim or other editors that can handle large files. 

## Portlet "y_WAR_X " has a null portlet bag

Server start fails, allthough doing clean and deploy. This error can be solved by manually deleting lecture2go and migration portlet from the tomcat webapp directory in most cases.

## Queueing lecture2go-portlet for deploy because it is missing marketplace-portlet

Market-Place Portlet is delivered with Liferay by default, together with some other standard portlets, it should be located in your tomcat's webapps directory. Fix it by copying the "broken" portlet(s) from a working backup copy. 

## Tomcat configuration: Java heap size.

Liferay seems to work most stable with a permanent Memory size set to double the value of heap size. Why is unclear, but it seems to circumvent most OutOfMemory by Liferay's default functionalyity. MemoryAnalyzer suspects HookHotDeployListener as being highly memory consuming. In general string and hashmap storage are memory instensive.

## Missing Marketplace Portlet

Usually solves itself on restart, otherwise copy marketplace directory from a fresh liferay into your tomcat dirctory. There is also a separate download of marketplace portlet available on https://www.liferay.com/de/marketplace/download (unzip it into deploy directory)

##Login(Dockbar) Missing 

> SEVERE: Servlet.service() for servlet jsp threw exception
> org.apache.jasper.JasperException: /html/portlet/dockbar/view.jsp

It sufficies to copy a new version of tomcat-dir/webapps/ROOT/html/portlet/dockbar into liferay and start anew.

Happens when Serverprocess is killed, sometimes on eclipse crashes

## The stop() method was called on component [org.apache.catalina.deploy.NamingResources....

Delete affected protlet from tomcat, build, deploy, restart.

## java.util.zip.ZipException: only DEFLATED entries can have EXT descriptor

Happens to arbitrary [portlet].jar at times. Removing tomcat temp and webapps files, restoring from git and clean does not seem to fix the issue. => Fully copy liferay-portal-... from working backup while keeping a webapps/ROOT/WEB_INF/classes copy to restore afterwards

## org.apache.catalina.LifecycleException: Failed to start component [StandardEngine[Catalina].StandardHost[localhost].StandardContext[/migration-portlet]]
	
? No satisfiying solution yet