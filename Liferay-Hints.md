##Counter/Primary Keys

Liferay suggests using counterLocalService to autoincrement id of entities independent from DB settings. MySQL Workbench howerver sometimes locks editing unless PrimaryKey & Autoincrement are set within MySQL. This breaks the liferay Ids!