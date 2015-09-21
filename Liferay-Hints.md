##CounterLocalService/Primary Keys

Liferay suggests using counterLocalService to autoincrement id of entities independent from DB settings. MySQL Workbench howerver sometimes locks editing unless PrimaryKey & Autoincrement are set within MySQL. This breaks the liferay Ids! Autoincremt can be deactivated as soon as Workbench unlocks files though.

##Liferay Primary Key Optimization 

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

##Local and Remote Services in Liferay - Naming

Unlike the names imply, 'Local' and 'Remote' are not primary refer to the location of service implementaion but rather to the privacy range of those meant to invoke the methods. Local is meant for  trusted callers like local liferay itself. Remote refers to advanced security checkig intended for strangers like guests, untrusted users and and remote scripts.

##DB Table Creation

Liferay does not recreate tables that where dropped automatically even if build-db is called explicitely, no matter how often liferay is restarted, built or cleaned! One has to manually remove entries from ServiceComponent Table

##Naming of Service Builder Collumns

Entity Collumns with reserved Java names like 'class' or 'default' will cause service builder to crash