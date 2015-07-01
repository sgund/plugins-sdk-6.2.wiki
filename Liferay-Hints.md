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

Unfortunately this is not compatible with Expandobridge attributes without further efforts.